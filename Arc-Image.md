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

**Not verified: the image has never been built, and has never run on an Arc.** No Docker in the environment it was
written in, no Intel GPU near it. The first build is the CI run on `arc-docker`; the first run on a card is the
next step. See [B60-vs-Strix-Halo](B60-vs-Strix-Halo) for what we intend to measure once it exists.

## Related: the arcint toolbox

The parallel work — a two-tier Docker toolbox for the arcint engine — is
[`marfrit/arcint#5`](https://github.com/marfrit/arcint/pull/5). Same problem shape (build once for machines that
are not present), different engine. Two findings from there carry over directly:

- **`GGML_NATIVE` defaults ON on x86**, so `ggml-cpu` gets `-march=native` **on the GitHub runner** and the image
  inherits the runner's instruction set — SIGILL on other hosts. Our `Dockerfile.arc` builds SYCL, not ggml-cpu, so
  it does not hit this, but anything that adds a CPU path to this image must pin the ISA.
- **A green container build is not a served-quality claim.** CI there runs device-free gates only; card-requiring
  acceptance cells stay out of CI by design. Same rule applies to our workflow.
