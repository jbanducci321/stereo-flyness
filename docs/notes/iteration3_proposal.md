# Iteration 3: getting further where the fly now fails, a proposal for discussion

*Jacob, 2026-12-06. **A draft for Shannyn; nothing here is logged or agreed.** Iteration 2 (Part 2) is finished and isn't changed by anything below. Iteration 3 starts only once Part 2's read-through is done and the code is tagged `v2.0-exploratory`. We agreed on 2026-12-05 not to run 500 extra Stereo Madness seeds, and to put the effort into a third iteration instead.*

## Where iteration 2 ended

The fly of record with fix 1 (ii) reached a **median 9.2%** of Stereo Madness, seeds 100–199 (D62). The furthest run reached 15.0%, and none reached the ship.

| Where runs ended (of 100) | Runs | Whose limit | What we know |
|---|---|---|---|
| The double spike, x 2382–2418 | 50 | **The fly's** | The first spike's spread (37.1 ± 7.3°, R2) straddles the obstacle's 38° edge, so the fly clears it about half the time (48%, D57), as predicted (D56). Moving the mean would be tuning (D63). |
| The spike on blocks, x 3072–3078 | 37 | **Ours** (interpretation, D62) | Our encoding shows the spike and its block as one 60-unit column (D44 (b)), so it looms early and the fly jumps too soon. All 37 died on the spike. |
| Earlier spike strips | 12 | Mostly the fly's (to be checked) | |
| The long pit strip, x 3760.5–4489.5 | 1 | **The fly's** | These are gaps away from the edge, which fix 1 can't warn about (k = 2: 1 of 25 held-out, D61). |
| The pits after the raised platform | 0 | Fixed (fix 1) | |

Training and held-out levels show the same pattern: the runs fix 1 frees mostly die next at the double spike (D57, D61).

**The failure map (2026-12-06; local, from run logs already on disk, no new runs; `results/iteration3_prep/failure_map/`).** It reproduces D57's, D61's and D62's death counts exactly. Everything below is from the logs, and the attributions are interpretation.
- **Stereo Madness, fix 1, 100 deaths:** 99 jumped too early, 1 other (the long pit strip). None jumped too late, and none failed to jump. In Part 1, all 35 deaths in the pits were "no jump".
- **Double spike:** every death pressed at θ ≤ 37.1°, and every clear (38) at ≥ 37.8°, with no overlap. That's the spread straddling a boundary just above the fly's mean, as D56 predicted.
- **x 3072:** the logged θ matches the merged 0–60 column exactly, and is 1.9× what the spike alone would give at that distance. Deaths pressed at 26.7–39.8°; the one run that got past pressed at 43.9°.
- **Generated levels with fix 1 (training and held-out), 320 deaths in 330 runs:** 194 too early, 76 too late, 50 no jump. By cause:
  - the double spike, 88;
  - k = 2 drops walked off without a jump, 44;
  - landing short of a 2-high face, 42;
  - slabs, 36 (all late: the slab never looms);
  - gap-2 pairs, 35;
  - triple spikes and gap-1 pairs, 29.
  - Rough split (interpretation): ~98 to our encoding, ~177 to the fly's timing, 46 unattributed.
- **New, to check:**
  - gap-2 pairs fail the opposite way to the double spike (deaths fire *later* than clears), apparently because the second spike drops out of view after landing;
  - 23 of 77 "fix-case drop" deaths hit the 2-high face before the pits, not the pits.
- **Two wording corrections for the log:**
  - D62 says all 37 runs at x 3072 "came down on the spike". 36 did; seed 177 landed just short and walked in.
  - D54's "fires at ~36–38°" at the double spike: Part 1's fatal presses span 20–37°.

**The spike-on-block mechanism (draft design note, `results/iteration3_prep/spike_on_block/design_note_draft.md`; scripted-cube geometry, not a fly result).**
- **Where it happens:** `interface/encoding.py` `obstacles()` merges touching cells in a column regardless of kind (line 86), so a block plus the spike on it becomes one 0–60 object.
- **What that costs:** standing on a 1-block row, the merged column reaches 39° at a gap of 82, the spike alone only at 42, so the jump comes ~128 ms early and lands on the spike. Under the fly's spread (37.1 ± 7.3°), about 24% of approaches clear today, against about 97% if the spike were seen by itself.
- **Where the feature appears in our levels:** iteration-1 training 22 levels, iteration-2 training 8, iteration-1 held-out 9, iteration-2 held-out 11. That's enough for training checks; the judge has to be a third held-out suite.

## What iteration 3 is, and isn't

- **It is:** fixing what limits the fly next, in two kinds of change:
  - **Our encoding's limits** (like fix 1), which are ours to fix.
  - **New pieces of the fly's own circuitry,** a new input pathway or readout, following Shannyn's thread from D2 item 5: *replace a piece of our code with a piece of the fly's own circuitry, rather than add more foresight on our side.*
