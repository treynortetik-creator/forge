---
name: photo-to-3d-loop
description: >
  Model a real object in Blender from reference photographs, by iteration: write a
  script, run it, render fixed views, measure the silhouettes against the photos,
  send a FRESH critic that never saw the build, revise. Carries the acceptance gate,
  the measurement recipes that work on white-on-white product shots, and about
  twenty traps that each cost an hour. Use for photo-to-3D, photogrammetry-by-hand,
  product reconstruction, turntable deliverables, or any build-render-critique loop
  judged against real images. Triggers: "model this from photos", "build this in
  Blender", "photo to 3D", "reconstruct this product", "turntable of this thing".
---

# Photo to 3D Loop

**The one-line case:** twenty rounds against seven photographs took a block-out to **91.9% mean
silhouette IoU**, 95.7% across the four views whose camera pose is actually knowable. Roughly half
of those rounds were spent not on the model but on **discovering that an instrument was lying**, and
every rule below is one of those discoveries with the receipt attached.

> **The division of labour that held for all twenty rounds:** critic for form, ruler for ratios, and
> your own eyes only for *"does this render look like that photograph."* A critic sees what a number
> cannot. A number settles what a critic will confidently get wrong.

This is the 3D sibling of `design-loop`. Same thesis — **judgment stays with the model, arithmetic
goes to a harness** — but the arithmetic here is silhouette geometry instead of CSS, and the
reference is a photograph instead of a bar.

---

## Provenance

Adapted from **VIGA** (arXiv 2601.11109; repo `Fugtemypt123/VIGA`). 🔴 **Attribution corrected 2026-08-19: it is NOT MIT.** VIGA is **UC Berkeley + CMU + Max Planck + Impossible Inc.** The "MIT" in this line was wrong from the day it was written. Three of its ideas carry
their weight and are non-negotiable:

1. **Pin the reference images OUTSIDE the sliding memory window.** They are the ground truth; they
   must never be the thing that ages out of context.
2. **Always regenerate the COMPLETE script, and make the model state its edit in a diff field that
   is never parsed.** The code *is* the memory. A full regeneration is lossless truncation; the
   unparsed diff field buys minimal-edit discipline without letting a patch apply half-cleanly.
3. **On a crash, feed the FULL traceback back and skip the critic that round.** A traceback is worth
   more than any critique, and there is nothing to critique — the run produced no render.

⚠️ **One VIGA-adjacent idea was deliberately NOT adopted: generating 2-3 candidate meshes per round
and rendering all of them.** By the time the model was good, the silhouette metric was demonstrably
blind to the remaining class of edit, so parallel candidates would have been scored by an instrument
that could not tell them apart. The decisive comparison was visual and needed one render each, not
three. **Revisit this only if your metric can still see your edits.**

---

## The loop, one round

The harness ships with this skill, in `scripts/`. 🔴 **Run it from YOUR project root** — the
directory holding `refs/` and `renders/` — because that is what the scripts anchor their
paths to. `cd` there first, or set `P23D_ROOT`.

```bash
P23D=${CLAUDE_PLUGIN_ROOT}/skills/photo-to-3d-loop/scripts

cd /path/to/your/project                     # refs/ and renders/ live here
python3 $P23D/driver.py check                # bridge alive? which Blender? which project?
cp model_v20.py model_v21.py                 # ALWAYS fork; never edit a shipped version
#   ... ONE coherent set of changes to ONE named component ...
python3 $P23D/driver.py iterate v21 model_v21.py   # reset, run, render all views, sheet, snapshot
python3 $P23D/driver.py masks v21            # alpha-matte pass — what gets scored
python3 $P23D/loop.py score v21              # per-view IoU + W:H error
python3 $P23D/loop.py judge v21 v20          # ACCEPT or REJECT, with reasons
python3 $P23D/overlay.py v21                 # red/blue silhouette difference map
python3 $P23D/loop.py trend                  # per-view history + oscillation flags
```

Then **dispatch a fresh critic sub-agent**, read its report, verify every number in it, and write the
next version from what survived. Append one entry to the build log every round.

**Log rule:** say what changed, what the critic actually said, and what was rejected. *"Improved the
shape"* is a useless entry. *"Camera module was flush with the faceplate; photos show it standing
proud on a dark collar"* is a useful one. The log's whole job is that a fresh session can read it and
not re-derive anything.

### The harness, eight files

They ship with this skill in **`${CLAUDE_PLUGIN_ROOT}/skills/photo-to-3d-loop/scripts/`**, and
that folder's `README.md` carries the run order, the environment variables, and the full list
of what a new project has to change.

| file | what it does |
|---|---|
| `driver.py` | bridge, reset, studio, the fixed-view rig (az/el/**roll**/ref), render, alpha masks, contact sheet, snapshot |
| `measure.py` | silhouette W:H — alpha matte for renders, threshold + fuzz-sweep for photos, band profiles |
| `overlay.py` | red/blue silhouette difference map + IoU. **The most informative single artifact in the loop** |
| `loop.py` | scoring, verified acceptance (`judge`), deterministic oscillation monitor (`trend`) |
| `analyze_refs.py` | photogrammetry on the references: section extraction, in-plane roll, corner fits |
| `fit_camera.py` | freeze the mesh, move only the camera — the mesh-or-rig diagnostic |
| `turntable.py` | seamless orbit, EEVEE or Cycles, with a motion check |
| `joints.py` | assembled-model interface checks, run with `blender --background` |

