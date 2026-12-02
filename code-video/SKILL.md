---
name: code-video
description: Turn any story or script into a paste-ready production prompt for a narrated, code-rendered Short (full 3D, 2D-in-3D or 8-bit) built with the Higgsfield Code Video Pipeline V2 skill.
---

# Code-Video prompt

This skill turns a story into one production prompt. The prompt is pasted into a code-capable session (such as Claude Code) that has Higgsfield connected and the Higgsfield Code Video Pipeline V2 skill attached. That pipeline makes a narrated film: one narrator's voice over animation built with code. Characters do not speak on screen, so there is no lip sync.

It works for any story: a comedy episode, a drama, a folk tale, a history or science explainer, a "what if". Nothing in it belongs to one series.

## Inputs

Take these from the request, an attached script, or the conversation. Only the story is required. For anything else that is missing, pick the default, say which defaults you used in one line, and carry on.

| Input | Default |
| --- | --- |
| Story or script (and which episode or part, if there are several) | Required. If there are several episodes and none is named, use the first |
| Style | Full 3D. Others: 2D characters in a 3D world, 8-bit |
| Length | About 70 seconds. A target, not a platform rule |
| Format | Vertical 1080 x 1920 |
| Narration language | The language of the script |
| Voice | A voice type that fits the tone, described in words. Use a named voice only if the user names one |
| Label shown at the start | One short line that tells a cold viewer what they are watching |

## What to do

1. **Read the story and pull out the facts of the film:** title (and series and episode number if any), a one-line description, the tone, the cast, the sets, the key props, anything that must never be shown, and whether it is fiction, fact, or a hypothetical.
2. **Lock the narration.** If the user gave narration, keep its wording. If the script is dialogue or an outline, write the narration by the rules below and show it.
3. **Fill the template.** Replace every bracketed slot using the slot guide. Leave no brackets behind.
4. **Output three things and nothing else:** one line naming the film, the style and the target length plus any defaults you chose; the narration; the finished prompt in one code block.
5. **Do not start generating video** unless the user asks for that and the pipeline skill and Higgsfield tools are present in the session. If they are missing, say what needs setting up.

## Narration rules

- About 2.3 words per second of target length: roughly 150 to 180 words for 70 seconds. The real length is whatever the recorded voice measures.
- Open inside the conflict or on the most striking concrete fact. No greeting, no introduction of who people are.
- One idea per sentence, mostly under 12 words. Plain everyday words. Fragments are fine.
- When working from a dialogue script, quote its lines word for word and keep their order. The narrator reads them; nobody acts them.
- A new turn or question about every 10 seconds.
- End on the story's last beat: a punchline, a reversal, an answer to the opening, or an open question that leads to the next episode.
- Never add plot, characters, facts, numbers or quotations that are not in the source.
- No call to action inside the narration.

## Prompt template

```
I'd like to make an original [STYLE] Short: [WHAT IT IS]. Use Higgsfield
Code Video Pipeline V2 Skill for the workflow.

Aim for about [LENGTH] seconds, vertical 1080 x 1920. [STYLE SENTENCE]
[FRAMING SENTENCE], with a small readable label at the start:
"[LABEL]".

[STORY PARAGRAPH]

[TONE RULES]

The narration below is approved. Keep its wording and its order. Any
lines in quotation marks are read by the narrator in the same voice,
not acted by the characters.

[NARRATION]

[TRUTH PARAGRAPH]

Generate the voice first through Higgsfield. [VOICE DIRECTION] If the
voice or engine is unavailable, show me an available alternative.
Measure the actual audio before locking the scene timing. If the take
runs long, tell me which words you would trim instead of speeding up
the voice.

[BUILD SENTENCE] [LOOK RULES]

Create these original characters and keep their appearance consistent.
Save the models and sets so later episodes can reuse them.

[CHARACTERS]

Sets: [SETS]. Use original, unbranded assets and no real person's
likeness. Let the camera deliver the key moment: [CAMERA SHOT]. Keep
the lighting coherent and give each scene a visible action, not a
slideshow.

Use licensed or original music and sound: [MUSIC]. Tie sound effects to
visible events and leave room for the pauses. Keep the voice
intelligible and the captions clear on a phone. Render and inspect the
complete MP4, then return the video with its editable project,
narration and captions. Keep the ending intact and report any tool
limitation honestly. Do not publish it.

Read the Higgsfield Code Video Pipeline V2 Skill before starting:
[PIPELINE SKILL]
```

