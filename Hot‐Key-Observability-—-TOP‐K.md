# Hot-Key Observability — TOP-K QPS approach and How Each Algorithm Behaves

**Why this feature exists.** A customer notices that **one node in their cluster is running at much higher CPU** than its peers. They want to find the **root cause** — in particular, is a *hot key* (a single key getting a disproportionate share of requests) overloading that node, and if so, which key? This document lays out the **one way** we can answer that, in plain language, then shows how each candidate algorithm behaves.

## Part 1 — The two approaches

Before we can pick an algorithm, we first have to decide *what the answer should even look like*. There are two natural shapes for a hot-key report — a ranked list, or a yes/no threshold check — so we describe both here, then commit to one for the rest of the document.

### Approach A: TOP-K analysis ("the leaderboard")

**Question answered:** "Show me the K busiest keys on this node, ranked busiest first." It *always* returns K keys, whatever the traffic looks like.

**In the CPU investigation:** the customer opens the hot-node report and sees, say, the top 10 keys by access rate — a breakdown of what the node is spending requests on. If one key dominates, it sits at #1. If the load is evenly spread, the top 10 come back roughly equal. The list is always populated, so it shows the *shape* of the traffic but does not, by itself, declare whether any key is "the problem."

That framing always hands back a list. The second one flips the question — from "rank the keys" to "is any key over the line?" — and stays silent when the answer is no.

### Approach B: HOT-key analysis (the "more than x% of the load" check)

**Question answered:** "Is any key taking more than θ of this node's requests? If yes, name it. If none qualify, report nothing." It returns **0 to ~1/θ** keys depending on how concentrated the traffic is.

**In the CPU investigation:** if one key is dominating, it gets named. If no key crosses the θ bar, the report is **empty** — signalling "no single key dominates." The output size tracks how concentrated the traffic actually is, and the bar (θ) encodes what the customer considers "disproportionate."

### The two side by side (in the CPU-investigation context)

The same investigation plays out differently depending on which question we asked. The cases that separate them are "high CPU but not due to a single key" and "many moderately-busy keys":

<!-- table:49f2848196c64c47-0 -->
|  | TOP-K ("leaderboard") | HOT ("threshold check") |
| --- | --- | --- |
| Output size | always K | 0 to ~1/θ (data-dependent) |
| What "interesting" means | relative rank | absolute share > θ |
| High CPU but **no** dominant key | shows K near-equal keys (a breakdown) | empty (signals "no single dominant key") |
| High CPU from **one** dominant key | names it at #1 (plus filler) | names exactly it |
| Many moderately-busy keys | shows the busiest K | empty + overflow flag |
| Operator knob | K (list length) | θ (how dominant = hot); K = 1/θ |

> **Scope of this document:** although both approaches are described above for context, we will concentrate **only on the first one — Approach A (TOP-K), ranking the top-K keys by their <underline>decayed</underline> QPS.** Approach B (HOT / threshold) is mentioned above only to frame the contrast.

## Part 2 — The algorithms (plain language)

We've now fixed *what* we want: a top-K list ranked by recent rate. The hard part is computing it on a path that sees millions of accesses a second, where we can't afford to keep a counter for every key. That is the problem every algorithm below solves.

First, the question all algorithms listed below answer: **as keys are being accessed one after one at a time (stream), which keys are getting hit the most — without room to keep a counter for every key?** Each algorithm below is a different way to track the most frequent keys in that stream using only a small, fixed amount of memory. They fall into two families.

### Counter-base (evicting counters)