⚠️ **`driver.py`'s `VIEWS` rig is a WORKED EXAMPLE, not a template** — seven views fitted to
one specific device. Keep it as the reference for what a fitted rig looks like, replace the
tuples for your object, and note the mapping is declared in **three** places (`driver.VIEWS`,
`measure.VIEWS`, `overlay.PAIRS`) with nothing keeping them in sync. A mapping that disagrees
between files judges a render against the wrong photograph and the numbers stay plausible.

**Prerequisites, both hard:** Blender running with the **community** MCP bridge on
`127.0.0.1:9876` (port 9877 is the official addon and has no `execute_code`), and `magick` +
`ffmpeg` on PATH. Host side is pure Python stdlib. `python3 $P23D/driver.py check` tests all
of it in one call.

**Smoke-test the whole path on a plain box before modelling anything.** Doing that found two real
harness defects on day one — every view clipping to featureless white, and the object overflowing the
frame at every angle — either of which would have burned critic rounds on lighting notes instead of
geometry. **After the smoke test, a bad render can only be the model's fault.**
### 🔴 More than one worker

**One bridge means one mutable scene, so two workers on it corrupt each other silently**, with plausible wrong numbers. Before running two Blender jobs at once or splitting the object across agents, read `references/parallel-workers.md`: headless mode, the decomposition modes, the changed acceptance gate, shared-edge contracts and the RAM cap.

### The contact sheet is the feedback signal

Each render sits **directly above the photograph taken from the same angle**. That column alignment
is the entire signal. Misalign it and every note the critic writes is judged against the wrong
picture — and it will not look like an error, because the critic is correctly reporting that the
render does not match the photo beneath it.

🔴 **This cost four rounds.** One reference was mapped to a top-down render. It was not a top view;
it was the device **lying on its side**, i.e. a second profile. The column produced a **phantom −56%
error every single round**, an elevation sweep from 25° to 85° was burned looking for a camera angle
that could match it (none can — no elevation of a top-down camera reproduces a profile), and a
"depth conflict" was logged that never existed. With the image stood upright the two profiles agreed
to 2.6%.

**Before round one:** md5 the reference set (two of seven photos arrived byte-identical), and confirm
each image is the view you think it is by looking at it, not by its filename. **Do not invent a
column for a view you have no photograph of** — that is judging a render against nothing.

---
## 🔴 The rules, all earned

One line each. The full rule, with the run that earned it, is in `references/rules.md`; read the matching one before you write a critic prompt, build a critic's number, move a camera, or accept, reject or override a round.

1. A fresh critic sub-agent every round, never self-judgement; no next version until it reports.
2. Launch the critic with no Edit, Write or Bash tool (`Explore` still has Bash), and audit the working tree after.
3. Critic for form, ruler for ratios, with per-part dimension checks and not only one silhouette score.
4. Make the critic state its method, and cap its findings.
5. A critic's number for the model comes off a render; check it against the mesh.
6. Never build an unverified critic number.
7. A ratio is only as good as the two things it divides: which feature, and where on it.
8. Never fit camera azimuth or elevation to a score; roll is allowed.
9. **The gate:** commit only if the global score improves and no solved view degrades past tolerance; trace every rejection to a cause, test any override, and tag the best version.
10. A person who has handled the object outranks every critic and metric.
11. Know what your metric cannot see: interior edits do not move a silhouette.
12. Disqualify an instrument that breaks physical sense before reading its output as data.
13. Assert the structure mechanically; a render cannot show a part hidden inside another.

## Read before these steps

| Before you... | Read |
|---|---|
| measure anything off a photograph or render, or set up thresholds | `references/measurement.md` |
| write a model script, set up the studio or framing, or debug an odd render | `references/blender-traps.md` |
| lift a texture from a photo, or render a turntable | `references/texture-and-turntable.md` |

---

## Phasing: geometry first, materials second

**Forbid all tonal commentary in the geometry critic's rubric, on purpose.** Mixing the two means
lighting notes crowd out geometry notes in exactly the rounds where geometry is what is wrong. Write
a separate materials-and-lighting rubric when geometry closes, and do not blur them.

The corollary is that a clipping or material problem found during phase 1 gets **logged, quantified
and deferred**, not fixed. Measure it so the number is on the record (percentage of pixels at pure
white, per azimuth) and prove it is the material rather than the exposure setting before handing it
over — dropping exposure 1.3 stops moved the worst frame from 16.3% to 6.8%, which is what
established that it is the white material and the light energies.

---

## Ask for the photographs you are missing

At the end of twenty rounds, the largest remaining gaps were **not model defects** — they were views
nobody had:

- **No underside photograph.** Nothing was built there, and nothing should be. **It is unverifiable.**
- **No true top-down.**
- **No square-on rear.** The one rear photo is keystoned (you can see into an upward-facing port
  shelf, which a dead-on shot could not show), and that single fact left three separate questions
  permanently unresolvable.

**Say this out loud early.** Three more photographs would have been worth more than three more
rounds. And when two references genuinely disagree with each other — here, two profile shots
differing by 2.4% on depth — **a single geometry sitting between them is the best any model can do**,
and "fixing" it toward either one is a regression against the other.

---

## Related

- `design-loop` — the 2D sibling: builder plus fresh-context critics, binary verdicts, no scores
- `design-audit` — the same thesis on rendered pages: compute anything expressed as a number
- `art-department` — the visual-deliverable playbook, the Blender/ImageMagick/Inkscape toolchain, and
  the licence gate
