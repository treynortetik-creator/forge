---
title: Anti-Slop — Preventing and Removing AI Writing Patterns
type: concept
tags: [writing, ai-writing, editing, line-editing, desloppifier, quality]
created: 2026-06-27
updated: 2026-12-24
source: YouTube — https://www.youtube.com/watch?v=NWGUcKXopKo "Follow These 7 Rules to Stop AI from Writing Low-Quality Content" + https://www.youtube.com/watch?v=Bmvg5UAb9tc "This AI Tool Makes AI Writing Sound Human (Complete Workflow)" + https://youtu.be/MGJQnLcK-Ww "Fable 5 vs Sonnet 5 vs Mystery Model..." (Jason Hamilton / The Nerdy Novelist)
status: living
---

# Anti-Slop

Default AI output is "beige, polite, frictionless, and forgettable" — robotic transitions, over-explained emotions, cliche phrases, and a dead-flat sentence rhythm. Two approaches address this: a strategic framework for preventing slop during generation, and a mechanical line-editing automation for removing it afterward.

## The 7 Rules (Strategic Framework)

**Rule 1 — You do the thinking, AI does the labor.** The soul of the story is the author's job. AI decides nothing about what the piece is about, who the readers are, what promise is being made. Open AI tools only after those decisions are made. Using AI to do your thinking atrophies you as a storyteller.

**Rule 2 — AI plus a human will always beat AI alone.** A skilled human knows what to fix, how to prompt better, and what kind of book to write in the first place. An unskilled human doesn't know what they don't know — the AI will just amplify the gap.

**Rule 3 — AI for volume, human for judgment.** Instead of trying to write one perfect hook, generate 20 curiosity-driven hooks, 20 promise-driven hooks, 20 controversy-driven hooks. Instead of one blurb, generate 10 each with different angles (emotional, logical, humorous, dark). Then scroll and pick the 2–3 best. AI gives volume; the author decides what survives. Professionals in every creative field work this way: comedians write 100 jokes to keep 10.

**Rule 4 — Never use AI's default voice.** Three tactics:
1. Feed it your real writing samples. Have the model analyze your style and return bullet points — short punchy sentences, snarky tone, concrete examples, no big fancy words — then paste those bullet points into prompts as style instructions.
2. Teach it what slop looks like: Google "signs text was written by generic AI" and build a checklist. Ask the model to scan the draft and highlight sentences matching those patterns.
3. Edit the output yourself — AI can only get you so far.

**Rule 5 — Serving the reader is king.** Two tests:
- *The $10 test*: "If a stranger charged me $10 for this book, would I feel ripped off or grateful?" Readers pay with time, which is scarcer.
- *The review mirror*: "Felt generic," "Nothing new here," "Skimmed a lot" are not personal attacks — they are market data saying value-per-page is low. Use AI to summarize criticisms and generate five ways to increase depth, specificity, or emotion in specific chapters.

**Rule 6 — Trust but verify.** AI sounds certain; that does not mean it is right. Let AI propose, you verify. Statistics: look them up. If unverifiable, cut or rephrase as a loose observation. How-to steps: ask the model to list ways the steps could fail in the real world. Story logic: ask it to find plot holes and character inconsistencies. The mindset: AI is the bold brainstormer, you are the paranoid editor. Never let AI be both idea generator and fact-checker simultaneously.

**Rule 7 — AI is leverage, not a replacement for work.** A practical workflow that treats it as leverage:
- Phase 1 (20–30 min): Thinking. Decide what this scene is about. Jot key beats. Pull from your own life. This is where the art lives.
- Phase 2 (20–30 min): Generation. Turn those bullet points into 3 different outlines, or draft a scene with one lighter and one darker version.
- Phase 3 (30–40 min): Editing. Delete the 50% that feels wrong. Rewrite the 20–30% that's close but not quite. Keep the 10–20% that is surprisingly good. Run the slop-removal pass.