*Keep a small fixed set of real per-key counters, and make room for a new key by weakening or evicting the current weakest — no hashing, so a key they name is always a real one (they just can't track more than K keys at a time).*

- **Misra-Gries (MG)** — Keep K counters. A known key bumps its counter. An unknown key, when all counters are taken, **decrements every counter by 1** (freeing any that hit zero). Survivors are the frequent ones. *Never overcounts.*

  - *Intuition:* think of the decrement as cancelling keys against each other. Each time we decrement, we throw away K+1 different keys in one go — the new key plus one hit from each of the K keys we're holding. To cancel out a key completely, you need other keys to cancel it against. A key that is truly hot shows up so often that there just aren't enough other keys to cancel all its hits, so some of it always survives and it keeps its slot.
- **Space-Saving (SS)** — Keep K counters. Unknown key, table full → **evict the smallest, give the newcomer that count + 1**, and remember how much it "inherited" (`error`). Each key carries a range `[count−error, count]` with the true access rate inside.

  - *Intuition:* the slots are always full, so a new key kicks out the smallest one (the least busy). The newcomer keeps that key's count and adds 1, so we never undercount it — but we also remember that borrowed count as `error`, the most we could be off by, so the history is preserved. Hot keys keep climbing and never become the smallest, so they stay; cold keys land at the bottom and get kicked out again soon. Those two keep exact counters for a handful of keys. The other family makes the opposite trade — it gives up exact per-key counters in order to cover far more keys in the same memory:

### Hash-based (sketches)

*Don't store the keys themselves; they hash each key into a shared grid of counters, so fixed memory can track far more keys — at the cost of collisions, where unrelated keys share a counter and muddy each other's counts.*

- **Count-Min Sketch + heap (CMS)** — A grid of counters; hash each key to a few cells and bump them; the access rate is the minimum along all the counters incremented on the way. a side heap keeps the biggest. Collisions make counts **over-estimate** (cold keys can look big).

  - *Intuition:* we don't have room for one counter per key, so keys share counters by hashing — and different keys sometimes land on the same counter, which only ever makes a count too big, never too small. To fight that, each key is hashed to a few different counters; some of them will be shared with a busy key and look too high, but it's unlikely that *all* of them collide with something busy, so the **smallest** of them is the closest to the truth. The heap on the side just keeps track of the biggest keys so we can list them.
- **HeavyKeeper (HK)** — Like CMS, but each cell *guards* its occupant: a colliding newcomer only knocks the resident down **with a probability that shrinks as the count grows**, so heavy keys become nearly unevictable and cold keys fade out.

  - *Intuition:* plain CMS lets every colliding key add to a counter, which is why cold keys look bigger than they are. HeavyKeeper flips this: a counter "belongs" to whoever is sitting in it, and a colliding key has to knock that owner down before it can take over. The catch is that the higher the owner's count, the smaller the chance any single collision lowers it — so a truly hot key is almost impossible to evict, while cold keys (which never build up a count) get pushed down and disappear. The result is much less of CMS's over-counting.
- **Cuckoo Heavy Keeper (CHK)** — HeavyKeeper + cuckoo hashing: each key has several possible homes, so two heavy keys don't fight over one cell. Best when *many* keys are similarly busy.
- **WavingSketch (Waving)** — Each bucket has a few "VIP" slots for "heavy keys"+ one signed counter. Random +/- signs make cold keys **cancel out** each other, so a consistently busy key drifts the tally and gets promoted. Estimates are **unbiased** (not systematically high or low).

  - *Intuition:* each key is permanently assigned a + or − sign, and every hit adds its sign to the bucket's shared counter. Lots of different cold keys land in the same counter, but since their signs are random, their +1s and −1s mostly cancel and the counter stays near zero. A busy key keeps adding the *same* sign over and over, so it pushes the counter steadily away from zero — that's the signal that it's hot, and it gets moved into a VIP slot to be tracked exactly. Because the cold-key noise cancels instead of always piling on, the estimate isn't biased too high (like CMS) or too low (like MG) — it's just centered on the truth, with some wobble.

## Part 3 — How each algorithm behaves, per scenario

We now have six candidates and a feel for how each one works. The real test is how they behave on the traffic patterns a hot node actually produces — so we run each through the same handful of scenarios.

Scenarios (access patterns), described as what's happening on the high-CPU node (high QPS):

- **Uniform** — many keys, all roughly equal. No single key dominates.
- **Single hot** — one key dominates the node's requests.
- **Few hot (j < K)** — a handful of keys share most of the load.
- **Many hot (j > K)** — more dominant keys than we have slots (load broadly spread).

We run all six through these patterns twice — first with plenty of traffic, then with very little — because *how much* traffic there is changes the answer as much as the pattern does.

**High QPS (plenty of samples — values and ranking are reliable):**

<!-- table:221ee76761c8429c-1 -->
| Scenario | MG / SS | CMS + heap | HeavyKeeper / CHK | WavingSketch |
| --- | --- | --- | --- | --- |
| 1. Uniform | Returns K near-equal keys (their near-equality is itself a hint that load is spread) | Collision-inflated, less reliable values | Returns K faded near-equal keys | Near-equal; unbiased values |
| 2. Single hot | #1 correct; #2–K are filler | #1 correct (slightly inflated) + filler | #1 correct, very stable | #1 correct, unbiased value |
| 3. Few hot (j<K) | Top j correct; rest filler | Top j correct + inflation; filler | Top j correct, stable | Top j correct, unbiased |
| 4. Many hot (j>K) | Shows only K of the j hot keys, and *which* K keeps changing from one read to the next — they all keep evicting each other, so the list is unstable and never shows the full set | K shown, QPS inflated, + collision false entries | **Best** — retain the true top-K stably | Good — unbiased, stable-ish |

*Within TOP-K:* HeavyKeeper/CHK are the most stable when many keys are similarly busy; MG/SS are simplest and adequate for small K; CMS adds collision noise to the values.

Everything above assumed a busy node with plenty of samples. Turn the traffic down and a second effect — sampling noise — starts to drown out the differences between algorithms:

**Low QPS (few samples — sampling noise dominates):**

<!-- table:302be222096c486a-2 -->
| Scenario | MG / SS | CMS + heap | HeavyKeeper / CHK | WavingSketch |
| --- | --- | --- | --- | --- |
| 1. Uniform | Returns K near-equal keys, but *which* keys and their order is mostly random; values are rough | Same, with collision inflation on top of the noise | K faded near-equal keys; noisy | Near-equal; unbiased but noisy values |
| 2. Single hot | #1 still usually correct (the dominant key gets the most samples), but its QPS number is rough and the filler is noise | #1 usually correct, more inflated/noisy; filler noise | #1 usually correct; value rough | #1 usually correct; value rough but unbiased |
| 3. Few hot (j<K) | The hot keys are usually present, but their order can swap and a borderline one may drop out; values rough | Usually present + inflation + noise; order swaps | Usually present; order can swap; values rough | Usually present; order can swap; unbiased but noisy |
| 4. Many hot (j>K) | Essentially random — too few samples to tell similar keys apart, on top of the flapping | Random + inflation | Most stable of the four, but still noisy | Noisy values; unbiased |

*Across the board at low QPS:* with few samples you can't trust the exact rates or the fine ordering, so the gaps between the algorithms shrink — everyone gets noisy. A single clearly-dominant key is still found; telling apart keys that are similarly busy is the part that suffers most.

The two tables above are about *ranking* — who lands where in the list. A separate question is whether an algorithm can be outright *wrong*: naming a cold key that isn't really busy (a false positive), or missing a genuinely hot one (a false negative).

**Correctness limitations:**

<!-- table:899c40d3caf448da-3 -->
| Algorithm | False positives | False negatives | Guarantee | How to improve accuracy |
| --- | --- | --- | --- | --- |
| Misra-Gries (PR #3708) | None structurally (count is a lower bound: count>T ⟹ true>T); only sampling-boundary noise | **Guaranteed: any key above the `N/(K+1)` share of the stream is never missed.** Below that threshold, misses can happen. | Catches any key > N/(K+1); one-sided lower bound; no per-key band | **Raise K** — more counters lower the `N/(K+1)` bar (more keys guaranteed caught) and slow the decrement erosion, so counts read closer to true. There's no error band to tighten. |
| Space-Saving (recommended) | None on earned=count−error gate; only sampling-boundary noise | **Guaranteed: any key above the `N/(K+1)` share of the stream is never missed** — FN is only possible *below* that threshold, and is tunable there: gate on count(upper)→no FN, earned(lower)→no FP, midpoint→balanced; | Catches > N/(K+1); per-key band [count−error, count] → midpoint QPS + confirmed/possible tiers | **Raise K** — lowers the same `N/(K+1)` bar *and* shrinks the `error` band (evictions get rarer, so less inherited error), tightening every key's range. |
| CMS + heap (#2965) | Yes — collision inflation promotes cold keys (tunable by width, never 0); | Low — counts monotonic, never erode; heap keeps early-hot keys | One-sided over-estimate, err ≤ εN whp; over-reports at a threshold | **Widen `w`** (more columns → fewer collisions → smaller `εN` over-estimate) and **deepen `d`** (more rows → the min is tighter and the rare-failure odds drop); enlarge the heap to hold more candidates. |
| HeavyKeeper (Redis/Valkey TOPK) | Very low — exponential decay suppresses mice; tiny fingerprint-collision residual | Low — protects elephants; small RNG-unlucky chance; + eviction FN if hot-set > heap | ~99.99% precision empirically; one-sided. Decay is eviction, NOT time → still needs the time-decay layer | **More rows / longer fingerprints** (fewer fingerprint collisions) and a **bigger heap** (avoid eviction FN when many keys are hot); the decay base can be tuned for churn. |
| Cuckoo Heavy Keeper (VLDB'25) | Very low (best even at low skew) | Lowest among hash-based (cuckoo relocation protects competing hitters) | SOTA accuracy, concurrency-safe; needs time-decay layer; IP/maturity unvetted | As HeavyKeeper — **more cells / alternate homes** (cuckoo) and a **bigger heap**; already the most accurate, so the extra dials buy little. |
| WavingSketch (KDD'20) | Low if w wide (sign cancellation); rises if w under-provisioned | Moderate — promotion threshold can miss; no per-key band to tune; + eviction FN | Unbiased estimate + err √(F2/w); needs wide w or degrades below SS | **More buckets `w`** — the error `√(F2/w)` drops directly — and **more VIP slots** per bucket so more hot keys are tracked exactly. |



> **Why Space-Saving can be tuned but MG can't (worked example).** Say "hot" means ≥ 1,000/s and a key is *truly* doing 1,200/s. Counts read low, so MG might store it as **900** — and its only rule is "report if the number ≥ 1,000," so it stays silent and **misses** a real hot key. Space-Saving instead stores a *range*, e.g. **[900, 1,300]**, so it can report on the **high end** (1,300 ≥ 1,000 → caught) — a "never miss a hot key" setting. The price of that setting is the occasional false positive (a key truly at 800 with range [700, 1,100] would also be reported). So Space-Saving has a knob — gate on the **low** end (safe, may miss), the **high** end (never miss, may over-report), or the **middle** (balanced) — while MG only has the low end and is stuck in "safe, may miss."

So far everything has been about *which keys* each algorithm surfaces. But the report is only useful if you can trust *the number* next to each key — and if it reacts in time. That is what this part covers.

## Part 3b — How accurate is the number, and how fast does it react?

Beyond *which* keys we report, two things matter: how close the **QPS number** is to the truth, and how **quickly** the report reacts when a key heats up or cools down.

**Why decay, not a window reset.** Either way we need a notion of "recently." The obvious option is a **fixed window**: count for W seconds, then wipe everything and start fresh. We rejected it for two reasons. First, the reset **throws away all history at once** — the moment it fires, every key's count drops to zero, so a key that's been hot for minutes briefly looks idle. Second, and worse for an on-demand report, **the answer depends on where in the window you happen to look**: probe just after a reset and the counts are nearly empty (everything looks cold); probe just before and you're summing almost a full window — same traffic, very different numbers. **Exponential decay** avoids both: nothing is ever wiped, every count just continuously fades, so at any instant the summary reflects **"what's been hot over roughly the last `W_eff` seconds"** — a smooth, always-current view with no cliff and no dependence on when you ask. That's why the design decays rather than resets.

### How accurate is the reported QPS?

The error comes from two things that add together.

**1. Sampling noise — the same for every algorithm.** To stay cheap, we don't look at every access; we keep only a random slice (say 1 in 100) and scale the number back up. Because the slice is random, the count we get bounces around the true value. The one thing that decides how big that bounce is, is **how many hits we actually caught** for that key:

> hits caught ≈ key's rate × sampling fraction × window length

The percentage error is about **1 ÷ √(hits caught)**. (Random ups and downs partly cancel, so the noise grows like the *square root* of the count, not the count itself — which is why the percentage shrinks the more you collect; to halve the error you need 4× the hits.) Rule of thumb, keeping 1 in 100 over a ~2-second window:

- a key doing 10,000/s → ~200 hits caught → about ±7%
- a key doing 50/s → ~1 hit caught → about ±100% (useless)

So the very same estimate is rock-solid for a hot key and pure noise for a quiet one. Two dials move it: keeping more accesses (more accurate, but more work on every request) and using a longer window (more accurate, but a slower-reacting report).

**2. Each algorithm's own lean — added on top of the sampling noise.**

- **MG** — always reads a bit **low** (its decrements eat into counts); but for a key that stays in the table the whole time, the raw count is exact.
- **SS** — gives a **range** (low–high); the middle is about right, not leaning high or low. Tight for a steadily-busy key.
- **CMS** — always reads **high** (shared counters pick up other keys' hits); the loosest.
- **HeavyKeeper / CHK** — very accurate, leans slightly high, with a "usually" (not guaranteed) bound.
- **WavingSketch** — **centered on the truth**: a touch high or low on any single read, but not systematically either way.

*TOP-K*\* always returns K keys, so the quiet "filler" keys at the bottom can show wild numbers, while the genuinely hot ones at the top are as good as the algorithm allows.

Accuracy tells you whether to believe the number. The other half is timing — how quickly the report catches up when a key heats up or goes quiet:

### How fast does the report react?

Two things set the lag, and both are the same for either algorithm:

- **Warm-up:** a key has to collect a handful of hits before we trust it — quicker for busier keys.
- **Window length (`W_eff`=Effective window):** the QPS is an average over roughly the last `W_eff` seconds. The decay horizon (effective averaging window) is `W_eff = 1/λ = half_life / ln2 ≈ 1.44 × half_life`. Think of QPS as an exponentially-weighted average over roughly `W_eff` seconds. A newly-hot key takes about that long to fully show up, and a key that goes quiet takes about that long to fade. Short window = reacts fast but noisier; long window = smoother but slower. (We rebuild the number when you read it, so there's no extra staleness beyond this averaging.)

More precisely on the cool-down side: a key that goes quiet halves every half-life and drops out of the summary after ~5–7 half-lives (once its decayed count falls below the eviction floor).

**Choosing the half-life — what to weigh:**

1. **Detection latency you can tolerate.** Debugging a live CPU spike "right now"? Use a short half-life (1–5 s) so the current hotspot dominates quickly. Building a trend dashboard? Go longer (30–300 s) for a stable leaderboard.
2. **How long a cooled-off key should stay visible.** Short half-life → it vanishes fast (good for "what's hot this instant"); long → it lingers (good for "what's been hot recently").
3. **Statistical noise — this couples with the sampling rate.** The sampled hits inside the horizon are roughly `effective_samples ≈ true_qps × (sampling_ratio/100) × W_eff`, and the relative QPS error ≈ `1/√(effective_samples)`. A short half-life with low sampling gives twitchy, unreliable numbers — so if you shorten the half-life you may need to raise the sampling ratio to keep estimates trustworthy.
4. **The smallest QPS you want to detect reliably sets a floor on the half-life.** Require ~20 samples in the horizon: `W_eff ≥ 20 / (min_qps × sampling_ratio/100)`, then `half_life ≥ W_eff / 1.44`. Example: to catch keys ≥ 500 QPS at 1% sampling → `W_eff ≥ 20/(500×0.01) = 4 s` → `half_life ≥ ~2.8 s`.

**Rule of thumb:** decide the recency window you want QPS averaged over, then `half_life ≈ recency_window / 1.44`.

<!-- table:18c2b6585850493c-4 -->
| Use case | Recency window | Half-life |
| --- | --- | --- |
| Live incident triage | ~2–5 s | 1–3 s |
| General monitoring (default) | ~40 s | 30 s |
| Trend / capacity planning | minutes | 120–300 s |

Smaller differences:

- *Algorithm:* CMS reacts fastest (counts only go up — but noisy); HeavyKeeper/CHK/Waving have to "win their way in" (fast for clearly-hot keys); MG/SS can be slower when many keys are churning (a new key may get bumped out and re-added a few times before it sticks).

*For all algorithms: a higher **sampling rate** and a longer **window** both cut the sampling noise (*`1/√hits`*) on top of the structural dials above — at the cost of more hot-path work and a slower-reacting report, respectively.*

Parts 1–3b made the case in plain language. The rest of this document is the denser engineering comparison behind it — the same six algorithms, scored on the axes that actually decide the implementation.

# Hot-Key Observability — Algorithm Comparison & Recommendation

## Algorithm comparison (for the HOT-keys target)

With correctness covered in the table above, this one scores the remaining shipping concerns — how simple it is, what it costs on the hot path, and how much memory it needs:

<!-- table:541af4cea0424171-5 -->
| Algorithm | Simplicity | Performance (hot path) | Memory (≈, K=16, 40-B keys) |
| --- | --- | --- | --- |
| Misra-Gries (PR #3708) | Highest — 1 counter/slot, no error array | O(K)/sampled access; no hashing | **~768 B** — K×(40-B key + 8-B count); independent of w |
| Space-Saving (recommended) | High — replace-min + one error array | O(K)/sampled access; no hashing | **~896 B** — K×(40-B key + 8-B count + 8-B error); independent of w |
| CMS + heap (#2965) | Moderate — sketch + heap + hashing | O(d) hashes + O(log K) heap/access; hashing on hot path | **~1 MB** — sketch d=4 × w=65,536 × 4-B counters (1 MB) + heap holding the K keys (16 × (40-B key + 8-B count) ≈ 0.8 KB). The grid stores no keys — they live only in the heap — so key size barely moves the total |
| HeavyKeeper (Redis/Valkey TOPK) | Moderate–high — d rows, fingerprints, probabilistic decay (RNG), heap | O(d) hashes + RNG draw/access | **~192 KB** — d=4 × w=8192 × ~6-B fingerprint+count cells (192 KB) + heap holding the K keys (16 × (40-B key + 8-B count) ≈ 0.8 KB). Cells hold short fingerprints, not keys — keys live only in the heap |
| Cuckoo Heavy Keeper (VLDB'25) | Lowest — cuckoo + relocation + inverted decay + parallel framework; hardest to review | Multi-hash + RNG + relocation writes/access (heaviest); parallel-friendly | **~192–256 KB** — fingerprint cells + cuckoo bookkeeping + heap holding the K keys (16 × (40-B key + 8-B count) ≈ 0.8 KB); keys live only in the heap |
| WavingSketch (KDD'20) | Moderate — buckets + signed light counter + sign hashes + swap; no copy license (clean-room) + no production track record | 1 hash + sign/access + O(d) bucket scan; decay sweep O(w·d) | **~1.6 MB** — w=8192 buckets × (4 VIP slots × (40-B key + 8-B count) + 8-B counter); stores full keys in *every* bucket, so key size dominates |

*Memory assumes K = 16 tracked keys, each stored key taking **40 B**, 8-B counters, and depth **d = 4** (sketch width per row: CMS at **w = 65,536**, HeavyKeeper/CHK/WavingSketch at **w = 8,192**). The key size lands very differently depending on **where** each structure keeps keys: MG/SS keep one key per slot (×K → small); CMS / HeavyKeeper / CHK keep keys only in the K-entry heap, while the sketch grid stores counters or short fingerprints — so 40-B keys barely move their totals; WavingSketch keeps keys in every bucket's VIP slots (w×4 ≈ 32K key slots), so larger keys dominate its footprint (~1.6 MB here). Storing keys by 8-B pointer instead of inline would shrink MG/SS and the heaps proportionally.*

## CMS sizing — formulas and how to pick `d` and `w`

CMS is the one candidate whose footprint we tune with two explicit knobs, so it's worth spelling out how they're chosen.

**The guarantee.** CMS never under-counts; collisions can only push a count *up*:

> `f̂(x) ≤ f(x) + εN`  with probability ≥ `1 − δ`

and the two dimensions come straight from the `(ε, δ)` you ask for:

- **width** `w = ⌈e/ε⌉` — sets the error `εN`
- **depth** `d = ⌈ln(1/δ)⌉` — sets the confidence `1 − δ`

**Depth `d` — confidence.** Each row is an independent estimate, and taking the *minimum* across the `d` rows drives down the chance the error bound is exceeded. Every extra row costs one more hash per update.

<!-- table:bbacebe9907f4e6a-6 -->
| `d` | Confidence (`1 − δ`) |
| --- | --- |
| 3 | 95% |
| 5 | 99.3% |
| 7 | 99.9% |
| 10 | 99.995% |

In practice `d = 4–8` is almost always enough; most production systems use `d = 4` or `5`. For hot-key detection, **`d = 4`** is the usual sweet spot.

**Width `w` — error.** Width controls the over-count: `error ≈ N/w` (more precisely `εN`, with `ε = e/w`). Wider = fewer collisions = tighter estimates, at linear memory cost. Size `w` to the number of *distinct* keys seen in the window:

<!-- table:9ecf55769b67472b-7 -->
| Approx. unique keys | `d` | `w` | Memory (32-bit counters) |
| --- | --- | --- | --- |
| 1,000 | 4 | 2,048 | 32 KB |
| 10,000 | 4 | 4,096 | 64 KB |
| 100,000 | 4 | 8,192 | 128 KB |
| 1 million | 4 | 16,384 | 256 KB |
| 10 million | 4 | 32,768 | 512 KB |
| 100 million | 4 | 65,536 | 1 MB |
| 1 billion | 4 | 131,072 | 2 MB |
| 3 billion | 4 | 262,144 | 4 MB |

(Memory = `d × w × 4 bytes`.)

**What I'd actually use** for a Valkey-style hot-key detector:

<!-- table:2cc06c9b426f40b1-8 -->
| Traffic scale | `d` | `w` | Memory |
| --- | --- | --- | --- |
| Small (<10M ops/window) | 4 | 8,192 | 128 KB |
| Medium (<100M ops/window) | 4 | 32,768 | 512 KB |
| Large (<1B ops/window) | 4 | 65,536 | 1 MB |
| Very large (>1B ops/window) | 4 | 131,072 | 2 MB |

## To sum up

- Two families: evicting counters (MG, SS) vs hash sketches (CMS, HeavyKeeper, CHK, WavingSketch). For a top-K rank problem the hash sketches' extra machinery and per-access hashing buy little if we can tolerate false negatives (missing keys in stored K keys).
- MG and SS are detection-equivalent (formal duals; confirmed empirically). SS wins here because the error band lets you pick FP-free / FN-free / midpoint and report honest QPS. MG offers only the FP-free, FN-prone side and no band.
- HeavyKeeper / CHK are better detectors (churn-robust) but reintroduce hot-path hashing + Random number generation that the PR avoided, and their native decay is eviction, not time, so recency QPS still needs the added time-decay layer.
- WavingSketch uniquely gives unbiased QPS but needs a wide structure, has no per-key band, and carries license (clean-room only) + zero-production-use risk.

## Performance impact

**<underline>Setting</underline>**: \
**<textStyle t="green-6">Cluster configuration:** CMD, no replicas</textStyle>\
**<textStyle t="green-6">Client/Server machine instance type:** c7g.16xlarge</textStyle>\
**Connections:** 800\
**<textStyle t="green-6">SET/GET ratio:** 20/80 (16 valkey-benachmark processes running GET with 40 clients, 16 valkey-benachmark processes running SET with 10 clients)</textStyle>\
**<textStyle t="green-6">TLS:** disabled</textStyle>\
**Key Space**: 3M keys\
**<textStyle t="green-6">Key size:** 18 Bytes (default valkey-benchamrk key size e.g</textStyle> `key#:0000000595196`<textStyle t="green-6">)</textStyle>\
**<textStyle t="green-6">Value size:** 512 bytes</textStyle>\
**io-threads:** none**** (only main thread)\
	**io-threads-do-reads**: no\
	**io-threads**: 1\
**hotkey-max-keys**: 16 (top-16) (flat array scanning, no heap)\
**hotkey-half-life-seconds**: 30 seconds\
**only for CMS**: \
	**CMS depth**: 4, **CMS height**: 16384\


<!-- table:a383b2fb-2e59-464a-bf9d-0a4580f9aa57 -->
| Sampling Ratio | MG (Throughput, Degradation) | CMS (Throughput, Degradation) | Space-Saving (Throughput, Degradation) |
| --- | --- | --- | --- |
| Hot key disabled | 211K (0.00%) | 211.5K (0.00%) | 210K (0.00%) |
| 1 | 209.5K (-0.71%) | 209.5K (-0.95%) | 209.5K (-0.24%) |
| 10 | 209.2K (-0.85%) | 207.5K (-1.89%) | 209.5K (-0.24%) |
| 25 | 209K (-0.95%) | 206.7K (-2.27%) | 207.5K (-1.19%) |
| 50 | 208.5K (-1.18%) | 204.5K (-3.31%) | 205.6K (-2.10%) |
| 75 | 206.2K (-2.27%) | 202K (-4.49%) | 204.5K (-2.62%) |
| 100 | 205.4K (-2.65%) | 200K (-5.44%) | 203.5K (-3.10%) |



**<textStyle t="green-6">Key size:** 4096 Bytes</textStyle>

<!-- table:a3c19905-2ec2-49d1-8947-70d80bb34b14 -->
| Sampling Ratio | MG (Throughput, Degradation) | CMS (Throughput, Degradation) | Space-Saving (Throughput, Degradation) |
| --- | --- | --- | --- |
| Hot key disabled | 115K (0.00%) | 113.2K (0.00%) | 113K (0.00%) |
| 1 | 114.3K (-0.61%) | 111.9K (-1.15%) | 112.3K (-0.62%) |
| 10 | 111K (-3.48%) | 103.4K (-8.66%) | 108.7K (-3.81%) |
| 25 | 108.2K (-5.91%) | 92.7K (-18.11%) | 104.1K (-7.88%) |
| 50 | 104.2K (-9.39%) | 78.9K (-30.30%) | 96.4K (-14.69%) |
| 75 | 100.3K (-12.78%) | 68.7K (-39.31%) | 91K (-19.47%) |
| 100 | 97K (-15.65%) | 61K (-46.11%) | 85.4K (-24.42%) |

## Recommendation

Weighing all of that together points to a single choice:

Space-Saving + threshold gate + lazy time-decay + configurable half-life-time:

- Zero structural false positives (earned > threshold gate).
- Tunable false negatives via the [count−error, count] band (confirmed vs possible).
- Simplest after MG; no hashing on lookupKey; tiny O(K) memory.
- <highlight t="yellow-1">We believe that with SIMD commands we can make the penalty on the hot path cheap even in high sampling rates since everything is stored in flat arrays (unlike the un-avoidable hashes required by the sketch algorithms).</highlight>
- Let you expose min-QPS and half-lifetime as the operator knob;

QPS calculation (under decay):

```
earned = count − error
scale  = 100 / sampling_ratio
qps    = (count − error/2) × scale × λ        // midpoint headline; λ = ln2/half_life
report iff (earned × scale × λ) > threshold   // FP-free lower-bound gate
```

## <textStyle t="red-4">=========STOP READING HERER=========</textStyle>

## Appendix — Space-Saving sketch (C)

To make the recommendation concrete, here is what that Space-Saving variant looks like in code.

Illustrative, not wired to Valkey RESP/config. Space-Saving core + lazy time-anchored decay + sampling + threshold gate with the `alpha` FP/FN knob.

```
#include <math.h>
#include <stdint.h>

#define HK_SLOTS      128       /* K >= ceil(1/theta); theta=1% -> 100, rounded up */
#define HK_TICK_US    100000    /* 100ms: amortize the O(K) decay sweep */
#define HK_MIN_EARNED 20.0      /* min sampled hits before a QPS is trusted */

typedef struct {
    uint64_t key;               /* key identity (hash or interned ptr) */
    double   count;             /* SS over-estimate (decayed)            */
    double   error;             /* inherited floor at admission (decayed)*/
    int      valid;
} hkSlot;

typedef struct {
    hkSlot   slots[HK_SLOTS];
    uint64_t last_decay_us;     /* global decay epoch (monotonic clock)  */
    double   lambda;            /* ln(2)/half_life_seconds: decay rate   */
    int      sampling_ratio;    /* percent 1..100; p = ratio/100         */
} hkSummary;

typedef struct { uint64_t key; double qps; double qps_err; } hkReport;

/* Lazy, time-anchored decay: advance ALL slots to `now` at most once per tick,
 * so the O(K) sweep is amortized and immune to cron stalls. Decay BOTH fields. */
static void hkDecayToNow(hkSummary *s, uint64_t now_us) {
    if (now_us <= s->last_decay_us) return;                 /* monotonic guard */
    uint64_t dt = now_us - s->last_decay_us;
    if (dt < HK_TICK_US) return;                            /* amortize */
    double f = exp(-s->lambda * (dt / 1e6));                /* d^elapsed */
    for (int i = 0; i < HK_SLOTS; i++) {
        s->slots[i].count *= f;
        s->slots[i].error *= f;
    }
    s->last_decay_us = now_us;
}

/* Hot-path observe: sample, then Space-Saving update. `r` is uniform [0,100)
 * from Valkey's PRNG (NOT rand()); `now_us` is monotonic. */
void hkObserve(hkSummary *s, uint64_t key, uint64_t now_us, int r) {
    if (r >= s->sampling_ratio) return;                     /* per-access Bernoulli sample */
    hkDecayToNow(s, now_us);                                /* one shared time reference */

    int min_i = 0;
    for (int i = 0; i < HK_SLOTS; i++) {
        hkSlot *sl = &s->slots[i];
        if (sl->valid && sl->key == key) { sl->count += 1.0; return; }   /* real hit */
        if (!sl->valid) min_i = i;                          /* empty beats any */
        else if (s->slots[min_i].valid && sl->count < s->slots[min_i].count) min_i = i;
    }

    hkSlot *m = &s->slots[min_i];
    if (!m->valid) {                                        /* free slot */
        m->key = key; m->count = 1.0; m->error = 0.0; m->valid = 1;
    } else {                                                /* replace-min */
        m->error = m->count;                                /* inherited floor */
        m->count = m->count + 1.0;                          /* count = min+1 */
        m->key   = key;
    }
}

/* GET: report keys above threshold_qps.
 * alpha in [0,1]: report gate = count - alpha*error.
 *   alpha=1 -> lower bound -> FP-free (max FN);  alpha=0 -> upper bound -> FN-free (max FP).
 * Headline QPS = midpoint (independent of alpha). overflow => hot set may exceed K. */
int hkGet(hkSummary *s, uint64_t now_us, double threshold_qps, double alpha,
          hkReport *out, int out_max, int *overflow) {
    hkDecayToNow(s, now_us);
    double scale = 100.0 / s->sampling_ratio;
    double k     = scale * s->lambda;                       /* sampled count -> real qps */
    double min_count = 1.0/0.0;                             /* INFINITY */
    int n_valid = 0, n = 0;

    for (int i = 0; i < HK_SLOTS && n < out_max; i++) {
        hkSlot *sl = &s->slots[i];
        if (!sl->valid) continue;
        n_valid++;
        if (sl->count < min_count) min_count = sl->count;

        double earned = sl->count - sl->error;              /* lower bound */
        if (earned < HK_MIN_EARNED) continue;               /* sampling-noise guard */

        double gate = sl->count - alpha * sl->error;        /* the alpha knob */
        if (gate * k <= threshold_qps) continue;            /* below the bar */

        out[n].key     = sl->key;
        out[n].qps     = (sl->count - sl->error/2.0) * k;   /* midpoint headline */
        out[n].qps_err = (sl->error / 2.0) * k;             /* structural band ± */
        n++;
    }

    *overflow = (n_valid == HK_SLOTS) && (min_count * k > threshold_qps);
    return n;   /* n==0 && !*overflow -> genuinely no hot keys */
}
```

```
  how ot know what value to set to half_time? what should be considered?
   
● Thinking
  ...+2 lines above
  The mean lifetime of a decaying count is roughly 1.44 times the half-life, so after that period a stopped key's count drops by half, and after several
  half-lives it falls below the eviction threshold. I need to weigh several practical considerations: how quickly you need to detect new hotspots (which
  takes about one mean lifetime to fully register), how long you want recently-hot keys to remain visible after they stop being accessed, and the
  noise-smoothness tradeoff where shorter half-lives react to bursts but produce noisier estimates while longer half-lives are stable but lag behind
  reality. There's also a coupling with sampling rate—shortening the half-life reduces the effective sample count in the decay window, which increases
  relative error, so you may need to increase sampling to maintain accuracy. The eviction behavior also depends on half-life: hotter keys with higher
  counts take longer to fade below the eviction floor, which is the intended behavior.
  
  For practical selection, I'd think about what recent time window I want the QPS averaged over—that window is roughly 1.44 times the half-life. For
  incident debugging I'd use a short half-life of 1-5 seconds to catch current hotspots responsively, while for dashboards and trends I'd prefer 30-300
  seconds for a smooth, stable leaderboard. To ensure reliable detection at a given QPS threshold, I need enough sampled hits within the decay
  horizon—roughly (true_qps × sampling_rate/100) × mean_lifetime should be at least 20 or so, which sets a floor on the half-life. The decay tick runs
  every 100ms, so the half-life should comfortably exceed that. The reassuring part is that accuracy at steady state doesn't depend on half-life choice,
  so I'm really just tuning responsiveness and smoothness rather than risking correctness.
  Half-life is purely a responsiveness vs. smoothness knob — it does not affect steady-state QPS accuracy. I showed earlier that qps = count × λ × scale
   recovers the true rate regardless of half-life, because a key arriving at rate r settles at count = r/λ. So you can't get it "wrong" for correctness;
  you only trade reactivity against stability.
  
  Here's what actually shifts as you change it.
  
  What half-life controls
  
  The decay horizon (effective averaging window) is W_eff = 1/λ = half_life / ln2 ≈ 1.44 × half_life. Think of QPS as an exponentially-weighted average
  over roughly W_eff seconds.
  
  - A newly-hot key takes ~`W_eff` to fully register.
  - A key that goes cold halves every half_life and disappears from the summary after ~5–7 half-lives (when its effective count drops below the 0.5
  eviction floor).
  
  Factors to consider
  
  1. Detection latency you can tolerate.
  
  Debugging a live CPU spike "right now"? Short half-life (1–5s) so the current hotspot dominates quickly. Building a trend dashboard? Longer (30–300s)
  for a stable leaderboard.
  
  2. How long a cooled-off key should stay visible.
  
  Short half-life = it vanishes fast (good for "what's hot this instant"). Long = it lingers (good for "what's been hot recently").
  
  3. Statistical noise — this couples with the sampling rate.
  
  The number of sampled hits inside the horizon is roughly:
  
  effective_samples ≈ true_qps × (sampling_ratio/100) × W_eff
  
  Relative QPS error ≈ 1/√(effective_samples). So a short half-life with low sampling gives twitchy, unreliable numbers. If you shorten the half-life,
  you may need to raise hotkey-sampling-ratio to keep estimates trustworthy.
  
  4. The minimum QPS you want to detect reliably sets a floor on half-life.
  Pick the smallest rate you care about and require ~20 samples in the horizon:
  
  W_eff ≥ 20 / (min_qps × sampling_ratio/100)
  half_life ≥ W_eff / 1.44
  
  Example: detect keys ≥ 500 QPS at 1% sampling → W_eff ≥ 20/(500×0.01) = 4s → half_life ≥ ~2.8s.
  
  A simple way to choose
  
  Decide the recency window you want QPS averaged over, then:
  
  half_life ≈ desired_recency_window / 1.44
  
  ┌──────────────────────────────┬────────────────┬───────────┐
  │ Use case                     │ Recency window │ half-life │
  ├──────────────────────────────┼────────────────┼───────────┤
  │ Live incident triage         │ ~2–5 s         │ 1–3 s     │
  ├──────────────────────────────┼────────────────┼───────────┤
  │ General monitoring (default) │ ~40 s          │ 30 s      │
  ├──────────────────────────────┼────────────────┼───────────┤
  │ Trend / capacity planning    │ minutes        │ 120–300 s │
  └──────────────────────────────┴────────────────┴───────────┘
  
  Practical guidance
  
  - Start at the default (30s). If hotspots feel slow to appear or stale keys linger too long, lower it. If the leaderboard flickers or QPS numbers jump
  around, raise it (or raise sampling).
  - Keep it well above the 100ms decay tick (the 1s minimum already ensures this).
  - If you run short half-lives, bump hotkey-sampling-ratio so each key still accumulates enough samples in the horizon.
```