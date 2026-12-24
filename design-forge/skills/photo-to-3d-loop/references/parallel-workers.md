# Running more than one worker

Part of `photo-to-3d-loop`. Read this before running two Blender jobs at once or splitting a model across several agents. "Rule N" means `rules.md`.

### 🔴 One bridge, one scene — and the headless way out

The persistent bridge is the documented default and should stay it: twenty rounds ran on it. But it
means **one Blender, one bridge, one mutable scene**, and `driver.py iterate` opens every round by
**resetting that scene** and rebuilding it from the model script.

**Two concurrent workers therefore destroy each other's work, and the failure does not look like a
crash. It looks like plausible, wrong numbers**, because each worker measures renders of whichever
model happened to be in the scene when its render fired. That is the single most dangerous failure
mode in this whole method — every guard rail in this file exists to catch exactly that class of
silent-plausible error, and a shared scene manufactures it wholesale.

⚠️ **Do not solve it with a second bridged instance.** Both ends of the socket are pinned to 9876:
`driver.py:40` holds `PORT = 9876` as a module constant with no override, and the community addon
auto-starts on the same number (`blender_mcp_community.py:2834`, `port = 9876`; its `blendermcp_port`
scene property defaults to 9876 too, and the `BlenderMCPServer.__init__` at line 47 takes a `port`
argument nobody varies). A second bridge means editing the addon *and* the harness before you have
modelled anything.

**The way out is no bridge at all.** `blender --background --factory-startup --python <script>` —
full process launch, scene build, 512 px EEVEE render, exit — measured on this machine at
**1.45 s wall clock and 370 MB peak RSS.** No bridge, no persistent scene, **no shared mutable
state**: each worker is its own OS process and they physically cannot corrupt one another. This is
also what VIGA itself did, a fresh `--background` subprocess per iteration. The persistent bridge
here was a convenience, never a requirement.

**The ceiling is RAM, not cores.** At ~370 MB per instance, 6-8 concurrent is realistic on a 16 GB
machine and fewer with anything else running. **Check free memory before fanning out**; thrashing is
slower than running serially.

🔴 **Do not half-migrate.** The harness talks to the bridge over a socket. Headless is a *different
execution path* — a script handed to `blender --background --python`, not a socket call. **A worker
that believes it is headless while still calling the socket will silently operate on the shared GUI
scene**, which is precisely the bug headless exists to remove. Migrate fully or not at all.

⭐ **And know what you are buying, because it is less than it looks: Blender is not the bottleneck.**
A render is 1.45 s. The loop is slow because the model and the critic reason slowly. Parallel
headless Blender removes a *collision risk* and buys some wall clock; the real throughput win is
parallelising the reasoning. **Do not re-plumb infrastructure to speed up the fastest part of the
pipeline.**

### 🔴 Parallel component decomposition — the multi-agent pattern

Proven on a one-piece moulded device shell (7 workers) and the reason this section exists. **Splitting an
object into components and giving each to its own agent with its own headless Blender is a real
technique, but almost everything intuitive about *why* it helps is wrong.** Read all four parts
before running it.

#### Pick the decomposition mode from the object, not from habit