- **It isn't:**
  - a test on Stereo Madness, which has been seen since Part 1;
  - a way to make the fly win by having our code decide when or how to jump (D58's line holds).
- **The connectome stays frozen.** A new readout reads neurons the model already has, and its wiring is unchanged.

## Proposed rules (to become D64 once agreed)

1. **D55's rules carry over:**
   - the connectome stays frozen;
   - one change at a time, each with a dated design note, Shannyn's biology argument, predictions and a no-brain gate, written before it runs;
   - training levels first, then held-out;
   - at most one revision per fix;
   - at most 2–3 new dials across the iteration, set on training levels only;
   - fixes are judged by "gets past the feature" with a sign test.
2. **A third held-out suite** (iteration 3's own seed range), built unopened, with each fix's feature in ranges fixed from the game's physics. It's opened **once, at the end of iteration 3**. Part 2's held-out suite is spent (L2), so it becomes a no-harm check, alongside iteration 1's.
3. **Stereo Madness shows only how far the fly gets:**
   - fresh seeds from 200 onwards;
   - N fixed before the set and agreed by both of us;
   - one set at the end of iteration 3, as D60 was.
4. **Separate folders and configs** (`results/iteration3/`, `configs/iteration3/`).
5. **Labels:** "exploratory (iteration 3): interface adjusted after seeing Stereo Madness; brain wiring unchanged", with a separate line for a new readout if there is one. The replay viewer already has the slot for this (#104).
6. **The fly of record stays at the measured 39° mean** (D63). Any variant is labelled and reported second.

## Candidate fixes, in proposed order

**Fix 4: the spike-on-block encoding (ours; Jacob leads).**
- **What it fixes:** at x 3072 the fly jumps too soon because the spike and its block loom as one object. Showing each hazard as its own object would let it loom at its own size.
- **Why it's first:**
  - it's a limit of our encoding, already named in Part 1 (D44 (b)) and Part 2 (L2);
  - it's the cheapest fix;
  - it decides nothing for the fly.
- **Options in the draft note:**
  - (0) report it as a limit;
  - **A2, support clip (the draft's recommendation):** while the cube stands on a raised surface that runs level and unbroken to the object, hide the part of the object below that surface. That's plain occlusion, extending D47's floor clip. It adds no new dial, leaves fix 1's frames identical, and shows nothing new, so landing onto things stays invisible;
  - A1, occlusion everywhere: changes θ on 96 of 100 training levels, so it's too broad and would be reported beside A2 only;
  - B, separate objects by kind: reverses D41 ("the fly can't tell them apart"), so it's our code deciding what the threat is, and is declined.
  - The draft's candidate gate: the spread-aware ideal fly clears ≥ 85% of spikes on blocks on both training suites, and nothing else changes. The gate and predictions are for Shannyn to set.
- **Its limits:** it must be defined for any spike on any raised block, never from Stereo Madness's layout, and checked on generated levels that contain the feature. It moves the wall forward, not the median: the double spike still comes first.

**Fix 5: a second take-off mode (the fly's own circuitry; Shannyn leads the biology).**
- **What it fixes:** the double spike, the biggest wall (50 of 100).
- **Why:** flies have a slower take-off through parallel pathways, chosen by when the Giant Fiber spikes relative to them (von Reyn et al. 2014; D2 item 5). That's a second jump timing chosen by the fly's own spikes, not by us, and the honest route past a one-shot reflex's spread.
- **What it needs first:**
  1. those descending neurons identified in v783 (checked against `Completeness_783.csv`);
  2. a readout rule and its biology argument;
  3. a no-brain check of whether a second, later timing would clear the double spike at all.
- **Its risk:** if the pathways can't be identified with confidence, it stops there and is reported as future work.

**Later, only if the first two let runs reach them:**
- **Gaps away from the edge** (the long pit strip, k = 2). These need a distance cue, not an earlier warning (D2 item 5), with no mapped circuit yet, so they're likely future work.
- **The ship's descent** (D53, D59). Its condition stays: only once a run reaches a ship section.

## Questions for Shannyn

1. Do the rules above work as the basis for D64? What would you change?
2. Fix 4 first, then fix 5? Or both in parallel, since they touch different code (encoding vs readout)?
3. **Fix 5:** do you think the long-mode take-off pathways can be identified in v783 well enough to read out? Would you want to lead that search? I can pull candidate IDs from the data to start you off, if that helps.
4. **The third held-out suite:** build it now, before either fix is designed in detail (so it can't be shaped by them), or after the design notes fix its features?
5. Is a set of Stereo Madness runs at the end of iteration 3 (N fixed in advance, as D60) the right way to show how far the fly gets?

## Shannyn's answers

*(to be filled in)*
