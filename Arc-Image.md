# The Arc image (`Dockerfile.arc`)

A single self-contained container image for Strata on an Intel Arc: engine, oneAPI runtime and Arc compute
runtime in one image, the GPU arriving through `--device /dev/dri`. Built on a CPU-only GitHub runner.

Repo docs: [`docs/ARC_DOCKER.md`](https://github.com/Syakyr/Strata/blob/arc-docker/docs/ARC_DOCKER.md).
This page is the branch layout and the state of play.

## Why it needed new code, not just a Dockerfile

The Intel port's existing runtime is **docker-in-docker**. `sycl/serve/strata-sycl.sh` starts the engine with
`docker run` inside the `strata-sycl-dev` development image, with the folder above the checkout mounted at
`/work`. That is the right shape for a host install where only the engine needs oneAPI. It is the wrong shape for
an image you ship — you cannot nest it.

So the work was a **native run mode**, and the image sits on top of it.

## Branch layout

| Branch | Contents | Why here |
|---|---|---|
| `main` | `.github/workflows/docker-arc.yml` only, with a guard step | GitHub only offers `workflow_dispatch` for a workflow that exists on the **default branch**. The content used is the one on the dispatched ref, so main carries the real file rather than a stub. |
| `arc-docker` | the whole implementation | the reviewable unit. **PR: [Syakyr/Strata#1](https://github.com/Syakyr/Strata/pull/1)** |
| `fix-1244` | the entrypoint relink fix, off `upstream/main` | separable from the Arc work; ready to PR upstream |

Build from the branch:

```sh
gh workflow run docker-arc.yml --repo Syakyr/Strata --ref arc-docker -f aot=bmg-g21 -f push=true
```

## What was added

- **`sycl/setup_intel.py` — native mode.** `STRATA_SYCL_NATIVE=1` runs the engine in the current process' own
  environment: skips the `docker`/image checks, uses paths as they are instead of remapping to `/work`, and makes
  the config's `exe` the native wrapper. `STRATA_INTEL_GPUS="Arc Pro B60:24,Arc Pro B60:24"` names the cards
  without sysfs — for a container that does not show the host's `/sys/class/drm`, and for CI, which has no Arc.
- **`sycl/serve/strata-native.sh`** — the `exe` for that mode. Sets the port's runtime defaults without clobbering
  what the config set, and execs `STRATA_SYCL_BIN`.
- **`Dockerfile.arc`** — two stages. Builder: oneAPI compiler + MKL + `ocloc`, `strata` target only
  (`STRATA_SYCL_PARITY=OFF`), **AOT `bmg-g21`** (the B60's target — no GPU needed, `ocloc` cross-compiles).
  Runtime: oneAPI runtime + Arc compute runtime, engine copied in.
- **`docker-entrypoint-arc.sh`** — setup on first start, serve after.
- **`sycl/tools/test_arc_image.py`** — the checks a machine with no Intel GPU can answer. Runs in CI and on the
  card.

## Two packaging facts worth remembering

**`ocloc` and the Arc compute runtime are not in Intel's oneAPI apt repo.** They come from the
[`kobuk-team/intel-graphics`](https://launchpad.net/~kobuk-team/+archive/ubuntu/intel-graphics) PPA that Intel's
client-GPU guide points at. The PPA's `intel-ocloc` installs `/usr/bin/ocloc-26.31.1` and links `/usr/bin/ocloc`
through `update-alternatives` in postinst — which is what makes `icpx`'s PATH lookup work.

**Neither oneAPI runtime package writes an `ld.so.conf.d` entry.** `libsycl.so.9` + the UR Level Zero adapters land
in `/opt/intel/oneapi/compiler/2026.1/lib`, `libmkl_sycl_blas.so.6` in `/opt/intel/oneapi/redist/lib`, and the
loader is left to guess. The image writes its own conf from globs resolved at build time, then **fails the build** if
any shared object the engine needs does not resolve.

## The #1244 bug we inherited and fixed

Upstream's `docker-entrypoint.sh` links the persisted config in only when `/opt/strata/strata-<tag>.json` is
*absent*. A regular file left there by an earlier setup pass survives `docker restart`, the test is then true, and
edits to `/data/config/strata-*.json` are silently ignored.

I wrote the same line in the ARC entrypoint at first. Fixed in both places. Verified by simulation, not by eye:

```
old: serves the STALE container copy: {"args":["--max-context 262144"]}
new: serves the persisted (edited) config  <- correct
```

The upstream fix is on `fix-1244`, kept separate so it can land on its own — it affects existing NVIDIA Docker users
today and has nothing to do with Arc.

## Verified vs not

**Verified:** package versions and deb contents against the live repos (2026-10-07); the native-mode config
transform; the default docker path regression-tested unchanged; the wrapper execs and fails loudly; the card list
resolves from `STRATA_INTEL_GPUS`; YAML/shell/py syntax.

**Now built and published** (2026-10-07): `ghcr.io/syakyr/strata-arc:0.1.40-bmg-g21`, **3.11 GB**, manifest
digest `sha256:d151e31c3cc59522f50c2537386d493a71847c9c47824db24c99b3c110ac1194`, package **public** so it
pulls with no login. Pushed by `workflow_dispatch` with `push=true` (run 37596190347, 24m43s - the extra time
over the 12 min PR build is the upload). `latest` is deliberately not tagged: the workflow only applies it on a
tag ref, so pull the version string.

**Still not verified: it has never run on an Arc.** Everything proven so far was proven on a GPU-less GitHub runner,
where the engine's furthest reach is `rc=-6, "No device of requested type"` - which we treat as a pass precisely
because it shows the binary loaded, resolved every library and got as far as trying to open a device.

## Pull and run on the B60

```sh
# no login needed - the package is public
docker pull ghcr.io/syakyr/strata-arc:0.1.40-bmg-g21

# device-free checks on the B60 host first: library resolution, native run path, the wrapper
docker run --rm -e STRATA_INTEL_GPUS="Arc Pro B60:24" \
  ghcr.io/syakyr/strata-arc:0.1.40-bmg-g21 \
  .venv/bin/python sycl/tools/test_arc_image.py

# first real run, one B60. NOTE: first start downloads the model (~29 GB).
docker run --rm --device /dev/dri -p 8080:8080 -v strata-arc-data:/data \
  -e MODEL=IQ2_XS -e CONTEXT=32768 ghcr.io/syakyr/strata-arc:0.1.40-bmg-g21

# two B60s, one model across both cards
docker run --rm --device /dev/dri -p 8080:8080 -v strata-arc-data:/data \
  -e MODEL=IQ1_M -e GPUS=all -e LAYER_SPLIT=24 ghcr.io/syakyr/strata-arc:0.1.40-bmg-g21
```

**On the host kernel — this is not a Strata-specific hurdle.** A container ships userspace and nothing else, so the
kernel driver always comes from the host, for every GPU image: arcint, `kyuz0/intel-b70-ai-toolboxes`, all of
them. If one of those already runs on the machine, the requirement is already met. Strata opens the card over the
same Level Zero path.

Battlemage needs `xe` specifically (`i915` does not drive BMG). On **Ubuntu 24.04** that means the HWE kernel.
On **Ubuntu 26.04 LTS** there is nothing to do — 26.04 ships Linux 7.0 with a mature `xe` KMD, so it is the
better of the two, not a compatibility question.

The image is 24.04 userspace on a 26.04 host and that is fine: the only interface is the kernel ABI on
`/dev/dri/renderD*`, and the compute runtime baked in (26.31) is newer than the host distribution rather than
older.

If the container cannot see the cards, name them: `-e STRATA_INTEL_GPUS="Arc Pro B60:24,Arc Pro B60:24"`.

## If the GHCR free-for-containers policy ever changes

Container image storage and bandwidth on GHCR is free today, with GitHub committing to a month's notice before any
change. The fallback is the private gitamadeus Forgejo registry - retag and push:

```sh
docker tag ghcr.io/syakyr/strata-arc:0.1.40-bmg-g21 <gitamadeus-registry>/strata-arc:0.1.40-bmg-g21
docker push <gitamadeus-registry>/strata-arc:0.1.40-bmg-g21
```

Nothing else changes - the image is registry-agnostic.

## Related: the arcint toolbox

The parallel work — a two-tier Docker toolbox for the arcint engine — is
[`marfrit/arcint#5`](https://github.com/marfrit/arcint/pull/5). Same problem shape (build once for machines that
are not present), different engine. Two findings from there carry over directly:

- **`GGML_NATIVE` defaults ON on x86**, so `ggml-cpu` gets `-march=native` **on the GitHub runner** and the image
  inherits the runner's instruction set — SIGILL on other hosts. Our `Dockerfile.arc` builds SYCL, not ggml-cpu, so
  it does not hit this, but anything that adds a CPU path to this image must pin the ISA.
- **A green container build is not a served-quality claim.** CI there runs device-free gates only; card-requiring
  acceptance cells stay out of CI by design. Same rule applies to our workflow.
