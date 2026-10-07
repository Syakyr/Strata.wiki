# Arc B60 vs Strix Halo — where the numbers actually are, and what to measure

## The question as it started

Strata's dual-B60 record reads **56.6–61.3 t/s**, which looks like it lands next to what we already get running
Qwen3.8 Flash-Next on the Strix Halo. So: is the B60 path worth building, and is Strata's Coder IQ1_M better than
the dense Qwen3.8-27B we serve today?

Short answer: **at 8K the two machines are within noise of each other, and the B60 has no data past 8K.** The
comparison everyone is implicitly making is unsupported in both directions. Below is every number, tagged, and the
one experiment that would settle the part that matters.

## The numbers

### Decode, single card, short/medium context

| Setup | Model | Decode | Tag |
|---|---|---|---|
| 1× B60, Strata SYCL, 32K, MTP `--spec 4` (~72 % accepted) | Coder IQ1_M | 31.0–31.3 t/s (defaults) | `[S-870]` |
| same, `--expert-cache 8400 --vram-reserve-mib 1800` | Coder IQ1_M | 33.3–33.9 t/s | `[S-870]` |
| same, `--vram-reserve-mib 1024` | Coder IQ1_M | 35.4–35.8 t/s | `[S-870]` |
| 1× B60, arcint llama engine, `--n-ctx 131072 --llama-kv q8_0`, warm | dense 27B Q4_K_M | 17.9 t/s (`mtp 0`) | `[A#5]` |
| same | dense 27B Q4_K_M | 37.1 t/s (`mtp 3`) | `[A#5]` |
| same | dense 27B Q4_K_M | 38.9 t/s (`mtp 5`) | `[A#5]` |
| 1× B60, arcint OpenVINO | dense 27B int4 | ~30.0 t/s, 81.4 % accepted | `[A#5]` |
| 1× B60, arcint llama engine (marfrit record) | dense 27B int4 + MTP, 5 drafts | 52.6 t/s | `[A-rec]` |
| 1× B60, arcint OpenVINO (marfrit record) | Qwen3.6-27B-A3B-Coder MoE | 66.5 t/s at ~1k | `[A-rec]` |

**Read this column honestly:** Strata's Coder IQ1_M on one B60 (31–36 t/s) sits in the same band as the dense 27B
we already run on one B60 (`[A#5]`: 30 OV, 37–39 llama+MTP). It is a **lateral move to a different model**, not a
speed upgrade. The `[A-rec]` rows are marfrit's own record on their rig and are higher again — different host,
different build, not our hardware.

### Decode, two cards vs the Halo

| Setup | Model | 8K | 128K | Tag |
|---|---|---|---|---|
| **2× B60 (48 GB), Strata SYCL, `--layer-split`** | Coder IQ1_M | **56.6 t/s** | — | `[S-2xB60]` |
| **2× B60 (48 GB), Strata SYCL, `--layer-split`** | Flash-Next IQ2_XS | **58.6–61.3 t/s** | — | `[S-2xB60]` |
| Strix Halo (128 GB unified), Strata HIP | IQ3_S | 59.7 t/s | 42.8 t/s | `[S-HALO]` |
| Strix Halo | UD-IQ4_XS | 53.8 t/s | 51.4 t/s | `[S-HALO]` |
| Strix Halo | UD-Q4_K_XL | 52.6 t/s | 43.3 t/s | `[S-HALO]` |
| Strix Halo | IQ3_XXS | 51.5 t/s | 50.9 t/s | `[S-HALO]` |

**This is the whole comparison in one table.** At 8K, 2×B60 and the Halo are indistinguishable — 56.6–61.3 against
51.5–59.7. The Halo's advantage is not speed at short context. It is:

- **depth** — it still prints 42.8–51.4 t/s at 128K, and the B60 pair has **no measurement past 8K**;
- **capacity** — 128 GB unified runs the *bigger* quants (UD-Q4_K_XL, IQ3_S) with every expert resident, while the
  B60 record is on IQ1_M / IQ2_XS.

So the honest framing is not "B60 matches the Halo". It is: **B60 matches the Halo at the one depth the Halo was
measured at where the Halo is weakest, and we have no idea what happens past that.**

**And the Halo baseline is not one number.** The `[S-HALO]` rows above are Strata's HIP engine in speculative mode.
Two other engines run this model on the same silicon — **Halogen** and **Gufo** — and they spread wide depending on
speculative mode and text type: Gufo reads **25.96 tg autoregressive** but **60.36 repetitive** on the same
engine, and our own live session on Halogen sits at **52.76** on agent traffic with a ~97 % cache hit. Before any
B60 number is quoted against "the Halo", say which engine **and which speculative mode** — see
[Strix-Halo-Engines](Strix-Halo-Engines).

### Where depth hurts the dense model (for contrast)

