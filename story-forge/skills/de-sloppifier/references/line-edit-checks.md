# Line-edit checks: the detail behind Passes 1 and 2

Everything here finds candidates. The protect list and the voice spec come first.

## Pacing evidence, and its limits

- **Participial clauses.** Four instruction-tuned models used present participial clauses at two to five times the human
  rate, GPT-4o at 5.3 times, and nominalizations at about 1.5 to 2 times
  ([Reinhart et al., *PNAS* 2025](https://arxiv.org/abs/2410.16107)). Grammar is a steadier signal than vocabulary: word
  habits change with each model and are easy to edit out.
- **Sentence-length spread.** A comparison of French presidential speeches with ChatGPT versions found similar average
  lengths but much less variation in the machine text: a coefficient of variation of about 50% against 78%
  ([arXiv 2411.18382](https://arxiv.org/abs/2411.18382)). Those are speeches. Nobody has shown the numbers carry over to
  fiction, so **do not edit toward a percentage.** Use the spread to find flat passages, then use your ear.
- **"Burstiness"** is not used in this plugin. It has several meanings, and a study of detection methods found burstiness
  and perplexity scores unreliable (Chakraborty et al., 2023). Say "sentence-length variety".

### Telling a useful participle from an empty one

| Keep | Flag |
|---|---|
| A second action at the same time: "She backed out, dragging the chair." | A comment on the first action: "She backed out, revealing how afraid she was." |
| A cause the reader needs | A summary of what the scene means |

Flag clusters too. Three good ones in a paragraph still make one rhythm.

## Adverbs

Ask what the sentence loses without it.

- **Nothing:** cut it. The verb already says it, or the dialogue does.
- **Strength:** look for a better verb, and only take one the author would use.
- **Meaning:** keep it. *Almost* fell and fell are different events. So are *still* waiting and waiting, *only* she knew
  and she knew. This group is protected.
- **Voice:** keep it. Some narrators talk in *really* and *kind of*.

Intensifiers (*very*, *extremely*, *utterly*) are the likeliest cuts. Outside dialogue and strong voices, most can go.

## Dialogue tags and beats

- An action beat names the speaker by what they do. It should be something the person would do then, not a filler nod.
- Do not turn every tag into a beat. A page of small gestures is its own tell.
- Cut a sensory rider on a tag ("his voice thin over the line") unless the sound matters to the scene.
- Two speakers in a clear rhythm need few tags. Three speakers need more.

## Passive, filter and hedge

| Pattern | Usually fix | Keep |
|---|---|---|
| Passive with a known actor | name the actor | the actor is unknown, or the point is what was done to someone |
| "She saw / heard / felt that..." | cut the filter | when noticing is the event, or perception is in doubt |
| "Began to", "started to" | the plain verb | the action is interrupted |
| "Tried to" | show what happened | the attempt matters more than the result |
| "Seemed", "appeared" | commit | real uncertainty, or an unreliable narrator |
| "There was / it was" | bring the subject forward | rhythm, emphasis, or a plain opening |

"She felt afraid" is a named feeling, not a filter problem. See Pass 3, item 6.

## Stock phrases

A phrase is stock when the reader finishes it before the sentence does. Look hardest at body reactions, weather that
matches a mood, silence with an adjective, and lines that announce that everything has changed. The usual fix is a cut:
the scene normally has the information already.

## Repetition

- **Accidental echo:** the same distinctive word twice in a few lines with no purpose. Fix one.
- **Structure:** three sentences in a row with one skeleton. Break one.
- **Reaction words** (nod, shrug, glance, sigh) several times in a scene. Cut most.
- **Name or object repeated:** leave it, or use a clear pronoun. Calling a dog "the dog", "the animal" and "the
  creature" in one paragraph is worse than saying "the dog" three times.
- **Refrain:** protected. If you cannot tell whether a repeat is a refrain, query.

## Paragraphs and connectives

- Look for paragraphs that end by explaining themselves. The last sentence is the first candidate to cut.
- Remove an announcing connective and read the two sentences together. If they connect, leave it out. If they do not,
  the connective was hiding a gap: that is a note for the author, not a new connective.
- In essays and arguments, connectives do real work. Go lighter there.
