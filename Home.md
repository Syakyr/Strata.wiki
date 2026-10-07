# Strata (fork) — working notes

Fork of [Niko1221/Strata](https://github.com/Niko1221/Strata). This wiki holds our working notes, measurement
provenance and open questions. The upstream repo holds the code and its own docs; nothing here is a claim about
upstream's plans.

## Pages

- **[Arc-Image](Arc-Image)** — the self-contained Intel Arc container image (`Dockerfile.arc`), the native run
  mode it needed, and the branch/PR layout.
- **[B60-vs-Strix-Halo](B60-vs-Strix-Halo)** — the numbers we have for Arc B60 and for Strix Halo, where each
  one came from, what the open question actually is, and the next steps.
- **[Strix-Halo-Engines](Strix-Halo-Engines)** — Strata vs Halogen vs Gufo on the Halo, plus our live session.
  Read this before quoting any Halo number: the same engine differs ~2x between serial, mixed-speculative and
  repetitive-speculative text.

## Provenance labels used across these pages

Every number is tagged. Mixing these up is how a bad comparison gets built.

| Tag | Source | Rigour |
|---|---|---|
| `[S-870]` | Strata issue [#870](https://github.com/Niko1221/Strata/issues/870) — community first B60 run | served `timings`, no Docker |
| `[S-2xB60]` | Strata `bench/results/2026-10-04-community-2x-arc-pro-b60` | community, no Docker, **8K only** |
| `[S-HALO]` | Strata `docs/STRIX_HALO.md` §6 — maintainers' Strix Halo box | medians of 3–6 interleaved pairs |
| `[A-rec]` | arcint `README` / `DESIGN.md` §7.6 — marfrit's record | `measured-here` |
| `[A#5]` | [`marfrit/arcint#5`](https://github.com/marfrit/arcint/pull/5) — **our** container runs | single pass, unpinned clocks, **17 % run-to-run spread** |
| `[H-ref]` | [`halogen-flash-server`](https://github.com/peonist-ai/halogen-flash-server) `README` §Measured | ~85 W sustained, IOMMU off, cold single-call prefill |
| `[G-ref]` | [`gufo-org/gufo`](https://github.com/gufo-org/gufo) `docs/models/*/BENCHMARKS.md` | Oct 6 2026 `4c5a00d2`; **mixed vs repetitive reported separately** |
| `[LIVE]` | this session, Halogen behind `halogen-timings-sidecar` in llama-swap | served agent traffic, ~97 % prompt-cache hit — **not a benchmark** |

`[A#5]` is ours and is explicitly *indicative, not quotable*. `[S-HALO]` is the most rigorous set on the table and
is the bar any new comparison should be measured to.