`[A-rec]`, dense Qwen3.8-27B on the B60, greedy:

| drafter | short | at 77k |
|---|---|---|
| none | 24.0 t/s | 15.3 t/s |
| MTP | 33.0 t/s | **4.9 t/s** |
| DFlash2 | 44.8 t/s | 18.8 t/s |

MTP collapses at depth on that artifact (4.9 against 15.3 plain), and f16 KV at 122,880 tokens uses 24.4 of 25.7 GB.
This is the axis where a different memory architecture can win — and it is exactly the axis nobody has measured for
Strata on a B60.

## What we do not know

1. **No Strata B60 number past 8K.** Both `[S-870]` and `[S-2xB60]` stop there.
2. **No method-comparable measurement.** `[S-HALO]` is medians of 3–6 interleaved pairs with a fresh process per
   run. `[S-870]` and `[S-2xB60]` are single configurations, and `[A#5]` is single-pass with a measured **17 %
   run-to-run spread**. None of these can support a fine-grained claim against each other.
3. **No Docker-vs-native number for Strata on a B60.** Our arcint container work showed no obvious penalty on the
   plain path (17.9 against the record's 18.0/19.75), which is suggestive and not transferable.
4. **No shared quality eval anywhere.** Strata's Coder is 91 % of full Flash-Next's SWE-bench Verified *by its
   authors' numbers*; arcint's acceptance task is 10/10 on its own configs. Different tests, no bridge.
5. **The Coder's weakness is documented and relevant.** Half the experts are gone: weaker outside code and in
   non-English/CJK text (Strata #438). For a general agent that is a real cost, not a footnote.

## Next steps

Ordered. Each one gates the next.

1. **Build the image.** CI run on `arc-docker` / [Syakyr/Strata#1](https://github.com/Syakyr/Strata/pull/1).
   Nothing else can happen until a build exists — it has never been built.
2. **Device-free checks on the B60 host.**
   `docker run --rm <image> .venv/bin/python sycl/tools/test_arc_image.py`. Library resolution, the native run
   path, the wrapper. Cheap, catches the boring failures before a 70 GB download.
3. **Reproduce `[S-870]` on our own card** at 8K and 32K, Coder IQ1_M and IQ2_XS. This establishes that our
   image reaches the community's band, and gives the first Docker-vs-native delta on this hardware.
4. **The depth sweep — the missing axis.** 32K / 64K / 128K on 1×B60 and 2×B60, medians of ≥3 interleaved pairs,
   one fresh process per run. Compare against the `[S-HALO]` 128K column. This is the only experiment that tests
   the actual architectural claim (expert tier across VRAM/RAM/SSD) rather than the 8K coincidence.
   **Name the baseline explicitly** — engine *and* speculative mode — per
   [Strix-Halo-Engines](Strix-Halo-Engines). Comparing a B60 speculative row to a Halo autoregressive row, or to
   repetitive text, would flatter the B60 for free.
5. **Write it up in the repo's bench format** (`bench/results/<date>-<who>/`) so it is mergeable upstream and
   stops being folklore. Upstream explicitly wants B60 reports — that is how #870 and #867 moved the port.
6. **Quality only after that.** A shared eval across Coder IQ1_M, the dense 27B and the Qwen3.6-27B-A3B-Coder on
   the same task set. Expensive, and pointless until we know the depth numbers, because a model that cannot hold
   the context we need is not a candidate regardless of its score.

## Method note — so the numbers are comparable to `[S-HALO]`

Copy the Halo rig's method or the comparison is worthless:

- **medians of ≥3 interleaved pairs**, one fresh process per run, arms interleaved not blocked.
- prompt tok/s = `(prompt_tokens - 1) / prompt_time`; output tok/s = `tokens / decode_time`.
- **verify the token ids match across arms** — `[S-HALO]` reports this for every pair; it is what makes two builds
  comparable at all.
- **do not share the GPU.** `[S-HALO]` records that an earlier 3-run set read **5 % low** while other jobs shared
  the card, and had to be re-measured with 6 interleaved pairs.
- pin the clocks, or record them every run. Our `[A#5]` numbers are unpinned and carry a 17 % spread because of it.
- report the environment the way `[S-2xB60]` does: driver, compute runtime, kernel, oneAPI version, PCIe width.

## What would change the decision

- **B60 holds ≥40 t/s at 128K** → the pair is a genuine alternative to the Halo for long-context serving, and the
  build is worth finishing.
- **B60 falls off a cliff past 8K** (the dense model's MTP collapse is the cautionary shape) → the 8K parity is a
  coincidence of the measurement range, and the Halo's 128 GB stays the answer.
- **Coder IQ1_M's non-code weakness bites our workload** → run Flash-Next IQ2_XS/IQ3_XXS on the pair instead; the
  `[S-2xB60]` row for IQ2_XS is the faster one anyway.