## The Desloppifier Automation (3-Pass Line Edit)

An n8n automation that processes a manuscript in 1,500-word chunks. Each chunk passes through three analysis-then-rewrite pairs. The "rewrite" instruction is always: *implement only the suggested changes and do not change anything else* — never "rewrite."

### Pass 1 — Sentence and Paragraph Pacing

Targets:
- Flat sentence length: every sentence running to about the same number of words
- Panic/shock/revelation moments need short, punchy sentences
- The rest of the narrative needs healthy variation (short/medium/long rising and falling with emotional trajectory)
- Formulaic paragraph architecture (every paragraph the same shape)
- Filler and transitional language: furthermore, consequently, therefore, needless to say, worth noting, and more
- AI-pattern phrases: *is a testament to, key pivotal moment, reflects the broader, setting the stage for, deeply rooted, delve, bolstered, boasts*
- Generic claims that could apply to hundreds of subjects without modification

### Pass 2 — Line Editing

> This plugin differs: the de-sloppifier keeps *just*, *still* and similar small words when they carry the voice. Treat the list below as places to look.

Targets:
- Adverbs: distinguish good ones from filler; cut filler
- Dialogue tags: 95% should be "said" or "asked" — unusual tags jolt readers because they are not what readers expect; whispered occasionally acceptable
- **Decorative tag filler**: a sensory qualifier tacked onto an otherwise plain tag that adds texture but no new information or subtext — *"the pilot called back, his voice thin over the cabin comm"* instead of just "the pilot called back." Cut the qualifier unless it's doing work the reader needs (a real acoustic obstruction that matters to the scene, not scenery).
- Action beats as an alternative to dialogue tags
- Under- or over-tagging dialogue
- Passive voice
- Cliches and stock emotional idioms: *heart pounded in her chest, couldn't believe his eyes, blood ran cold, stomach dropped, butterflies in her stomach, lump in her throat*
- **Sensory atmosphere clichés** (setting/mood, not emotion): AI's stock scene-establishing smell-and-texture kit for liminal, derelict, or tech-adjacent settings — *a metallic prickle/tang of ozone, a damp earthy scent [in a setting with no earth], the stale smell of recycled air.* Same mechanism as the emotional idioms above, aimed at atmosphere instead of feeling.
- **Modifier-stacked plain nouns**: compounding a mundane adjective into an invented-feeling qualifier instead of just using the plain word — *"budget gray laminate"* instead of "gray," *"regulation-issue canvas utility bag"* instead of "canvas bag." Padding a simple noun with a qualifier that adds no information reads as AI hedging toward specificity it hasn't earned.
- Redundancies: *added bonus, end result, close proximity, past history, basic fundamentals*
- Repetitions and filler words: *just, very, really, quite, still, so, suddenly, that* — and any words the author overuses

### Pass 3 — The Desloppifier

Run last so earlier passes do not reintroduce the patterns this pass removes.

- **Negative parallelisms**: "Not just X, but also Y" / "It is not just about X, it's Y" / "Not X, not Y, just Z" — one of the most common AI patterns
- **Rule of three abuse**: formulaic triads (adjective, adjective, and adjective; noun, noun, and noun) that feel like padding
- **Em dashes**: the original automation removes all of them. This plugin checks the density instead and follows the author's own rate; see `de-sloppifier`, Pass 3
- **Collaborative language**: "I would be happy to," "of course," assistant-speak that bleeds into narrative
- **Abstract language without concrete grounding**: flag vague atmosphere and significance. A plainly named feeling is allowed: the original automation swaps it for physical detail, and this plugin does not, because machine fiction already overuses body reactions
- **Safe flat transitions**: moreover, additionally, furthermore, in addition, as a result
- **Unearned personification and metaphor**: "the silence spoke," "a weight lifted," "the walls came down" — decorative anthropomorphizing that feels automatic rather than earned. A recurring sci-fi/technical sub-flavor: machinery or bureaucratic objects given human defiance or demeanor — *"the viewport refused to cooperate with the paperwork," "the airlock's green indicator glowing with placid innocence"* — the object isn't just described, it's given an attitude it hasn't earned. A companion default: a nervous character holding a mundane object "like a shield" or "like a breastplate" as a defensive-posture simile — fine once, a tell when it's the default first-page gesture

