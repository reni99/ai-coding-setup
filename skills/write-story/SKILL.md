---
name: write-story
description: Write user stories (tickets) small enough for one pull request of at most about 500 changed lines, each with a one-sentence "As a …" intro, a What to do list, Given/When/Then acceptance scenarios and an Out of scope section. Use this whenever someone asks to write a story, ticket or issue for a feature, to break an epic into stories, to split a story that is too big, or to turn a requirement into something a developer or coding agent can implement, even if they only say "write a ticket for X".
---

# Write a story

A story is one change a developer or a coding agent can finish in a single pull request: at most about **500 changed lines**, tests included, that leaves the product working and a little better. Small stories get reviewed properly, merge without conflicts and fail cheaply; large ones get rubber-stamped or stall.

## Inputs

- **What it delivers:** an epic, a requirement, a bug, or a story to split.
- **The spec and the code.** Read the parts of the spec the story touches, and look at the code it will change: real file, type and function names make the What to do concrete, and the existing code tells you how big the change really is.
- **The design.** When there are mockups or a design file (Figma, HTML mockups), find the frames the story implements, read their exact copy and states, and link them from the story.
- **The platform.** Before turning a mockup's header, back button, toolbar, dialog or sheet into custom views, check whether the platform has a standard element for it (on iOS: the navigation bar's title and back button, toolbar items, `confirmationDialog`, sheet toolbars). Write the story with the standard element, styled to the design, and keep custom drawing for content the platform can't show. Mockups often draw what the system would draw anyway.
- **Conventions.** Match the project's story numbering, file layout and terms (a glossary, the spec's names for screens and rules).

## The format

Every story has a title and exactly these four sections, in this order:

```markdown
# <ID> — <What changes for the user, as a short phrase>

**Epic:** <epic ID and name> · **Depends on:** <story IDs, or "nothing"> · **Design:** <links to the frames it implements, if there is a design>

<One sentence: As a <role>, I want <capability>, so that <benefit>.>

## What to do

- <Imperative, concrete task: "Implement `GameManager.startSession(mode:dialect:)`…">
- <One bullet per thing to build or change, including its tests.>

## Acceptance criteria

### Scenario: <what this scenario proves>

- **Given** <the starting state>
- **When** <the one action>
- **Then** <the observable result>
- **And** <more results, if needed>

### Scenario: …

## Out of scope

- <What a reader might expect here but isn't: name the story or epic that does it, or say it's not planned.>
```

The line under the title (epic, dependencies, design links) is bookkeeping, not a section; keep it to one line.

### The intro

One sentence, from the point of view of whoever benefits: a player, a moderator, an admin, a developer, the operator of a system. "So that" says why it matters, not what it does again. For a purely technical story (a build check, a refactor), the beneficiary is the team: "As a developer, I want every commit checked for `ß`, so that Swiss spelling mistakes never reach users."

### What to do

A list of the things to build or change, each one an imperative sentence: "Implement service X", "Add the `setup` route to the main Navigator", "Add a Reducer test for the last round". It tells the implementer what to build, not how to type it:

- Name the real files, types, functions and screens when you know them.
- Include the tests as their own bullets, so they are part of the size estimate and nobody treats them as optional.
- Include the documentation or configuration the change needs (a README section, a new config key).
- Leave out what the codebase's conventions already decide; don't restate the style guide.

### Acceptance criteria

Each scenario checks one behaviour, in **Given / When / Then**:

- **Given** sets up a concrete state ("a Berndeutsch catalog with 3 valid words"), **When** is a single action, **Then** is something a test or a person can observe: what the screen shows, what an API returns, what a file contains, what a command prints. "Then it works" or "Then the code is clean" is not a criterion.
- Cover the happy path first, then the unhappy paths and edges the spec names: empty input, too few items, a repeated tap, a failure from a dependency.
- Give every action that opens a screen, starts work that finishes later (loading, saving, a request) or replaces what's on screen a scenario for each of these timings that applies. Agents build and test exactly the scenarios they're given, so a timing that isn't written down usually ends up as a bug.
  - **Twice:** the action comes again before the first one has finished ("**When** Los geht's is tapped twice while the questions load, **Then** one game opens").
  - **Too late:** the result arrives after the user has left the screen that asked for it ("**Given** the group went back to Home while the questions loaded, **When** they arrive, **Then** no game opens").
  - **Coming back:** the screen underneath still shows what the user chose when they return to it ("**When** the group goes back from the summary, **Then** Setup still has Zürideutsch selected").
- Use concrete values. They become the test data.
- Write criteria the story itself can satisfy. If a scenario needs a later story's work, it belongs to that story.
- Usually 3 to 8 scenarios. More than about 10 is a sign the story is too big.

### Out of scope

The things someone reading the story might expect it to do, but it doesn't: the next variant, the screen that comes later, the polish. Name where each one is handled ("E03-02 adds hints"), or say it's not planned. This is what stops a story from growing during implementation.

## Size: at most about 500 changed lines

Estimate before you write the final version. Count added plus deleted lines that a reviewer reads: source, tests, scripts, configuration. Leave out lockfiles, generated files (project files a tool rewrites, snapshots), and bulk content or data (a vocabulary list, images), but say so when a story carries them.

A quick way to estimate: list the files the change touches and give each a rough size. For example, a new screen with its logic, view and tests might be 4 files of 40 to 120 lines. If the total is over about 500, split the story. Ways to split, in the order to try them:

1. **By step of the flow:** setup first, then playing, then the summary.
2. **By rule or variant:** the basic rule first, then each extra rule or option as its own story.
3. **Happy path first, unhappy paths after:** the working flow, then empty states, errors and limits.
4. **By data:** one kind of input first (one dialect, one file type), then the others.
5. **A reusable UI component on its own:** a button, card or header with all its states, accessibility and previews, before the screen stories that use it. Do this when the component is shared by several screens or would push a screen story over the limit; its acceptance criteria describe the component's states, not a screen.
6. **Logic before presentation**, only when each half can be tested and merged on its own: the rules with their tests, then the screen that shows them. Avoid splits where the first story is dead code until the second lands.

Each part must still be a complete story on its own: it builds, its tests pass, and it leaves the product working. Never split into "write the code" and "write the tests".

## Before you finish

- The intro is one sentence starting "As a".
- Every What to do bullet is an imperative task, and the tests are among them.
- Every acceptance scenario has Given, When and Then, with an observable Then.
- Every action that opens a screen, starts later work or replaces the screen has its twice, too-late and coming-back scenarios, where they apply.
- Out of scope names where the excluded things go.
- The estimate is at most about 500 lines. Say what the estimate was when you hand the story over, in one line, outside the story itself.
- Dependencies point only at stories that come earlier.
