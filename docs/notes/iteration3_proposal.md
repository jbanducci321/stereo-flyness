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

**Evidence being gathered (local, no new runs):**
- **A failure map** from every iteration-2 run already on disk. For each death it records what the fly was shown, when it fired, and whether it was early, late or never (`results/iteration3_prep/failure_map/`).
- **A draft design note for the spike-on-block encoding** (`results/iteration3_prep/spike_on_block/`). Both will be summarised here once they're done.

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
