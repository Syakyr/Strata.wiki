# Strix Halo engines — Strata vs Halogen vs Gufo

Three engines run Qwen3.8-Flash-Next on Strix Halo, and a fourth number — our own live session — sits on top of
one of them. They are not directly comparable until you know **which speculative mode each number was measured in**,
which is the thing most often left out of a headline.

This page exists so the B60 comparison in [B60-vs-Strix-Halo](B60-vs-Strix-Halo) picks its baseline on purpose
rather than by whichever number was nearest.

## The engines

| Engine | What it is | Precision | Tags |
|---|---|---|---|
| **Strata** (HIP) | upstream Strata, `gfx1151` build, expert tier across VRAM/RAM/SSD | IQ3_S / IQ3_XXS / UD-Q4_K_XL / UD-IQ4_XS | `[S-HALO]` |
| **Halogen** (`halogen-flash-server`) | kernels written for this one GPU and this one model family; no general runtime, no portability layer | 5.53 bpw | `[H-ref]` |
| **Gufo** (`gufo-org/gufo`) | vertical local engine for Strix Halo, C++; adaptive MTP, DFlash2, images/audio | Unsloth UD-Q4_K_XL | `[G-ref]` |
| **this session** | Halogen behind `halogen-timings-sidecar` in llama-swap — served agent traffic, not a benchmark | as Halogen | `[LIVE]` |

## Prefill, tok/s

| Engine / mode | 8K | 32K | 131K | Tag |
|---|---|---|---|---|
| Strata HIP, `--prefill 16384`, UD-IQ4_XS | 1,293 | — | 1,320 | `[S-HALO]` |
| Strata HIP, IQ3_S | 1,242 | — | 1,312 | `[S-HALO]` |
| **Halogen 0.5.3**, cold single-call | **~1,246** (TTFT 6.6 s) | **~1,424** (23.0 s) | **1,358** (96.5 s) | `[H-ref]` |
| **Gufo**, autoregressive | 1,557 @ 8K depth | 1,540 @ 32K depth | 1,445 @ 131K depth | `[G-ref]` |
| **Gufo**, MTP | 1,529 @ 4K depth | 1,502 @ 32K depth | — | `[G-ref]` |
| **this session** | — | — | — | `[LIVE]` **1,411.55** avg over the session |

**Read:** all three land in the same 1,200–1,650 band. Gufo's AR prefill is the highest single figure; Halogen and
Strata are within ~10 % of each other. Nothing here is a knockout.

## Decode — the column that actually differs

**Mode matters more than the engine here.** A serial-greedy row and a speculative row on the same engine differ by
~50 %, and "repetitive text" inflates speculative acceptance again on top of that.

| Engine / mode | text | 1.5K | 8K | 32K | 131K | Tag |
|---|---|---|---|---|---|---|
| Strata HIP, **spec 4 + MTP + lookup-chain 3** | mixed | — | 51.5–59.7 | — | 42.8–51.4 | `[S-HALO]` |
| Halogen, **serial greedy** | — | 37.6 | 36.1 | 34.1 | — | `[H-ref]` |
| Halogen, **MTP** | prose / code | 44.8 / 49.9 | — | 41.7 (served, mean of 10) | — | `[H-ref]` |
| Halogen, **coding-agent turn, MTP alone** | agent | — | — | 49.1 / 49.2 | — | `[H-ref]` |
| Halogen, **coding-agent turn, MTP + prompt lookup** | agent | — | — | **56.3 / 55.7** | — | `[H-ref]` |
| Halogen, **function-calling, MTP + prompt lookup** | agent | — | — | 53.1 (48.8 MTP alone) | — | `[H-ref]` |
| Gufo, **autoregressive** | — | 25.96 @0 | 25.95 | 25.75 | 24.90 | `[G-ref]` |
| Gufo, **MTP** | **mixed** | 31.33 @0 | 32.41 | 34.21 | — | `[G-ref]` |
| Gufo, **MTP** | **repetitive** | **60.36** @0 | 49.22 | 44.99 | — | `[G-ref]` |
| **this session** | agent (llama-swap, ~97 % cache hit) | — | — | — | — | `[LIVE]` **52.76** |

