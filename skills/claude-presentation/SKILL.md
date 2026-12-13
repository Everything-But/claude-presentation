---
name: claude-presentation
description: Make or extend a slide deck that teaches a topic to the team. Use when the user asks for a presentation, slides or a deck, for an outline of one, or to add a topic to an existing deck.
---

A deck here is a **teaching deck**: it turns one complex pattern into something a teammate understands in a few minutes. Every slide is one picture with a few words beside it.

## Steps

1. **Learn the topic from its sources.** Read every link the user gave and, when the topic is a skill or doc installed in this repo, the installed copy too. Where an article and the installed copy differ, the deck follows the installed copy, because that is what the team runs. Done when every claim you plan to put on a slide traces to a source you read.

2. **Outline.** Reply with the outline alone: per slide a title, 2–4 points and one named visual. Follow [Outline](#outline). For a new deck, end the turn here and build on the user's go. For a part added to an existing deck, go straight to step 3.

3. **Build.** Call `mcp__claude-artifacts__guide` with intent `slides` and follow it. For a part added to an existing deck, follow [Adding a part](#adding-a-part). Write every slide to [Style](#style).

4. **Look at every slide you wrote or changed.** Open the live deck in Chrome, or serve a local render over `http://127.0.0.1` (page tools cannot act on a `file://` tab). Done when each of those slides shows its content inside the margins with even spacing. In the closing message, name the slides you saw and any you did not.

5. **Revise.** The user points at a slide through the viewer state and asks for changes. Change what they named and leave the rest. When "part 3" or "these two" fits more than one thing on the slide, ask which. When a slide is cut, say which points leave the deck with it.

## Outline

- **Short.** 2–4 slides per topic, starting at the low end. A deck on one topic is a cover, those slides and a recap. Detail the presenter can say aloud goes in speaker notes.
- **Order per topic.** What it is, then how it works, then what to do with it. A topic the team could confuse with a neighbour gets one slide on when to use which.
- **Titles.** Short and plain: "What Is a Home Repo?", "Before vs After".
- **Visual first.** Name the drawing for each slide in the outline. The points are its labels.
- **Recap last.** The final slide shows the whole process as numbered steps, one per part.

## Adding a part

Find the deck the user names with `mcp__claude-artifacts__list_artifacts`.

- Read the deck's live files before each edit: the user also edits in the viewer, and their edits win.
- Place the part after the last part and before the recap, tagged `PART N · NAME`.
- Give the part a colour no other part uses.
- Build the part from the deck's existing layouts in its shared stylesheet; add a class only for a drawing the deck lacks.
- Update the recap in the same change: one more step in the part's colour, the closing line, the speaker notes, and the section descriptions in the deck's index.

## Style

- **Look.** A flat infographic: a coloured title pill, numbered steps ① → ② → ③ joined by dashed arrows, simple line icons, before/after panels, small status chips, and a side panel of 3–4 key facts (a grey label over a bold value, dashed lines between). One colour per part, with a light tint for its panels. The recap is the one dark slide. A reference image from the user sets the look in place of this one.
- **Plain words.** Write for a teammate who has never seen the topic. A source's own term ("frontier", "rule of thumb") becomes what it means ("the next open ticket that's not blocked"). Each label has one reading: "Can you write the question down exactly?" over "Is the question clear yet?".
- **Our examples.** Show the team's real repository, file and command names in place of the source's.
- **Commands.** One dark monospace chip holding the whole command with a real path: `/to-spec docs/checkout/map.md`.
- **Space.** A container fills its slide area, with its items spread evenly inside. A row of text stays the height of its text, centred beside a taller neighbour. When the user removes an element, re-space what remains and leave the gap unfilled.
- **Speaker notes.** Every slide carries 3–5 sentences, enough for a teammate to present it cold. Points cut from a slide move here.
