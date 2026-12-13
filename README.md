# claude-presentation

A skill for Claude Code that makes or extends a slide deck teaching one topic to your team.

## Install

```bash
npx skills add Everything-But/claude-presentation
```

Run it in the repository you want the skill in. The CLI records the skill's source and hash in `skills-lock.json`; run it again to pick up new versions.

## `/claude-presentation`

Type `/claude-presentation`, or just ask for a presentation, slides or a deck: Claude starts the skill on its own.

1. Reads the topic's sources: the links you give and, for a skill or doc installed in the repo, the installed copy.
2. Writes an outline only: per slide a title, 2–4 points and one named visual, at 2–4 slides per topic, ending on a recap of the whole process. For a new deck it waits for your go.
3. Builds the slides as a Claude Slides artifact, or adds a part to an existing deck: after the last part, in its own colour, with the recap updated in the same change.
4. Looks at every slide it wrote or changed, and says which ones it saw.
5. Revises only the slide you point at.

Its style rules: a flat infographic look, plain words in place of the source's jargon, the team's real names in examples, whole commands in one chip, and speaker notes on every slide.

Needs:

- The Claude artifacts connector, with a Slides type.
- Claude in Chrome or the built-in browser, to look at the slides.
