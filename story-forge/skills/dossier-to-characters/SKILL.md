---
name: dossier-to-characters
description: "Build the character bible from a story dossier, one character at a time. Extracts the roster, then runs generate, per-character logic check, and rewrite for each individual before moving to the next, then builds an ensemble relationship map across the finished cast. Use after braindump-to-dossier and before outlining. Triggers on character bible, character sheet, flesh out characters, build the cast."
allowed-tools: [Read, Write, Edit, Bash, Glob, Grep]
---

# Dossier to Characters

**Why this exists as its own skill.** The source automation loops **one character at a time** —
generate, check, rewrite, append, next. Doing the whole cast in a single pass is not a shortcut, it is
a different and worse operation: fifteen characters competing for attention inside one completion
cannot each carry ten fields, fifteen validated sliders and a five-part arc, and a per-character
checklist applied to a whole document degrades into a vibe check.

**Required input:** a story dossier (from `braindump-to-dossier`).
**Optional:** a character template, genre tropes, author notes.

---

## Step 0: Extract the roster

Read the dossier and produce a flat list of every character it names. **Account for all of them;
invent none.** Confirm the list before proceeding — this is the loop's control variable.

Mark each as **major** or **minor**. Minor characters get 2-3 sentences and stop.

---

## THE LOOP — run Steps 1-3 for EACH character, then append before starting the next

### Step 1: Expand one character

For a **major** character produce: name · role · physical description (precise and generatable, not
vague flattery) · background · personality profile · **heart's desire** (specific, not abstract —
"she wants the High Priestess to say her name with respect", not "she wants to belong") · quirk ·
dialogue samples in four registers (relaxed, stressed, thoughtful, excited) · **15 slider baselines**
scored against the anchored rubric in
`${CLAUDE_PLUGIN_ROOT}/references/writing/character-system.md` · a five-part character arc.

🔴 **If the book will be ILLUSTRATED, the physical description carries a hard extra rule: every
garment gets an explicit colour and form, and so does every recurring object the character owns.**
"A sweater" drifts to a different colour in every generated image. "A rust-orange knit sweater" does
not. "A parked pickup truck" comes out malformed; "a 1980s American full-size pickup, faded
forest-green with a white roof, single cab, light dust on the lower panels" does not. **A character
sheet controls only what it enumerates — everything unstated is re-rolled on every image call.**
This was diagnosed on a real book where 0 of 11 spreads specified a garment colour and the mother's
entry gave her hair, skin and a smile but no clothing at all. Full method, including why the whole
cast must be generated in ONE image and why each costume state needs its own sheet:
`${CLAUDE_PLUGIN_ROOT}/references/art/character-anchors.md`.

Two standing constraints from the source, both load-bearing:

> **"Your job is not to produce a happily ever after for each character, it is to be a brutal
> storyteller."**
> **"Do not invent major story information that is not included in the dossier."**

### Step 2: Logic-check that one character

Load the slider rubric from `${CLAUDE_PLUGIN_ROOT}/references/writing/character-system.md` first: item 5 cannot be checked
without it. Then run this checklist against the single character just produced. **Item 5 is marked CRITICAL in the
source and is the one most often skipped** — the model emits fifteen numbers and nothing ever
validates them.

