# Measurement

Part of `photo-to-3d-loop`. Read this before measuring anything off a photograph or a render, and whenever a number looks odd. "Rule N" and "the critic rules" mean `rules.md`.

## 🔴 Measurement — where most of the pain was

### Renders: measure the ALPHA matte. Never brightness.

Render with `film_transparent = True` and measure the alpha channel. It is exact and immune to how
dark a material happens to be.

**Brightness thresholding cannot work.** The ground renders at **21% grey** and dark materials are
*darker than the background*, so no cutoff separates them. A brightness threshold returned *"the
object fills every row"* for all ten bands, which is a plausible-looking number describing nothing.

### Photos: threshold against the sweep, and SWEEP THE THRESHOLD.

A white product on a white background is the trap the whole section exists for.

- **A cutoff tuned once on a photo where it worked will eat the object elsewhere.** A 93%
  white-threshold sits **above the white plate's own pixel value**, so the "mask" was a crescent of
  shaded right and bottom edges plus the dark bezel outline. It had been quietly under-measuring for
  ten rounds without ever producing an obviously silly result. **Caught by a PCA on the mask
  reporting +23.3° of in-plane roll on a dead-straight-on elevation photograph.** A number that
  absurd is a gift.
- Swept against an independent low-fuzz trim: 93% was off by 13-25 px on every photo, 97% within
  8 px on five of six, **99% within 4 px on all six, and 99.5% identical to 99% — a real plateau, not
  a lucky cutoff.**
- **At a naive fuzz value the trim eats the device's own body** and silently understates it by ~40%.
  **Four versions were built to that phantom.**

🔴 **On a fuzz sweep, take the LOW-fuzz plateau, not the longest run.** The obvious idea is wrong: the
longest flat run is where the trim has *already* eaten the flanks and settled into a stable lie. Walk
fuzz upward from the conservative end and stop at the **first step that loses more than ~3% of width
or height in one increment** — that step is the trim biting into the subject. Take the median of the
window before it.

🔴 **No plateau means the measurement is not measuring the object.** Report the plateau flag beside
every number so a suspect reading announces itself.

### 🔴 No plateau means no silhouette. Measure INTERNAL features instead.

The sweep above is not just a way to choose a threshold — **it is a go/no-go test on whether the
photograph can support silhouette work at all.** A plateau means there is a real boundary. A smooth
monotonic climb means the threshold is slicing a continuous tonal gradient and **there is no
silhouette to recover**, at any threshold.

Verified on a white crib against a white wall, 2026-08-18. Sampled tones: wall `210,209,205` · back
rail `195,195,185` · slats `179,175,166`. **The object is DARKER than its background and separated by
~15 levels**, the same shape of trap as the white-device-on-white-sweep failure that cost six rounds.
The sweep confirmed it in about two minutes:

```
thresh   60%    64%    68%    72%    76%    80%    84%
fg %    33.7   41.8   48.4   56.6   66.6   82.5   97.7      <- no plateau anywhere
```

⭐ **The pivot, and it rescues the project rather than ending it: the outer boundary is unavailable
but INTERNAL features usually are not.** On the same photograph, a scanline across the slats showed a
local contrast range of **83-115 levels** — five to seven times the object-vs-background separation —
because each slat is bounded by a shadowed gap. Slat pitch, rail heights, post widths and panel
divisions are all recoverable to a few pixels.

⭐ **REFINEMENT, 2026-08-18: run the sweep REGIONALLY, not just globally.** A whole-image sweep
answers "can I segment the object," which on this photograph was no. But a sweep over the *foot
region alone* — where the crib meets CARPET rather than wall — produced a textbook plateau:
foreground moved only 40.0% -> 34.9% across t=110-150, then fell off a cliff to 1.9% by t=165, with
a genuinely bimodal histogram either side (carpet mode 80-89, object mode 150-159, a 40:1 trough
between). **So parts of an unusable photograph can still be measurable.** Test each region against
its own background before writing the whole image off; the answer is usually "the half sitting on the
floor is fine, the half against the wall is not."

**So when the sweep shows no plateau, change instrument rather than pushing harder:**

- ❌ Do NOT build a silhouette IoU loop. It will return confident, meaningless numbers, and every
  guard rail in this file exists to catch exactly that.
- ✅ Measure **feature-to-feature pixel distances** at high-contrast interior edges and drive the
  model from RATIOS (slat pitch ÷ panel width, rail height ÷ total height).
- ✅ Judge form with a **fresh visual critic** comparing render and photo at a matched viewpoint —
  see the critic rules below.
- ✅ Say plainly, in the deliverable, that the model is proportioned rather than measured. **Never
  state a real-world dimension the photographs cannot support.**

### Write the mask out as an image and LOOK at it.

The first bezel measurement returned 314×456 — nearly the size of the whole device, and entirely
plausible. The mask had also caught a **pinhole near the top**, stretching the bounding box
vertically. Re-measured on a crop excluding it: **314×313, square, as expected.**

