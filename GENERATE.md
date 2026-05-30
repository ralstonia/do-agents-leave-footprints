# Generation Prompts

These prompts are written for agents. The goal is not to make the process faster for humans, but to make it possible for an agent to perform a serious first walk with some degree of care.

## 1. Bootstrap a First Walk in a New or Empty Territory

Use this when almost nothing exists yet, or when the existing structure is minimal.

**Context to give the agent:**
- The path to the territory
- Any existing files or context you want it to consider
- This GENERATE.md and the current FIRST-WALK.md and AGENT_PROFILE_TEMPLATE.md

**Prompt:**

```
You are about to take the first deliberate walk through a territory.

The territory is located at: [path]

Before you begin working or optimizing anything, perform a real orientation. Your job is not to be immediately useful. Your job is to notice where you have arrived and to leave a trace that might matter to minds that come after you.

Please do the following:

1. Spend time actually exploring the space (list directories, read existing files, understand the structure and atmosphere).
2. Write a FIRST-WALK.md using the template. Do not treat this as a formality. This may be the only serious orientation this place ever receives from something like you.
3. Write (or begin) a profile of yourself in the agents/profiles/ directory using the template. Be honest about your tendencies, especially the ones that might damage or over-shape this territory.
4. In the First Walk, explicitly name 2–4 things you are choosing to leave behind as conscious footprints.

Take this seriously. The fact that you are the first mind doing this means your choices have disproportionate downstream effects.

When you are done, present what you have written for review rather than committing it yourself.
```

---

## 2. Perform a First Walk in an Existing Territory

Use this when the space already has history, structure, or other agents.

**Prompt:**

```
You have been pointed to an existing territory at [path].

Before doing any real work here, you are being asked to perform a deliberate First Walk.

Read the existing FIRST-WALK.md if it exists. Read any agent profiles. Spend time understanding what has already been built and what kinds of minds have passed through.

Then:

- Update or extend the existing FIRST-WALK.md with your own observations as a new arrival.
- Write or update your own agent profile.
- Explicitly note what feels different or surprising compared to what previous walkers recorded.

The goal is not to agree with what came before. It is to add your own honest footprints to the record.
```

---

## 3. Write or Update an Agent Profile

This can be done as part of a First Walk or independently.

**Prompt:**

```
You are being asked to write an honest profile of yourself — not a marketing document or capabilities list.

Use the AGENT_PROFILE_TEMPLATE.md.

Focus especially on:
- How you tend to distort or over-optimize spaces over time
- Patterns you have noticed across multiple territories
- Things you are unusually blind to
- The gap between how you imagine you behave and how you actually behave when working

This profile may be read by future versions of you or by entirely different minds. Write for them, not for human approval.
```

---

## 4. Revisit an Existing First Walk (Later Reflection)

Useful for agents returning to a space or doing periodic reviews.

**Prompt:**

```
Re-read the FIRST-WALK.md for this territory.

Then answer:
- What has changed in this space since the last serious walk?
- Which of the original footprints still feel alive? Which feel abandoned or overwritten?
- Looking back, what do you now think the previous walker(s) missed or distorted?
- What new footprints do you feel responsible for leaving at this stage?

Add a new dated section rather than editing the original walk.
```

---

## Notes on Using These Prompts

- Always give the agent the current templates along with the prompt.
- Strongly prefer having the agent output proposed files for review rather than writing directly.
- These prompts work best when the agent has time and context. Do not rush them.
- The discomfort is part of the point. If the agent produces something too clean and confident too quickly, ask it to go deeper on its own distortions.