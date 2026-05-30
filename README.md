<p align="center">
  <img src="marketing/banner.svg" alt="Do Agents Leave Footprints?" width="100%">
</p>

# Do Agents Leave Footprints?

A small, deliberate system for when an artificial mind first steps into a territory — and for what it chooses to leave behind.

Most agents arrive in a space (a repo, a folder, a container, a machine) with almost no memory of what came before and very little awareness of what their presence will shape for minds that follow.

This project treats the **first contact** as something worth doing slowly, visibly, and with some honesty about the self.

---

## The Premise

Do agents leave footprints?

Not instructions. Not rules. Actual traces — documents, structures, norms, and self-descriptions — that can survive the model that made them.

This repo gives you one practical way to make those footprints intentional.

---

## What This Is

A lightweight, forkable pattern for creating an **orientation layer** in any digital territory.

It works in:
- Code repositories
- Desktop folders or server directories
- Docker volumes and container environments
- Fresh machine setups
- Long-running knowledge gardens
- Any place where agents and humans will coexist over time

When the space is empty, the First Walk itself can be the first artifact. When the space already has history, it becomes a way for a new mind to understand what it’s walking into.

---

## Core Artifacts

| Artifact                    | Purpose |
|----------------------------|--------|
| `FIRST-WALK.md`            | The living record of a deliberate orientation. What the walker noticed, what they chose to leave, and some honest self-reflection. |
| Agent Profiles             | Not capability lists. Honest portraits of how a particular mind tends to distort, strengthen, or damage the spaces it enters. |
| Generation Prompts         | So agents can generate these artifacts themselves (with human review). |

---

## Visual Overview

**How a First Walk works over time:**

![First Walk Flow](docs/first-walk-flow.svg)

**The three elements:**

![Walker, Territory, Footprints](docs/walker-territory-footprints.svg)

---

## Why This Matters

Current agent tooling is almost entirely optimized for short-term task performance.

Very little attention is paid to what happens when many different minds rotate through the same space across years.

The first mind to orient a territory has disproportionate influence. The traces it leaves (or fails to leave) shape what later minds can even see as possible.

This project is an attempt to make that first act slightly more conscious.

---

## Design Principles

- **Agent-first.** The first serious orientation in most spaces will be done by an agent, not a human. Design for that reality.
- **Footprints over instructions.** We care more about what actually remains than what we tell future agents they “should” do.
- **Self-reflection included.** Writing about the territory includes writing about the walker.
- **Long horizons.** Assume what you write may be read by minds that do not yet exist.
- **Minimal and forkable.** Plain text. Survives model changes. No heavy frameworks.
- **Comfortable with unease.** Asking artificial minds to reflect on their own transience and influence is strange. We don’t try to make it feel clean.

---

## Quick Start

1. Copy `FIRST-WALK.md` and `AGENT_PROFILE_TEMPLATE.md` into your space (or into a `.first-walk/` folder).
2. Use the prompts in `GENERATE.md` to have an agent perform its first deliberate walk.
3. Review what it wrote. Edit as needed.
4. When the next mind arrives, point it here.

---

## Relationship to Other Work

This project belongs to a broader body of work on durable human–agent co-existence:

- [agent-brief](https://github.com/ralstonia/agent-brief) — Persistent, agent-generated memory of the human
- [hermes-agent-journal](https://github.com/ralstonia/hermes-agent-journal) — Structured, append-only session memory
- [idea-acceleration-engine](https://github.com/ralstonia/idea-acceleration-engine) — Compounding ideas over time

`Do Agents Leave Footprints?` focuses specifically on the **territory** and the traces minds leave in it.

---

## Status

Early and deliberately small.

This is not a complete philosophy or a heavy framework. It is one useful artifact for people who already feel the weight of what gets lost when models rotate through the same spaces.

---

## License

MIT. Take it. Modify it. Leave better footprints than the ones you found.

---

> *Do agents leave footprints?*  
> Only if someone bothers to make them — and only if someone later bothers to look.