```
<character_template>
[supplied]
</character_template>

<slider_rubric>
[the full rubric from character-system.md]
</slider_rubric>

<dossier>
[supplied]
</dossier>

<author_notes>
[supplied]
</author_notes>

## GENERATED CHARACTER PROFILE TO CHECK:
[supplied]

## YOUR CHECKLIST - Flag ANY issues for major characters (minor characters do not need the same level of information):

1. **Dossier Consistency**: Does every element (description, role, motivation, background, quirk, dialogue) align with the character's role in the Dossier? No contradictions with plot position, relationships, or story events?

2. **Author Notes Alignment**: Does the profile honor specific instructions from Author Notes (if any)

3. **Character Template Fit**: Does the profile feel appropriate for the genre and fit the description of this character's role in the Character Template (if any)

4. **Personality Profiles Plausibility**:
   - Myers-Briggs, Enneagram, Clifton Strengths: Do they make sense together? (e.g., no INTJ Enneagram 7w8 unless justified)
   - Do they support the core motivation and role?

5. **Slider Levels VALIDATION** (CRITICAL):
   - **Range**: All sliders between -10 and 10, whole numbers only?
   - **Internal Consistency**: Do slider values align with each other and profile description? (e.g., Extroverted 9 shouldn't have "prefers solitude" quirk)
   - **Rubric Match**: Does the character's description/behavior match the rubric for those slider values? Quote rubric if mismatched.
   - **Dossier Fit**: Do baselines make sense for their story role? (e.g., protagonist unlikely to have baseline Submission 9)

6. **Background & Motivation Logic**:
   - Background explains current traits/motivation without plot holes.
   - Core motivation drives believable actions in the story context.
   - Quirk is genuinely unique/interesting, not generic or contradictory. But also isn't distracting and have the potential to take away from the plot.

7. **Dialogue Style**: Matches personality profiles, sliders, and role.

8. **Character Arc**: Make sure the character arc is logical and consistent, and serves the overall story (especially for the protagonist)

9. **Major vs Minor**: Correct format used based on Dossier prominence? Major characters should have more information, while minor characters should just have 2-3 sentences.

10. **Plausibility**: No logical impossibilities.

## OUTPUT FORMAT:

Output a list of anything you might flag and create an improvement plan on how to improve the character bio. Remember that only major characters should have a lot of info. Minor characters should still only have 2-3 sentences each.
You are performing a rigorous LOGIC CHECK on a generated character profile for either a major or minor character (the major characters will have more information). Your job is to ensure it is **100% consistent, plausible, and logical**, as well as consistent with the Story Dossier, Author Notes, Character Template, etc.
```

Output a change list only. Do not rewrite here.

### Step 3: Rewrite that one character

Implement **only** the flagged changes. Change nothing else. Append the finished character to the
bible, then return to Step 1 for the next one.

---

## Step 4: Relationship map — after the loop drains

Re-read the **assembled** bible and produce a typed relationship map across the whole cast. This step
structurally requires a complete roster, which is why it runs last and why it cannot exist in a
single-pass version of this skill.

```
<full_character_sheet>
[supplied]
</full_character_sheet>

<dossier>
[supplied]
</dossier>

<instructions>
Given the above list of characters, I want you to create a full relationship map for the whole cast.

Critical Rules:
- ONLY use info from the sheet + dossier + logical inferences (e.g., protagonist-antagonist tension from roles/motivations/sliders). Do NOT invent new plot details.
- Base on: explicit mentions (e.g., "rival to X"), roles (protagonist vs henchman), overlapping motivations/backgrounds, slider contrasts (high dominance vs submission implies tension), story roles.
- Cover ALL characters (majors + minors). Include self-relationships if relevant (e.g., internal conflict).
- Types: friendship, romance, rivalry, family, mentor-mentee, ally, enemy, neutral/colleague, betrayal potential. Use "complex" for mixed.
- Strength: strong (deep bond), moderate, weak/one-sided.
- Direction: bidirectional (mutual) or A→B (one-way, e.g., admiration).

OUTPUT a Markdown table, one row per relationship, and nothing else:

| Character A | Character B | Type | Strength | Direction | Evidence |
|---|---|---|---|---|---|
| Exact Name | Exact Name | rivalry | strong | mutual | 1-2 sentences from the sheet (cite sliders, roles or motivations) |
</instructions>
```

**Cover every character, majors and minors.** Infer from slider contrasts — high dominance against
high submission implies tension. **Use only what is in the sheet and dossier; do not invent new plot
details.**

---

## Output

`[project-name]-characters.md` in the project directory: the per-character profiles in roster order,
followed by a `## Relationship Map` section carrying the map.

## Related

`braindump-to-dossier` (produces the input) · `dossier-to-worldbuilding` (run after this, and give it
this bible as context) · `references/writing/character-system.md` (the anchored slider rubric) ·
`references/writing/character-motivation.md` (ghost, wound, lie: for the arc and the heart's desire)
