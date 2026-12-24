# The rules, in full

Part of `photo-to-3d-loop`. Read the matching rule before writing a critic prompt, building a critic's number, moving a camera, or accepting, rejecting or overriding a round. The parallel-component section rule 13 mentions is in `parallel-workers.md`; the contact sheet is in `../SKILL.md`.

## 🔴 The rules, all earned

### 1. A fresh critic sub-agent every round. Never self-judgement.

> *"AI is not very good at judging its own work, so we don't want the same model creating it that's
> also judging it."*

New agent, no memory of prior rounds, so it cannot defend its earlier verdicts. **No v(N+1) until the
critic on vN lands.** This rule exists because it was broken once, on round two, when the critic was
slow and someone was waiting: the measured ratios that went into that version were real, but the
judgement behind it was the builder marking its own homework.

### 2. Launch the critic WITHOUT write tools, not merely told to be read-only.

A critic once wrote a whole new scoring file into the working tree despite an explicit *"you are
read-only: you write criticism, not code"* in its prompt. **A read-only instruction is not an
enforcement mechanism.** Use an agent type that has no Edit/Write at all (`Explore` works). Then
**audit the working tree at the end of every session** and confirm every changed file was changed by
someone who meant to change it — that audit is what caught it.

### 3. Critic for form, ruler for ratios.

Across twenty rounds, critics were excellent at **everything only eyes catch** and repeatedly wrong
on numbers.