## What this table says

1. **The headline numbers are not the same measurement.** Gufo's 60.36 tg is **repetitive** text — their own README
   says "Peaks include repetitive output". On **mixed** text the same engine reads 31–34. That is a ~2× spread on
   one engine from the text alone.
2. **Strata's 51.5–59.7 is a speculative row** (`--spec 4 --mtp --lookup-chain 3`), so it lines up against
   Halogen's *MTP + prompt lookup* (56.3) and Gufo's *repetitive* (60.36) — **not** against Gufo's AR (25.96) or
   Halogen's serial (36.1).
3. **Our live session's 52.76 decode is agent traffic on Halogen with prompt lookup**, which is why it sits near
   Halogen's published agent rows (56.3 / 55.7) and far above its serial decode (36.1). It is a served-workload
   number, not a benchmark, and it carries a ~97 % prompt-cache hit — most of its prefill is cached, which is also
   why the session-average prefill (1,411.55) looks healthy without corresponding to any single cold-prefill row.
4. **Depth is where engines separate cleanly and where the comparison is honest.** Gufo AR holds 24.90 tg at
   131,072 (from 25.96 at 0) — a 4 % drop. Strata HIP holds 42.8–51.4 at 128K. Halogen's serial drops 37.6 →
   34.1 from 1.5K to 32K. All three degrade gently. Nobody has a cliff on the Halo.

## Conditions you have to carry with these

- **Halogen** `[H-ref]`: `gfx1151`, 128 GB, ROCm 7.14.0, **~85 W sustained package power**, 2,229 MHz median
  against the part's 2,900 MHz top state. **IOMMU off is worth 13–16 % of prefill** on that box (measured:
  `iommu=pt` drew more power for lower shader clocks and prefill fell 460 → 385 tok/s at 2,048 tokens while
  bandwidth-bound numbers held exactly). An independent tester on a 70 W-limited handheld read 11–12 % under both
  the serial and drafted rows — the signature of the envelope, not the engine.
- **Gufo** `[G-ref]`: `gfx1151`, 128 GB, Unsloth UD-Q4_K_XL + shared-Q8_0 MTP sidecar, adaptive MTP, HTTP,
  greedy, thinking off. Single-user AR is ~pp2048/tg128. Gufo rows are Oct 6 2026 at `4c5a00d2`; concurrency,
  loading and reference rows are Sept 22–23. Their `pp`/`tg` are llama-bench terms.
- **Strata** `[S-HALO]`: maintainers' box, medians of 3–6 interleaved pairs, one fresh process per run, token ids
  verified identical across arms. The most method-rigorous set on this page.
- **`[LIVE]`**: whatever this session did. Not a benchmark. Useful as a sanity check that the published agent-mode
  numbers are the right order of magnitude for real traffic — they are.

## Also on the Halo, for completeness

Gufo's other headline: **Qwen3.8-27B UD-Q4_K_XL with DFlash2 — 656.33 pp, up to 70.56 tg single user, 123.00
aggregated on 8 concurrent** `[G-ref]`. That is the dense model, not Flash-Next, and it is the fastest dense-model
decode figure anywhere in these notes — worth remembering when someone proposes a 27B on a B60.

Concurrency is the axis nobody else publishes: Gufo reports **157.22 aggregated tok/s on 8 concurrent
Flash-Next requests** `[G-ref]`. If the question is "can one Halo serve a team", that is the number, and neither
Strata nor Halogen has an answer for it.

## Why this page exists

Because "the Halo does ~55 t/s" is four different sentences wearing one coat. When we pick a baseline for the B60
work in [B60-vs-Strix-Halo](B60-vs-Strix-Halo), say which engine **and which speculative mode** we are comparing
to, or the comparison is noise.