## Slot guide

- **[STYLE]** `full-3D`, `2D-in-3D` or `8-bit`.
- **[WHAT IT IS]** The title in quotes, plus the series and episode number if any, plus the one-line description. Example shape: `Episode 3, "Title", of "Series", a deadpan comedy about ...`.
- **[STYLE SENTENCE]** One sentence that says what is built how:
  - Full 3D: "Make the characters, objects and locations in 3D."
  - 2D-in-3D: "Use flat 2D characters inside a real 3D world."
  - 8-bit: "Draw and animate every visual with code, with no image generation and no borrowed game assets."
- **[FRAMING SENTENCE]** Say what kind of piece it is, so nothing is mistaken for something else: a comedy, a folk tale, a true story, a thought experiment. A hypothetical must be called one.
- **[LABEL]** The short line shown at the start. For a series, use the same label on every episode.
- **[STORY PARAGRAPH]** The story in order, in four to six plain sentences: "Open on ...", then what it builds through, then "End on ...". Describe only what the camera can see.
- **[TONE RULES]** Three to five sentences on how it is played: the acting style, what a character never does, where the camera holds for a beat, and what is never shown on screen.
- **[NARRATION]** The locked narration.
- **[TRUTH PARAGRAPH]** Depends on the kind of story:
  - Fact (history, science, how things work): name the credible sources to check against, give their links if the user supplied them, and list what must not be claimed, invented or exaggerated.
  - Hypothetical: say the limits of what is known, ask for uncertainty to stay in the wording, and forbid invented timelines or numbers.
  - Fiction: say there are no facts to check, name what must stay faithful (period, culture, clothing, setting), and forbid added lines, characters or plot.
- **[VOICE DIRECTION]** The voice type (age, accent, warmth) and the delivery, including how it changes across the film. If the user named a voice, write "Find [name] in the available voices and use ...".
- **[BUILD SENTENCE]** and **[LOOK RULES]** The renderer and the look, written as rules, because a bare style name gives a generic result:
  - Full 3D: "Build the animation with an available 3D code renderer." Then the look: realistic or stylised, materials, light, palette, and which few things are allowed to be brightly coloured.
  - 2D-in-3D: "Build and animate the sets in Blender or an equivalent available code renderer. Draw the heads, hands and facial expressions with code, and generate flat costumes and props on transparent backgrounds." Characters stay flat and face the camera, the scene's light, shadow and blur fall on them, feet stay on the ground, and the camera keeps moving.
  - 8-bit: "Build a crisp pixel world with original geometry, a small fixed palette and nearest-neighbour scaling, using an available code renderer." Labels are short enough to read at pixel size.
- **[CHARACTERS]** One line per character in this film only: name, age, role, face and build, outfit, and one defining trait or expression. Add minor roles and creatures in one last line.
- **[SETS]** The one to four locations, each with its time of day and mood.
- **[CAMERA SHOT]** The single shot that must land for the film to work, described precisely.
- **[MUSIC]** The mood of the track, where it changes or stops, and two or three sound cues tied to visible events.
- **[PIPELINE SKILL]** The link or file name the user gave for the pipeline skill. If they gave none, write "the attached Higgsfield Code Video Pipeline V2 Skill file" and remind them to attach it.

## Rules that always hold

- Original work only. Never rebuild someone else's video, borrow another channel's characters, or use a real person's likeness or voice without permission.
- Never promise views, virality or income, and never state a length as a platform requirement.
- A series keeps the same label, characters, sets, look and voice in every episode. Say so in the prompt when the story is one of several.
- If the story includes real tragedy, state it plainly. Never stage it as a gag or a spectacle.
- If the user asks for a second style of the same story, keep the narration and change only the style sentence, the build sentence and the look rules. Ask the pipeline to render it as a separate file and to say whether the voice and timing really match the first version.

## Fixing a finished film

The follow-up prompt names the shot and the one thing to change, and keeps everything else:

```
In the film we just made, change one shot: [WHICH SHOT]. [WHAT IS WRONG
AND WHAT IT MUST BE]. Keep every other shot, the narration and the
timing unchanged, and save the result as a new version.
```