**Only a critic found these** — no measurement would have: a phantom backplate wing · a seam across
the front face · the call to rebuild as one monolithic body · two separately invented flanges · a
mount plate breaking the outline · keyholes modelled as proud spheres when they should be recesses ·
apertures modelled as applied tabs when they should be voids · a lens reading as a glossy ball, then
overshooting to a flat decal · fins buried inside their own backing plate ("the rear has no fins at
all") · a port standing out of the top of the device · the missing port cluster.

**Confidently wrong, every one of them a quantity a ruler settles:** uniform-depth profile · taper
direction · plate W:H · rear fin-field width · spine width · fin pitch (five readings on record
spanning 29%) · heatsink pocket rim height · lens protrusion.

#### 🔴 MEASURED 2026-08-19 — this rule was right in kind and wrong in WEIGHT

A controlled three-arm trial (11-part workbench, one model, identical 3-round budget, fresh critic
per round, ground truth authored before any render and never shown to a builder):

| arm | feedback channel | mean per-part dim error | parts within 5% |
|---|---|---|---|
| A | visual critique only | **10.95%** | **0 / 11** |
| B | per-part NUMERIC only | **2.48%** | 7 / 11 |
| C | both | **2.73%** | 7 / 11 |

**Arm B's round-1 model already matched arm A's round-3 model.** Numeric-bearing arms beat
visual-only by ~4×.

🔴 **The correction this forces is a REWEIGHTING, not a rebuild — and the distinction is exact.**
This skill already carries a numeric instrument, and this very rule already says *ruler for ratios*.
But its ruler is a **GLOBAL SILHOUETTE SCALAR**. What actually won was **PER-PART DIMENSIONAL
QUERIES** — every part's extents, checked individually against the reference. Promote that to a
first-class channel; a single whole-model number is not the same instrument and never was.

⚠️ **Do NOT read this as "drop the critic."** Three results forbid it:
1. **Visual feedback DID improve performance** — monotone across all three rounds, no plateau. A flat
   reading of *"visual feedback does not improve performance"* (CADTests) is not what this measured.
2. **Numeric alone has its own failure mode, and it is a nasty one.** Arm B built a shelf as an
   **82 mm beam instead of a 23 mm board**, because at 6° elevation the visible top boundary of a
   horizontal member is its **BACK edge**. That is a projection-reading error: the ruler faithfully
   measured the wrong thing. **A critic catches it instantly.**
3. **Arm C posted the best part-POSITION accuracy of any arm by 5×** (0.04% of height). Pictures buy
   **assembly** correctness even where they do not buy **dimensional** correctness.

**So the end state is arm C's design — both channels, reweighted toward per-part numeric — not arm B's.**
⚠️ **n = 1 complete trial.** B vs C (2.48 vs 2.73) is a tie inside unmeasured variance; the defensible
claim is *numeric-bearing beats visual-only*, not *numeric-only wins*.

**The sharpest single symptom: the visual arm cannot locate its own error.** It reported the legs
"15% under" when they were **22% over**, and called depth the weakest axis when height was 2× worse.
A critic tells you *that* something is wrong far more reliably than *which way* or *by how much*.

### 4. Make the critic state its METHOD, and cap its findings.

Every report on the project whose numbers survived re-measurement **said how it measured** (circle
fit over 103 sample rows per corner; scanline analysis of the rear silhouette). Every report that
failed verification made **bare assertions**. Asking for the method appears to buy the accuracy, and
it costs one line in the prompt.

The `design-loop` critic disciplines apply unchanged: blind it to authorship, cap the findings so it
has to rank, require a citation for every claim, and never hand it the build transcript.

### 5. 🔴 A critic's number FOR THE MODEL is measured off a RENDER. Yours can be queried exactly.

**Two critics in a row were wrong in this precise way.** One measured the rendered spine at 0.096 W
when the model *builds* it at 0.110 W and the photograph says 0.112 W — the render reads narrow
because neighbouring parts overhang it. The other reported the model's fin pitch from a render at
0.0203 W against a designed 0.0177 W.

**The PHOTOGRAPH half of a critic's ratio is the half worth having.** Check every *"the model is X"*
claim against the mesh before believing it.

### 6. Never build an unverified critic number. Verify first, then build.

Applied consistently this produced three *confirmations* (a bezel corner radius that turned out to be
a ×2.3 model error, two aperture dimensions, a cube corner radius) and one **refutation by an order
of magnitude** — a claimed 0.047 H lens protrusion against a measured 0.004 H, which would have
pushed the lens through a module depth four independent measurements agree on.

⚠️ **Not reproducing a number is not the same as disproving it.** One critic's aperture figures were
logged unbuilt for three rounds because the measurement could not be reproduced — then a better
method reproduced them to within 8% and they were built. **Record WHY the verification failed, not
just that it did**, so the next session starts from the diagnosis instead of repeating the attempt.

### 7. 🔴 A ratio is only as good as the two things it divides.

**Three headline edits were withheld after verification, and each would have damaged a correct part.**
All three are the same failure wearing different clothes — the critic divided two numbers that are
not *of the same thing*:

| what it compared | the actual mismatch |
|---|---|
| model's heatsink **pocket rim** ÷ photo's **fins** | wrong feature. Its ×0.774 edit would have shrunk a correct part 23%, below every photo reading |
| model's **rendered** spine ÷ photo's spine | right feature, wrong source. The design value was already correct to 2% |
| photo's rim at **columns 0.05/0.94** ÷ model's rim at **columns 0.30-0.65** | right feature, **wrong place on the part**. The pocket spans 0.125-0.875 — at column 0.05 there is no rim to measure |

The third is the subtlest and the one to watch for: **the mismatch was in WHERE on the part each
number was taken, not in which part.** *"Which feature is this number of, and where on it"* is
exactly what a confident report will not tell you.

### 8. Never fit a camera AZIMUTH or ELEVATION to make a score match. Roll is different.

It is circular, and it hides model errors by **rotating the defect out of view**. One sweep found an
azimuth/elevation that scored −0.8% against the rig's +13.7% — rendered beside the photograph, the
"better" pose was obviously rotated far past the photo's viewpoint. It was fixing the number by
hiding the defect.

**Fit to the photograph's apparent VIEWPOINT**, chosen by rendering a grid of candidates beside the
photograph and *looking*. A ratio match is a necessary condition, never a sufficient one.

🔴 **ROLL may be fitted.** Roll is presentation, not viewpoint: it cannot change which faces are
visible, so it cannot conceal geometry. Product styling shots are routinely tilted in the image
plane, and that tilt inflates their axis-aligned bounding box; the render should carry it.

⚠️ **Carry the roll on the RENDER and use the photograph exactly as shot.** A camera fitter that
rolled the camera *and* de-rolled the photo left every pair misaligned by twice the roll. It reported
one view's baseline as 74.1% against a true 82.0%, then "recovered" the missing 8 points by swinging
elevation 36°. ⭐ **When a new instrument reports a baseline, check it against the instrument you
already trust before believing anything downstream of it.**

**The mesh-or-rig diagnostic:** freeze the mesh, move only the camera, score full-silhouette IoU
(never a scalar ratio — a great many wrong viewpoints satisfy a scalar). Fit focal length **only on
the views whose pose is not in dispute**; if one focal improves all of those simultaneously, that is
evidence about the *lens*, because their poses were never free parameters. If a bad view snaps into
place with the mesh frozen, the mesh was never the problem. **Its error is then not evidence about
the mesh and must not be spent on the mesh.**

⭐ **REFINEMENT, 2026-08-18 — the ban is on the EVIDENCE, not on the parameter.** A naive reading of
this rule would have blocked a correct fix, so state it precisely:

> **Banned:** nudging azimuth/elevation until a SCORE improves.
> **Required, where it is available:** RECOVERING azimuth/elevation from measurable image geometry.

On the crib build a worker fitted the two front corner-post edges against the carpet to **rms 0.12 px**,
put the vertical vanishing point at (419.5, 2388) and derived a camera pitch of **23.1°** where the rig
had 10°. It also showed the horizontal VP was effectively at infinity — three lines that must be
parallel in 3D intersected at x = −52000, −18200 and **+275000**, not even agreeing in sign — so
azimuth was ~2°, not 12°. That is photogrammetry, not score-chasing, and it was confirmed by rendering
10 / 20 / 23 beside the photograph before adoption: at 10° you look ACROSS the guard rail at the back
panel; at 23° you look OVER it onto the mattress, which is what the photo shows.

**The distinguishing test: could this adjustment hide a geometry error?** Score-fitting can, which is
why it is banned. A pose recovered from vanishing points cannot — it is constrained by the image
independently of the model, and it is falsifiable *before* you look at any score. **Recover the pose
first, then never touch it again.**

⚠️ And give the rig a **roll** term. Hand-held reference photos are rarely level (2.6° here), and
without a roll parameter that tilt gets silently absorbed into az/el, corrupting the two parameters
you most need to keep honest.

### 9. A reject path is mandatory, and a rejection must be traced to a CAUSE.

A loop that commits every round cannot converge: it trades a solved view for an unsolved one, then
trades back, and the next critic argues about the damage. **Verified acceptance** — commit only if
the global score improves **AND** no view already at or above a "solved" threshold degrades by more
than a tolerance. Rule two is the important half.

#### 🔴 MEASURED 2026-08-19 — this gate is doing more work than anyone realised. Name its winner.

**The loop is a SAMPLER, not a monotonic improver, and that is now measured on this harness:** two
independent 6-round loops, 12 round-transitions, every round applied mechanically from a fresh
critic's JSON. **3 of 12 rounds (25%) made the model WORSE, and BOTH loops ended off their peak** —
by 2.85pp and 2.49pp. Trajectories oscillated hard: one parameter went +38.5% → −3.5% → +27.2% →
+1.7% → −16.6% as three consecutive fresh critics measured the same tube off renders and disagreed
by 44 points.

⭐ **The good news: replaying this gate over those candidates captured 100% of the available
best-of-N benefit in both loops** — it correctly rejected every worse round and landed on the peak.
Keeping best scored +25.46pp mean gain vs +22.79pp for keeping final; **best-of-N is worth ~+11.7%**,
which is real but far smaller than the published +10.8-vs-+6.1 (a 77% edge).

**So the change is ten lines of insurance, not a redesign: TAG THE CHAMPION.** The gate already
refuses bad rounds, but nothing in the harness ever *names* the best iterate, and this rule documents
three human overrides — every one a chance to lose the peak by hand. Add a `best` tag, and **render
the deliverable from that tag, never from HEAD.**

⚠️ **Do NOT switch the critic to absolute scoring to support this.** Measured on the same data:
pairwise Copeland ranking scored **ρ = 1.000** with zero cycles; absolute 1-10 scoring scored
**ρ = 0.90**, gave 3 of 5 candidates a different integer from two fresh critics, and handed two
candidates 10.2pp apart the same 8. This skill already avoids absolute scoring (rule 4) — keep it.
**Add pairwise only as a tiebreak inside ~1pp, and flip presentation order only there:** position
bias was **0% when the real gap was ≥2.46pp** and **33% when it was ≤0.27pp**. Order-flipping earns
its doubled cost at near-ties and nowhere else.


**But a gate that fires without a diagnosis is a coin toss with a number attached.** Three overrides
are on the record across twenty rounds and every one carries a falsifiable test:

- The model to copy: the gate rejected on the rear view. The cause was traced to a **perspective
  crossover** (from behind, the near rear face stops being the widest thing subtended and the far
  front face takes over). The arithmetic predicted −4.15% in the linear regime and saturation below a
  computable threshold. **A parameter sweep was actually run** and measured −4.2%, then measured
  identical values on both sides of the predicted saturation point. Four rounds later the crossover
  reversed exactly as the model of it predicts, confirming the diagnosis a second time.
- Twice more, the same species: **a single global IoU number was the wrong instrument for the change
  being judged** — once for a change interior to every silhouette, once for a projection correction
  whose apparent cost was two reference photographs disagreeing with each other.

**An override must ship with the test that explains the regression. An override that is logged
silently is not a reject path.**

**Oscillation monitor:** deterministic, no model call. If a view's error has changed sign twice
across the recorded history, that view is OSCILLATING and more rounds of the same edit will not fix
it.

### 10. 🔴 A human who has physically handled the object outranks every critic and every metric.

**The decisive example, and it is the most important paragraph in this file.** After fifteen rounds
the user said the sides curve inward and the model looked too thick. Both claims were right.

The body had been built as the **intersection of two straight extrusions** — an excellent
construction that got everything else right, because the front silhouette is then exactly the
photographed outline and the profile exactly the photographed section, by construction rather than by
tuning. But a straight extrusion makes half-width **independent of depth**, so every flank was an
*exactly flat plane, by construction*.

**Four rounds of critics missed it. Here is why it matters: from the front, the rear and both
profiles, a flat flank and a convex one cast the identical silhouette.** The metric was structurally
blind to it. An earlier critic had explicitly asked for *"a flat side plane"*, and that half of its
instruction was superseded by a person who had held the part.

His second claim held too. Once the flanks curved, depth was re-measured band by band against both
profile photographs and came out **correct with no change at all** — the model splits the two
photographs in every band of the main body. **The "too thick" read was the flat sides**, exactly as
he had guessed.

Every critic has only ever seen photographs. **Do not require the metric to confirm him before
acting, and do not let a fresh critic talk you out of it.**

⚠️ **The corollary, learned four rounds later.** A later critic said the corrected flank had gone
too far and had no flat interval. It was right about **where** the curvature sits (the rear ~30%, not
the whole flank) and wrong to imply the *amount* should shrink. **Refine the shape on measurement; do
not let it erode the amount he reported.**

### 11. Know what your metric cannot see.

**Six consecutive verified, correct changes moved the mean IoU by 0.0pp** — a ×2.3 bezel-radius
correction, four applied tabs becoming real apertures, a heatsink spine that made the mounts visible
for the first time, measured aperture dimensions, a cube corner radius, a lens barrel. Every one is
visible beside the photograph. Every one is **interior to every silhouette**, and a silhouette
objective cannot arbitrate an interior feature.

**A loop that listens only to that number will refuse correct work.**

#### 🔴 MEASURED 2026-08-19 — the compression is now quantified, twice, independently

Two separate controlled trials put numbers on how badly IoU flattens real error:

- **A 4.4× accuracy difference shows up as 6.8 IoU points.** (Arm A 10.95% error → 0.9239 IoU;
  arm B 2.48% → 0.9915.) The metric moves, but nowhere near proportionally.
- **IoU is ~15× less sensitive to a small feature than to a large one.** On a mug, the handle versus
  body height. One round posted **the best IoU to that point while carrying a +27% dimensional
  error**, and in a second loop **the IoU winner was not the dimensional winner.**

⚠️ Note one trial reproduced *compression* but **did NOT** reproduce a rank *inversion*; the other did.
So treat inversion as demonstrated-possible, not guaranteed. Either way the operational rule is the
same: **IoU is a trend tracker, never an accept/reject gate on its own** — pair it with per-part
dimensional checks (see rule 3), which is the channel that actually resolves the error IoU is hiding.


So the documented stop condition — three consecutive rounds without the mean improving — has to be
read with a diagnosis attached. Twice on this project the honest reading was not *"the model stopped
improving"* but **"the instrument stopped being able to measure it."** When the remaining error is
(a) two references that disagree with each other and (b) photographs at orientations your rig cannot
reproduce, both sources are **outside the mesh** and no mesh work will move them.

⚠️ **And a metric that does not move is not the same as a metric that is right.** One correction
grew a visible tab off the bottom silhouette and **the rear IoU went UP.** The render is what caught
it.

---

### 12. 🔴 Disqualify the instrument on physics before you read its output as data

Earned 2026-08-18, and it cost a correct finding two rejections.

A worker reported the model stood ~45% too tall and correctly noted that its finding **contradicted a
frozen constant the head had changed minutes earlier**. The head checked twice and twice concluded
"the model is fine." Both checks were broken, in the same way — **neither validated its own output
for physical plausibility**:

- a peak-finding detector returned slat pitches of **3, 10, 14 and 23 px for one panel**. One panel
  has ONE pitch. That output disqualifies the detector; it is not data to be averaged or reasoned
  from.
- a contiguity-free `max - min` over "dark rows" silently spanned **two separate dark regions** with
  a bright mattress between them, turning a 111 px gap into 335 px. It failed silently and in the
  confident direction.

The right answer took twenty seconds: **crop the photograph and look at it.**

**The rules:**
- **State the physical invariant your instrument must satisfy, and check it first.** One panel, one
  pitch. One object, one silhouette. Monotonic where the geometry is monotonic. An instrument that
  violates its own invariant has failed a self-test and its answer is void — not weak evidence, void.
- **Assert contiguity before treating `min`/`max` as an extent.** Gaps are invisible to a range and
  always inflate it.
- 🔴 **When a finding contradicts something YOU just changed, that is the moment of maximum bias, not
  a licence for extra scepticism toward the finding.** Weight it UP. The instinct runs the other way,
  which is exactly why it needs writing down.
- **Re-running a check is not verification when both runs share a defect class.** Two checks that
  fail the same way agree with each other and tell you nothing.
- ⭐ **When two instruments disagree, stop computing and LOOK.** Same lesson as the contact sheet, and
  the same lesson as a human who has handled the object outranking the metric.

### 13. 🔴 Assert the STRUCTURE mechanically. A render cannot show you a part that is inside another part.

Added 2026-08-19, after a checker built for exactly this found a real defect in a model this project
had already **shipped**.

**The defect class:** floating parts, sunk parts, parts jammed through each other, orphans touching
nothing, and duplicated members. 3DCodeBench names it the #1 measured failure of LLM-generated 3D —
*"successful renders still suffer from disconnected or floating 3D geometric components"* — and this
loop had **nothing** that caught any of it. A leg 2 mm off the floor renders perfectly.

**What it found on the shipped crib:** `deck_left` sits **87% inside** `endL_botrail` — the same
physical member modelled **twice, in two different files** (`base_legs.py` and `end_panels.py`),
mirrored on both sides. 🔴 **And `joints.py` passed it**, because the joint contract asserts Z LEVELS
and never asserts CO-OCCUPANCY. Two parts can agree perfectly on their shared edge and still be the
same board built twice. **This is the parallel-component-decomposition failure mode** (see that
section above) landing in production, undetected, because every instrument pointed at surfaces.

**Run a structural mesh checker every round (one is not bundled in this plugin; the author's lives in a private repo, so write your own against the five checks below).** Five checks: loose-part count,
ground contact, interpenetration, orphans, symmetry residual. Returns JSON with named offenders and
propagates an exit code, so it gates without parsing.

**Measured cost and reliability:** **8/8 injected defects caught** · **0/30 false positives** on
randomised clean assemblies · **37.8 ms for 78 parts** (67.6 ms under load) against **1,342 ms** for
a single 512² render. **The whole suite costs 3-5% of one render.** There is no budget argument
against running it.

⚠️ **Three honest costs, so it does not get switched off in frustration:**
- The real crib needed **5 `ignore_pairs`** to go from 35 findings to 3. Legitimate joinery, an
  organic toy, and an un-notched sheet all trip it. **Tune the spec once, per model.**
- **Whole-model symmetry is the check that produces useless noise** — asserting it on the crib gave
  9 false positives because the guard rail deliberately covers only one half. Assert symmetry on
  PARTS, not on models.
- `interpenetration` is the check that breaks first if the loop starts producing rotated parts: at
  45°, 41 slat pairs post phantom AABB overlaps peaking at 0.2045 against a 0.25 gate. **20% headroom.**

🔴 **A checker that has never caught anything is not a checker.** Before trusting it on a new model,
inject a defect you know about and confirm it fires. The module's own tests caught three bugs in
itself this way, including one that gave a 100% false-positive rate on legitimate tenons.
