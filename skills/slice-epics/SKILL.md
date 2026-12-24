---
name: slice-epics
description: Split a product spec, PRD, requirements doc or feature brief into epics that are vertical slices, ordered so each one ships a usable, demoable increment. Use this whenever someone asks to break a spec into epics, plan a roadmap or milestones from a spec, cut an MVP into deliverable chunks, or "slice" work vertically, even if they don't say "epic". Also use it as the first half of turning a spec into stories (see plan-epics-and-stories).
---

# Slice a spec into epics

An epic is a **vertical slice**: a piece of the product a user can actually use when it's done, cut through every layer it needs (UI, logic, data, tests), not one layer of the whole product. The point is that after each epic the product is a little more useful and can be demoed, tested end to end and, ideally, shipped. Horizontal epics ("all the models", "the whole UI", "the database") deliver nothing usable until the last one lands, hide integration risk until the end, and make progress impossible to see.

## Inputs

- **The spec.** Read all of it before slicing. Note every requirement, screen, flow, rule, edge case and acceptance criterion, with where it lives (section number or heading), because the coverage check at the end needs them.
- **The design.** If there are mockups or a design file, note which screens and components it shows; every screen in the design belongs to an epic.
- **What already exists.** If there is a codebase or a backlog, look at it: work already done or already ticketed is not part of any new epic, but an epic may build on it. Say what you found.
- **Conventions.** If the project already has epics (an `EPICS.md`, a tracker), match its numbering, naming and file layout.

## How to slice

1. **Start with a walking skeleton.** The first epic is the thinnest end-to-end path through the product: the app starts, one real flow works from the entry point to its result, and the build, tests and checks are in place. It is the only epic allowed to be mostly plumbing, and only as much plumbing as that one flow needs. If the skeleton already exists, the first epic is the first real user flow on top of it.
2. **Then one epic per user outcome.** Name each epic for what a user can do afterwards ("Play a quiz round with four options"), not for the code it touches ("Quiz engine"). A good test: could you demo it to someone who has never seen the code, and would they recognise it as progress?
3. **Thicken, don't widen.** When a flow is big, the first epic delivers the simplest complete version of it and later epics enrich it (more variants, edge cases, polish), rather than splitting it by layer.
4. **Keep cross-cutting quality inside the slices.** Accessibility, error handling, privacy and tests belong to the epic whose feature needs them. A separate "accessibility" or "polish" epic is a smell; allow one only for work that truly spans every finished feature (a final audit, release preparation), and say why.
5. **Size.** Aim for epics of roughly 3 to 8 stories, where a story is a change of up to about 500 lines. An epic of one story is probably a story; an epic of fifteen probably hides two outcomes.
6. **Order by dependency, then value and risk.** An epic may depend only on epics before it. Among those that are free, put the one that removes the most uncertainty or delivers the most value first.

## Output

Write the epics in this format (to `EPICS.md` unless the user or the project says otherwise):

```markdown
# Epics

<One or two sentences: what the spec is, what already exists, how the epics are ordered.>

## E01 — <User outcome, as a short phrase>

**Goal:** As a <role>, I can <do what>, so that <why it matters>.

**Slice:** <What the user can see and do when this epic is done, end to end, in two to four sentences. Name the screens, flows and rules it delivers.>

**Spec:** <Sections or headings of the spec this epic delivers, e.g. §3.2, §5 Validation.>

**Depends on:** <Epic IDs, or "nothing".>

**Out of scope:** <What a reader might expect here but belongs to a later epic (name it) or to no epic.>

## E02 — …

## Coverage

| Spec item | Epic |
|---|---|
| §3.1 Home | E01 |
| … | … |

## Open questions

- <Anything in the spec that is ambiguous, contradictory or missing and changes how the work is cut.>
```

## Before you finish

- **Coverage:** every requirement of the spec appears in exactly one epic, or is listed as explicitly out of scope with the reason. The coverage table is how you prove it; don't skip rows to save space.
- **Vertical:** read each epic's slice paragraph and ask whether a user could use the result. If the answer is "not until E05 lands", re-cut it.
- **Order:** no epic depends on a later one.
- **No invented scope:** the epics deliver the spec, not ideas of your own. Put suggestions under open questions instead.
