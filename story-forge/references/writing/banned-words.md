---
title: AI-tell candidates (word and phrase families)
type: reference
tags: [writing, ai-writing, vocabulary, anti-slop]
created: 2026-12-24
updated: 2026-12-24
last_mined: 2026-07
source: written for this repository from its own corpus counts and the public research cited below; see NOTICES.md
status: living
---

# AI-tell candidates

The file is still called `banned-words.md` because several skills load it by that path. **Nothing in it is
banned.** Each entry is a place to look. Judge every hit in context and keep it when it is literal, part of the
author's voice, or in a character's mouth. Never run a find-and-replace from this file.

It is short on purpose. A list long enough to catch ordinary words flags every author who ever lived.

**For fiction.** Event, product and business copy uses many of these words literally. Do not run it there.

## Where the numbers come from

- **Our corpus count.** 570 short stories drafted by a mix of 2026 models (about 1.46 million words), against 4.25
  million words of public-domain fiction published before 1930. "In 118 stories, 0 in the older fiction" means 118 of
  the 570. The comparison is old, so a modern object (a phone, a parking lot) scores high for no useful reason;
  those were left out.
- **Published research**, cited at the family it supports.
- **Reader reports.** Three independent cold reads of one full-length draft. Useful, not measured. These are in the
  `de-sloppifier` skill, in `references/fiction-tells.md`.

Tells change with every model generation. Re-count before trusting a number older than about a year.

## How to use it

1. **Count first.** Mark the hits without judging them.
2. **Judge by density.** One hit means nothing. The same family several times in a chapter is worth an edit.
3. **Check the protect list** (`de-sloppifier`): the author's own lines, refrains, jokes, deliberate withholding.
4. **Prefer a cut to a swap.** A synonym from the same family is the same tell.

**When drafting:** treat the families as defaults to avoid unless the word is literal, the voice spec uses it, or a
character would say it.

## Families

### 1. Report vocabulary
`delve` · `underscore` (the verb) · `showcase` · `intricate` · `tapestry` · `palpable` · `camaraderie` · `pivotal` ·
`crucial` · `realm` · `amidst` · `meticulously`

- **Why:** measured by several groups. GPT-4o used *camaraderie*, *tapestry*, *palpable* and *intricate* at over 100
  times the human rate, and *amidst* turned up in 27% of its texts
  ([Reinhart et al., *PNAS* 2025](https://arxiv.org/abs/2410.16107)). *Delves* ran 28 times, *underscores* 14 times and
  *showcasing* 11 times above expectation in 2024 biomedical abstracts
  ([Kobak et al.](https://arxiv.org/abs/2406.07016), which also cites earlier work on *pivotal*, *realm*, *intricate*
  and *meticulously*).
- **False positives:** low in modern narration, higher in period, academic or formal voices, and in dialogue by
  someone who talks that way. A tapestry on a wall is a tapestry.
- **Age:** the oldest family here. Newer models use these less, so a clean result proves little.

### 2. The confiding narrator
"the way you'd" · "which is to say" · "this is the part" · "here is what" · "here is the thing" · "the thing about" ·
"I want to be clear" · "I want to be honest"

- **Why:** the narrator leans in to frame a line instead of saying it. In our count "the way you'd" was in 205
  stories, "here is what" in 147, "which is to say" in 118 and "this is the part" in 91, with none in the older fiction.
- **False positives:** high in first person, direct address and oral storytelling, where it can be the whole design.
  Look for clusters and for a line that works just as well with the frame cut.

### 3. The unearned absolute
"has never once" · "its own kind of" · "in the specific way" · "every single time" · "that is the whole" ·
"the truest thing"

- **Why:** claims weight without evidence. "Never once" was in about 80 stories, "its own kind of" in 82, "in the
  specific" in 65, none in the older fiction.
- **False positives:** medium. A character who exaggerates may own these. Cut the ones that grade the sentence they
  are in.

### 4. Oddly exact numbers
"thirty-one years" · "nineteen years" · "eleven days" · "four seconds" · "for exactly" · "a Tuesday in"

- **Why:** a precise figure passed off as a lived detail. "Thirty-one years" was in 127 of 570 stories, "nineteen
  years" in 120. Feelings and silences timed in seconds belong here too.
- **False positives:** medium. Keep numbers the plot uses, numbers that are correct for the story's own dates, and
  characters who count. Never change a number to dodge the list: ask the author.

### 5. The body doing all the feeling
`flinched` · `exhaled` · `chest` · `stomach` · `knuckles` · `spine` · `jaw` · "held breath" · "let out a breath"

- **Why:** measured against the older fiction: *flinched* 5.0 times as often, *exhaled* 3.5, *chest* 3.3, *stomach*
  3.0, *knuckles* 2.6, *spine* 2.4, *jaw* 2.2. "Held breath" was in 68 stories. A study of 61,608 stories found emotion
  carried by the body in 81% of AI stories and 38% of human ones, and named outright in 8% against 29%
  ([StoryScope](https://arxiv.org/abs/2604.03136)).
- **False positives:** high for any single hit. People have chests. The tell is a chapter where no feeling is ever
  named and every one arrives in the torso. The fix is a plain word, an action, or a cut, not another body part.

### 6. Feeling as an object that sits
A feeling, or the word "it", that *sits*, *settles* or *lodges* in a body part; `cold` used for a mood ("cold
certainty", "went cold").

- **Why:** an author's hand edit removed these repeatedly, and they pair with family 5.
- **False positives:** low for the pattern. Physical cold and physical sitting are not hits.

### 7. Bookkeeping as wisdom
`ledger` · "the arithmetic of" · "the math of" · "the architecture of" · telling it "in order"

- **Why:** the telling is described as an account being kept. *Ledger* was in 120 stories, about 113 times the older
  rate; "the arithmetic" in 111, none in the older fiction.
- **False positives:** low as a metaphor, none for a real ledger, a real sum, or a character whose trade is counting.

### 8. Mood words doing a scene's job
`unhurried` · `wrongness` · "a held" (silence, breath, note) · "the color of a" · "something in" (him, her, the room)

- **Why:** they name an atmosphere the scene has not made. *Unhurried* was in 78 stories at about 280 times the older
  rate; *wrongness* in 36, none in the older fiction.
- **False positives:** medium. Horror and lyrical voices use them on purpose. One is a choice.

### 9. Stock names for new characters
Voss · Marisol · Okafor · Priya · Kessler · Ostrander · Pruitt · Reyes · Marguerite · Halloran · Delacroix

- **Why:** the model reached for each one independently in 20 to 71 of 570 unrelated stories. *Voss* led with 71.
- **False positives:** total, if the name was chosen. These are real people's names. Applies only when a model has just
  named a **new** character. A name the author picked, or one already in the story, is exempt.
- **Fix:** offer three alternatives that fit the character's place, age and family, and let the author pick.

## What this list cannot do

- It does not show who wrote a page. Good human writing has all of these.
- It does not reach grammar, which is the steadier signal: see the participle check in `de-sloppifier`, Pass 1.
- It does not reach story shape. In StoryScope, removing surface habits moved detection by only 1.6 points.

## Adding to it

Add a family, not a word. Each needs a reason with a source (your own count, published research, or named reader
reports) and its false-positive risk. Leave out any word a careful writer would use in ordinary prose. Do not paste in
somebody else's list.

Related: `${CLAUDE_PLUGIN_ROOT}/references/writing/anti-slop.md` ·
`${CLAUDE_PLUGIN_ROOT}/references/writing/humanizing-ai-prose.md`
