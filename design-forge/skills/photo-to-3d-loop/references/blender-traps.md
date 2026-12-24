# Blender, bridge and environment traps

Part of `photo-to-3d-loop`. Read this before writing the first model script, and when a render or a mesh query returns something plausible but odd.

## Blender 5.x and MCP-bridge traps

Every one of these produced a plausible result while being wrong.

**Bridge and scene**

- 🔴 `read_factory_settings()` through the bridge **kills the bridge.** Delete datablocks instead.
- 🔴 **A reset must delete CAMERA and LIGHT datablocks, not just objects, meshes and materials.**
  Left behind, the next `bpy.data.cameras.new("cam")` becomes `cam.001` while `bpy.data.cameras["cam"]`
  still resolves to the stale original. **What that cost:** a focal sweep wrote 450 mm into the stale
  datablock, the framing code computed its distance from 450 mm while the render used the live 160 mm
  camera, and every mask came out at 160/450 = **0.356× scale**. Silhouettes normalise, so the IoU
  scores looked entirely reasonable — they were quietly measured on 138×194 px renders instead of
  390×543 px ones. Caught only by an impossible anomaly: a **rear-only** edit moved the **front**
  view's score.
- ⭐ **Treat "why did that change?" as a stop-and-investigate signal even when the change is in the
  direction you wanted.**
- `bpy.context.object` is always `None` in bridge context. Use `bpy.data.objects`, and set
  `bpy.context.view_layer.objects.active` before `modifier_apply`.
- Engine key is `BLENDER_EEVEE`, **not** `BLENDER_EEVEE_NEXT`.
- `Action.fcurves` no longer exists in 5.x (slotted Actions). Set default interpolation *before*
  inserting keyframes.
- Scene state persists between calls — that is the point, since each iteration edits what the last
  one left. It also means a failed iteration leaves junk behind, so **reset is not politeness, it is
  how iterations stay comparable.**

**Geometry and coordinates**

- 🔴 **Vertex coords in a model script are LOCAL**, and `matrix_world` is **stale** for objects
  created earlier in the same script until `bpy.context.view_layer.update()`. **What that cost:** an
  envelope assert reported the frontmost point as −0.068 H — which is nothing but a ring's own radius
  — against a true −0.112 H. **The safety check could not have failed on a real violation.**
- 🔴 **Sample where the geometry actually IS.** A rounded-rectangle helper emits **no intermediate
  vertices along the long straight flank run**, so a verification band near the centreline contains
  no flank geometry at all — only boolean debris. The check reported `max|x| = 0.016`, a number with
  nothing to do with the thing being verified. Sample at the flank's own vertices.
- **Boolean cutters must not self-intersect.** One merged cutter operand deleted the entire body and
  surfaced 200 lines later as a divide-by-zero on a bounding box. **One boolean per non-overlapping
  group**, asserting the body survived each.
- **Assert that a boolean actually CUT something.** A pass that removes nothing returns the same face
  count and renders perfectly plausibly (162 faces in, 162 out — the cutters were sitting in open air
  behind a pocket floor an earlier pass had already carved).
- 🔴 **But a face-count assert is not sufficient in EITHER direction.** A later pass reported
  `3046 → 3046`, the exact signature of a no-op — and it had cut correctly, because extending a
  circular hole into a slot adds and removes faces in equal number. **Query the mesh**: the recessed
  vertices spanned 0.8918-0.9390 against a designed 0.892-0.939. False positives *and* false
  negatives.
- **Aim a cutter at the LOCAL surface, at the SHALLOWEST point of the feature's own span** — not at a
  flat nominal plane and not at the feature's centre. Where a body sweeps forward, a centre-aimed
  cutter starts *behind* the surface over the lower half of the feature and removes nothing there.
- **A loft that will be intersected must OVERSHOOT the cutting surface**, and the margin is not
  cosmetic. Where the section steps, a ring interpolates linearly across the step and can dip in
  *front* of the true surface, carving a notch out of a body that is correct. Put one ring well
  behind the deepest point.
- **Both end rings of a loft must be at constant depth** so the cap n-gons are planar. A non-planar
  n-gon is exactly the operand shape that makes the EXACT solver return nothing.
- 🔴 **A bevel parameter is not what reaches the outline.** A 0.25 W corner radius rendered as
  0.13 W, because a second bevel pass shaves every remaining edge and takes the delivered radius with
  it. **Build, then re-measure the DELIVERED value off the mesh, and print it every run.**