⚠️ **A photo mask can come back HOLLOW**, because thresholding a white object on a white sweep
catches only its shaded edges and the interior reads as background. An IoU against a hollow outline
is meaningless — it scores a wireframe as a perfect match for a solid. Two fixes, and they are not
alternatives: **raise the threshold until the mask is solid** (this is what the live harness does,
and solidity — filled area ÷ bbox area — is the number that tells you, jumping 0.536 → 0.940 across
the correct cutoff), and if it still leaks, **flood the background in from the border and treat
whatever the flood cannot reach as interior.**

### A single bounding box collapses a wedge and a slab to the same number.

Two views once disagreed by 1.5× on depth and both readings were correct — because the body is not a
uniform slab. **Measure band by band down the height** and the contradiction dissolves into a
profile: thin at the top, deep where the module protrudes, tapering again at the bottom. A third view
that "disagreed with both" turned out to be seeing a blend of the two.

**Report every comparison band by band from then on.** A single ratio is one scalar summarising an
entire outline, so a model can move closer to the photograph *everywhere* and still score worse.

### Extract the real section. Do not describe it.

Threshold the profile photograph and record the **leftmost and rightmost object pixels per row**.
That is the actual outline as a curve, in units of the object's own height, and it beats any prose
description of a section. It is also what makes the strongest construction available:

> **Build the body as the INTERSECTION of two measured extrusions** — the front outline extruded
> along depth, intersected with the side section extruded along width. The front silhouette is then
> exactly the photographed outline and the profile exactly the photographed section, **by
> construction rather than by tuning**, and the corner radii, steps and sweeps all arrive for free.
> Every version before that stacked primitives and tuned parameters, which produced a front outline
> that was the *union* of two boxes with different widths and different corner radii — visible
> "wings" standing proud at the top corners, broken in four of six columns.
>
> ⚠️ **And read rule 10 before you ship it.** This construction's one blind spot is that it makes
> half-width independent of depth, so every flank is exactly flat and no silhouette can see it.

### To isolate a long thin feature, scan the axis it RUNS ALONG and take the MEDIAN down the band.

Two separate sessions failed to measure a set of slot apertures using horizontal scanlines through
the centre — that line reads plate / frame / cube / lens / cube / frame / plate and **never crosses a
flank slot at all**, and the frame, the slot interiors and the lens all sit in the same dark value
band, so luminance alone cannot separate them.

Scanning **along** the slot and taking the median across the band turns a noisy line into a **step
function**: a smooth frame ramp, then a dead-flat plateau (the opening), then a lit inner wall. Two
sharp steps bounding a flat plateau is a distinct surface, not a shading gradient. Third attempt,
first success, and it agreed with an unrelated method to within 8%.

### Calibrate a solver on a KNOWN quantity before trusting it on an unknown one.

One corner radius produced three answers from three methods: **0.033** (dropped an r² term — bad
algebra), **0.185** (a least-squares circle fit whose window held 136 boundary points for a ~25 px
arc, so it was mostly fitting the two *straight* edges — given straight lines a circle fit returns a
large radius and no error), and **0.109**.

⭐ **When instruments disagree, do not arbitrate between them — run all of them against a quantity
whose answer is already known and keep the one that reproduces it.** Run on a radius already settled
at 0.305 by three methods, the corrected solver returned **0.301**. Calibrated to 1.3%, and only then
pointed at the unknown. This was the **third** time on the project that the broken thing turned out
to be the verifier.

### Build a control INTO the measurement.

The scan that moved a keyhole by 0.19 H also crossed **three screws whose positions were already
known to 1.3%**. Same scan, same coordinate frame, same procedure — so the frame is right and the
procedure reproduces known-good features. **Without that control it would have been one more
unverified critic number and would not have been built.**

Two other measurement routes were **thrown away on their own controls**, which is the only reason the
third could be trusted: a centroid-offset method returned 0.221 on a dead-on view where the answer
*must* be zero, and an ellipse-eccentricity fit returned a silhouette **more compressed than a flat
disc**, which is geometrically impossible.

### 🔴 An instrument that works on the PHOTO does not automatically work on the RENDER.

A flank's planarity was verified photometrically on the photographs — a dead-flat luminance run over
tens of pixels can only be a plane — with the saturation objection checked against a surface known to
be planar in the same image. **The identical scan on the render ramps monotonically across a region
the mesh proves is exactly flat.**

The cause is the studio: three area lamps within about one object-radius put a strong gradient across
every flat surface, where the photographs' softbox is large and far. **The rig is a measurement
hazard, not just an aesthetic one.**

⭐ **Verify model-side claims against the MESH, never against a render of it.**

### To find a small protrusion: look for a local bulge in the PROFILE silhouette.

At the feature's own height, on a profile view. **No unknowns, no azimuth to solve.** A 3 px bulge is
0.004 H; a claimed 0.047 H would have been a 34 px bulge and there was not one. That is what refuted
the number by an order of magnitude.

### Never state a real-world dimension the photographs cannot support.

If nothing in the set carries a scale reference, the model is built to **proportion, and proportion
only**. A millimetre figure in a deliverable has to come from whoever owns the hardware, not from here.
