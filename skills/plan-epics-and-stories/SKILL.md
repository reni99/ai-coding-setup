---
name: plan-epics-and-stories
description: Turn a whole spec, PRD or requirements document into a backlog, first slicing it into vertical-slice epics and then writing every epic's stories (each at most about 500 changed lines, with an "As a …" intro, What to do, Given/When/Then scenarios and Out of scope). Use this whenever someone wants a spec broken down into epics and stories, a full backlog or implementation plan made from a spec, or tickets for an entire MVP, even if they don't use the words "epic" or "story".
---

# Plan epics and stories from a spec

This skill runs two others in order and then checks that their output fits together:

1. **slice-epics** cuts the spec into vertical-slice epics.
2. **write-story** writes each epic's stories.

Load each one when you reach its step (with the Skill tool, or by reading `../slice-epics/SKILL.md` and `../write-story/SKILL.md` next to this file) and follow it; this file only adds what happens between and after them.

## 1. Look before you slice

- Read the whole spec, and look at the design (Figma file, mockups) if there is one: which screens exist and which UI components repeat across them.
- Look at the code and the existing backlog (tracker, `EPICS.md`, `stories/`). Work that is done or already ticketed is not planned again; list what you found, so the user can correct you.
- Match the project's conventions: IDs, file layout, language, the spec's names.

## 2. Slice into epics

Follow **slice-epics**. Write `EPICS.md` (or the location the project uses).

**Checkpoint.** Before writing stories, show the user the epic list: ID, name, goal and dependencies, one line each, plus the open questions. Stories are many times the work of epics, and a wrong cut is cheap to fix now and expensive later. Continue without waiting only when the user said to do it all in one go.

## 3. Write the stories

Follow **write-story** for each epic, in epic order, so a story can depend on stories of earlier epics.

- **Order inside an epic:** the first story is the thinnest version of the epic's slice that works end to end; the others thicken it. A story depends only on stories before it.
- **Shared components first:** when the design repeats a component across screens (a header, a button with states, a card), give it its own story before the first screen that uses it, and have the screen stories use it by name.
- **IDs:** the epic's ID plus a number, e.g. `E02-03`, unless the project numbers differently.
- **Files:** one file per story, `stories/<epic-id>-<epic-slug>/<story-id>-<story-slug>.md`, unless the project lays them out differently.
- **Many epics:** epics can be written in parallel (for example one subagent each) once the epic list is fixed. Give each writer the spec, the design links, the epic list, the stories of earlier epics (or the names they define) and the write-story skill, and do step 4 yourself afterwards.

## 4. Check the whole backlog

Read all stories together and fix what doesn't fit:

- **Coverage.** Every spec item in the epics' coverage table is delivered by at least one story's acceptance criteria. Something listed under one story's Out of scope is done by another story, or is out of scope for the whole plan.
- **No overlap.** Two stories don't build the same thing. When they touch the same file, their What to do lists don't conflict.
- **Dependencies** form no cycle, and none points forward to a later story.
- **Size.** Every story is estimated at about 500 changed lines or less. Split any that isn't.
- **Each story stands alone.** After any prefix of the backlog is merged, the product builds and works.

## 5. Add the index and hand it over

Add a table to `EPICS.md` (or a `stories/README.md`) listing every story, in implementation order:

| Story | Title | Depends on | Estimate |
|---|---|---|---|
| E01-01 | … | nothing | ~250 lines |

Then tell the user, briefly:

- how many epics and stories there are, and the first few stories to start with,
- the open questions that changed the cut, or that a story is waiting on,
- what you found already done and therefore left out.

Filing the stories in a tracker (Linear, Jira, GitHub Issues) is a separate step: do it only when the user asks, after they have read the files, and keep the files as the source the issues were made from.