- 🔴 **Address the object you are USING, never a name that might resolve to something else.** **Five
  separate failures on the project were one identifier pointing at the wrong thing** — a mislabelled
  reference, a mirrored view, a local-vs-world assert, the stale camera datablock, and the flank
  sampling band. Every one produced numbers that were plausible at every step.

**Studio**

- Keep the studio **identical across every iteration.** If the lighting moves, a render that merely
  looks different reads as a model that changed, and the critic chases ghosts.
- **Set exposure and lamp energies low enough that nothing clips.** A first pass at key = 220 W on a
  white subject blew every view to a flat silhouette. Verify numerically, not by eye: per-view mean
  luminance 49-58% at 19-26% standard deviation, where clipped white reads ~100% mean and ~0
  deviation.
- `view_transform = 'Standard'`. **AgX desaturates white plastic to grey.**
- **Derive the framing half-FOV from the real lens and sensor.** A hardcoded 14° against an 85 mm
  lens's true **11.96°** pushed the subject past the frame edges at every angle.
- **Product shots are long-lens.** An unchecked 85 mm inflated every depth:height reading by 1.7-3.8%
  on a subject with heavily rounded top and bottom corners: in profile the vertical extremes sit near
  the centre line and are materially farther from the camera than the flanks, so perspective shortens
  the apparent height. Sweeping 40-450 mm against IoU with the mesh frozen put the plateau at
  160-220 mm. **The proof that this removes a distortion rather than adding one:** at 85 mm the mesh
  rendered 3.2% above its own design value; at 160 mm it renders its true value to within 0.1%.

---

### 🔴 Frame the SUBJECT, not the set

Earned 2026-08-18, and the visible symptom was the least of it.

An auto-framing camera that bounds *every mesh in the scene* breaks the moment the scene gains
anything that is not the subject. Adding an 8×8 floor plane made the camera frame a 16-unit box and
the model rendered **about 30 px wide** — a speck on a grey plane. The same happens with scene
dressing, a backdrop, a light gizmo with geometry, or a measurement proxy left in the file.

⭐ **The ugly picture is the cheap failure. The expensive one is silent:** if framing depends on scene
CONTENT, then two rounds' renders are **not comparable**, because the camera moved for a reason that
has nothing to do with the model. Every before/after judgement the loop runs on is quietly corrupted,
and nothing crashes. A round that "looks closer" may only be framed tighter.

**The rule: framing must be a function of the subject alone, never of the scene.** Tag subject
geometry at creation and frame only tagged objects:

```python
def box(...):
    ...
    ob["subject"] = 1          # every subject primitive is tagged where it is BUILT
    return ob

# in aim():
DRESSING = ("floor", "toy", "backdrop", "proxy")
pts = [ob.matrix_world @ Vector(c)
       for ob in scene.objects if ob.type == 'MESH'
       and ob.get("subject", 0) and not ob.name.lower().startswith(DRESSING)
       for c in ob.bound_box]
if not pts: raise RuntimeError("aim(): no SUBJECT geometry (is anything tagged?)")
```

Tag at construction rather than filtering by name at render time — a name list is a guess about the
future, a tag is a fact recorded by whoever built the object. Keep the name prefixes only as a
fallback for geometry that arrives through some other path. **And raise rather than silently framing
an empty set**: a camera that quietly frames nothing renders a blank image, which reads as a broken
model rather than a broken camera.

⚠️ **Give scene dressing an off switch** (`CRIB_NO_TOYS=1`-style env flag). The reference photographs
almost never contain your dressing, so every comparison render wants it gone while every beauty
render wants it there.

## Environment traps

- **ImageMagick `montage` exits 1 with no font config.** Build tiles with `-resize` / `-extent` /
  `+append` and pass `-font /System/Library/Fonts/Supplemental/Arial.ttf` explicitly.
- 🔴 **`magick ... -combine` consumes exactly THREE images**, one per channel. Feeding it two
  silently yields a greyscale composite that looks like a result and encodes nothing.
- **The shell is zsh:** there is no `timeout`, and `set -- $var` inside a `for` loop misbehaves (it
  bit twice, rounds apart). **Do multi-step measurement in Python**, not in shell.
- **Apple Silicon Cycles is METAL, not CUDA.** Every reference implementation hardcodes CUDA. Set
  `compute_device_type = 'METAL'`, call `get_devices()`, and fall back to CPU on exception rather than
  dying mid-sequence.
- The community Blender MCP bridge is on **127.0.0.1:9876**. Port 9877 is the *official* addon and
  has **no `execute_code`**.
- A "rendered" log line is a claim. **A file on disk above a minimum byte size is the evidence** —
  check it, because Blender will report success and write nothing.