## Connection to the Pipeline

The `${CLAUDE_PLUGIN_ROOT}/references/writing/chapter-generation-pipeline.md`'s Style Check step (step 12) runs a simplified version of these passes. The full desloppifier automation is for post-draft cleanup after a chapter is already written.

`${CLAUDE_PLUGIN_ROOT}/references/writing/banned-words.md` is the companion list of candidate families. Pass it to the First Draft step (step 10) as defaults to avoid, not as a ban.

`${CLAUDE_PLUGIN_ROOT}/references/writing/voice-matching.md` addresses the upstream cause (AI defaulting to average prose); anti-slop addresses the downstream symptom (catching what slips through).

See `${CLAUDE_PLUGIN_ROOT}/references/writing/humanizing-ai-prose.md` for the full theory layer — why LLMs produce these patterns (predictable word choice, flat sentence length, RLHF essay shapes) and how voice injection + constraint prompting integrate with this desloppifier into a complete three-method approach.

## Related

- `${CLAUDE_PLUGIN_ROOT}/references/writing/humanizing-ai-prose.md` — the theory layer: why LLMs produce flat rhythm, negative parallelism, and RLHF essay shapes; this note is the mechanic, that note is the diagnosis
- `${CLAUDE_PLUGIN_ROOT}/references/writing/banned-words.md` — the candidate families, used as defaults when drafting and as places to look when editing
- `${CLAUDE_PLUGIN_ROOT}/references/writing/voice-matching.md` — the upstream fix: voice injection addresses root cause; anti-slop addresses the downstream symptom
- `${CLAUDE_PLUGIN_ROOT}/references/writing/chapter-generation-pipeline.md` — steps 12 (Style Check) and 13 (Rewrite) run this system on every chapter
- `${CLAUDE_PLUGIN_ROOT}/references/writing/self-editing.md` — Browne & King's RUE, passive voice, and dialogue mechanics; runs alongside the desloppifier as the human-judgment layer

## Lessons from one author's hand edit

These came from one author's edit of a few chapters. The reasons travel; the exact words are that book's. Use them as
examples of what to look for, and build a manuscript's own list from its author's pages.

- **Bookkeeping as wisdom.** The narrator promises to set events out in sequence, as if the sequence were the meaning.
  The telling is framed as ordered, kept or accounted for, and sounds profound without saying much. A character counting
  real objects is fine.
- **The vague "thing".** Name the noun when the page already gives it. Tag deliberate withholding first: a narrator who
  will not name something the story has not revealed is design, and a blind sweep breaks the reveal.
- **Feelings that sit in the body.** An emotion that sits, settles or goes cold somewhere in the torso, and the held
  breath as shorthand. Look at the pattern, not the single hit. Physical cold is not a hit.
- **The default noun.** Models reach for the same prop for every extra (the same garment, mug or car). Count it by
  chapter, then judge each one: name it, or cut it. Keep the ones doing plot or character work.
- **First beat.** When an image lands, stop. Cut the clauses that describe it again and the recap at the end of the
  paragraph. If the cut leaves a hole, use an image the story already owns.
- **Aphorisms.** One survives when it holds a concrete mechanism and the scene proves it. It never grades itself ("the
  truest thing"). One per scene. Keep the first reversal in a paragraph and question the third.
- **Borrowed idioms.** With several narrators, each owns some constructions. One that leaks into another's chapters is a
  fault even in a good sentence. Check both directions after any merge or multi-agent edit.