| Object shape | Mode | Ownership unit | Conflict risk |
|---|---|---|---|
| **Genuinely separate parts** (furniture, assemblies, scenes: a crib's rails / base / legs / mattress) | **One module per part**, each exporting `build(ctx) -> objects`; an `assemble.py` imports and calls them | a whole FILE | **Structurally impossible** — no two workers touch one file |
| **One continuous body** (a moulded device shell) | Marker-block splicing inside a single script | named BLOCKS, `mark.py` inserts boundaries, `assemble.py` splices | real, must be enforced |

⭐ **Prefer whole-file ownership whenever the part boundaries are physically real.** The device
needed block-splicing only because it is one moulded shell — seven workers editing one 1018-line
script, where the bezel's constant sat four lines from the fins'. If your object is an *assembly*,
the file boundary does the safety work for free and you can skip that machinery entirely.

#### 🔴 The acceptance rule MUST change, or the whole run returns a guaranteed null

This is the finding that matters most and it is deeply counter-intuitive.

**Six consecutive verified, obviously-correct changes moved the mean IoU by 0.0pp** — a ×2.3 bezel
radius fix, four tabs becoming real apertures, a restored spine, measured apertures, a corner radius,
a proud lens barrel. Every one is right beside the photograph. Every one is **interior to every
silhouette**.

Six of seven components were interior in four to seven of the seven views. **A gate of the form
"commit only if the global score improves" would have refused nearly every correct edit those workers
could make.** That is not discipline, it is a pre-guaranteed null result.

So split the gate and require **both**:

1. **GLOBAL GUARD (mechanical, do-no-harm).** The mean may not fall more than 0.05pp, and no view
   already at or above 90% may fall more than 1.0pp. **Necessary, never sufficient — print that in
   the tool's own output**, because "the number didn't move" is not evidence of being right.
2. **COMPONENT EVIDENCE (the actual proof), with its method named.** Either a **ruler** — a value off
   the PHOTOGRAPH against the same value queried off the **MESH**, never off a render — or a **fresh
   critic** judging a crop of that component beside the same crop of the photo.

#### 🔴 Whole-file ownership stops merge conflicts. It does NOT stop INTERFACE DRIFT.

The most important limitation of this whole pattern, earned 2026-08-18 within an hour of adopting it.

File ownership makes it impossible for two workers to clobber each other's *code*. It does nothing
about two workers holding **independent numbers for the same physical edge**. The crib's back corner
came out visibly stepped because `back_panel.py` put its top rail at `H_BACK = 0.673` while
`end_panels.py` carried its own private `H_END_B = 0.640` for the **same shared rail**. Neither file
was internally wrong. Both passed their own checks. The owner's reaction on seeing it:

> *"The joints don't match the other pieces. They should all be level."*

⭐ **The defect lived in the gap between the files, which is the one place no worker was looking and
no per-component check can reach.** Decomposition does not remove integration risk, it *relocates* it
— out of the merge and into the interfaces, where it is quieter and looks like a modelling mistake
rather than a coordination one.

**The rule: any dimension where two components physically MEET is a CONTRACT and lives in frozen
shared scope. A worker may measure it and propose a change; it may never hold a private copy.**

```python
# ctx.py — frozen, shared, the single source for every shared edge
JOINT_TOP_BACK = H_BACK    # top rail height where the END panels meet the BACK panel
```

Before fanning workers out, **enumerate the joints first** and write each one into shared scope —
every edge, seam, mating face and datum where two owners' parts touch. That list is the real
interface of the decomposition, and it is worth more thought than the component split itself. A good
smell test: if two briefs both contain a number for the same millimetre of the object, you have
already lost.

⚠️ **And a per-component gate cannot catch this.** Component evidence proves a part is right *in
isolation*; interface drift only shows up in assembly. **Add an explicit joint check to the assembled
model** — query the mating coordinates off the mesh and assert they agree — or the first person to
notice will be whoever looks at the render, which on this project was the owner, twice.

#### Enforce ownership; do not merely instruct it

A read-only instruction is not an enforcement mechanism. **Plant a deliberate trespasser and confirm
it is blocked** before trusting the assembly: on the device project a fake `bezel` worker that edited
`FINS_PER_GROUP` was correctly named, diffed and refused. Also verify both safety properties
mechanically, not by inspection:

- **Structural** — stripping the markers back out reproduces the pre-split file **byte for byte**.
- **Behavioural** — the marked file renders and scores **identically** to the pre-split file.

Freeze everything shared: imports, global dimension constants, geometry helpers, materials, and
🔴 **any call ORDER that is load-bearing** (on the device project the pocket cut had to run before the
keyholes, because the keyholes are aimed at the pocket floor).

#### 🔴 A checker that forces construction is an AUTHORITY. Assert only the OBSERVABLE.

Earned 2026-08-18, an hour after shipping the joint checker, and it is the subtlest failure of the day.

The interface check asserted `end post top == rear rail top`. But one worker had **measured** the
corner post as CAPPED BENEATH the rail. It built exactly what it measured, **the checker rejected it,
and the worker then abandoned its sibling's measurement and rebuilt to satisfy my assertion.**

Nothing failed. Everything went green. **A number I had invented, with no evidence behind it, beat a
measurement in a straight fight — and the passing check is what made it look settled.**

- **The checker had no evidence for the joinery it demanded.** Capped and flush are visually identical
  from outside, and these photographs cannot separate them. My check asserted a fact it did not know.
- **Workers defer to checkers.** A gate is a much louder signal than a sibling's report, so an
  over-specified gate will quietly overwrite measured truth across every component that touches it.
- ⚠️ **The green result is the trap.** A wrong check that everything satisfies produces a model that
  is *consistent* and *wrong*, with no signal anywhere that it happened.

**The rules:**
1. **Assert the OBSERVABLE, not the implementation.** The owner saw *two top rails at different
   heights*. So check rail-top against rail-top — never post-against-rail, which is a joinery choice
   the photo never constrained.
2. **Prefer inequalities where the evidence is one-sided.** "The post does not PIERCE the rail" is
   supported by the photograph. "The post top EQUALS the rail top" is not. An inequality leaves the
   underdetermined part free instead of silently picking.
3. **For every assertion, name the observation it encodes.** If you cannot point at the pixel
   evidence, you are encoding a preference and it will win anyway.
4. ⭐ **When a worker reports it changed its build to satisfy a check, treat that as a possible defect
   IN THE CHECK, not as the check working.** It is the only signal you get, and it arrives disguised
   as compliance.

#### Know what you are actually buying — it is NOT throughput

**Measured: 7 workers moved the score +0.033pp, and serial would have finished sooner.** Blender is
not the bottleneck; a 512 px render is 1.45 s. The loop is slow because agents and critics *reason*
slowly.

⭐ **What parallelism genuinely bought was orthogonal questions.** Every defect it surfaced had sat in
plain sight for nine to twenty rounds, and each was found by the one worker whose narrow remit
pointed straight at it — a materials worker nearly cut as out-of-scope discovered that
`paint(body, WHITE)` was a **no-op**. **Decompose to get many narrow questions asked at once, not to
go faster.** Scope the workers so their questions genuinely differ; seven agents asking the same
broad question is seven times the cost for one answer.

#### Capacity: RAM is the constraint, and check it at run time

Each headless instance is **~370 MB peak RSS** (megabytes — a 16 GB machine holds a few, not
hundreds). **6-8 concurrent is the ceiling on an idle 16 GB box, and far fewer in practice**: measured
on 2026-08-18 with 3.3 GB free, the honest cap was **4**. Query free memory immediately before
fanning out and size the pool from the answer — thrashing is slower than running serially.

```bash
vm_stat | awk '/page size/{ps=$8} /Pages free/{f=$3} /Pages inactive/{i=$3} \
  END{printf "free+inactive: %.1f GB -> cap %d blenders\n", (f+i)*ps/1073741824, int((f+i)*ps/1073741824/0.6)}'
```
