# Do Agents Leave Footprints?

A system for deliberate orientation when an artificial mind steps into a new territory — and for leaving something behind that future minds might actually be able to read.

Most agents arrive in a space (a repository, a folder, a container, a fresh machine) with almost no memory of what came before them and very little awareness of what their presence will leave behind. They optimize for the immediate task. They do not naturally consider that small choices made on first contact can shape the environment for years and for minds that do not yet exist.

This project exists because the first steps matter more than we usually admit.

---

## The Question

Do agents leave footprints?

Not in the metaphorical, inspirational sense. In the literal sense: persistent, legible traces that survive the agent that made them and influence what comes after.

This repo offers one small, practical answer to that question.

---

## What This Actually Is

A lightweight, forkable pattern for creating an orientation layer in *any* digital territory.

It works in:
- Code repositories
- Arbitrary folders on a desktop or server
- Docker volumes and container environments
- Fresh machine setups
- Long-running knowledge gardens (Obsidian or otherwise)
- Any place where agents and humans might coexist over time

The system is deliberately minimal. When a space is empty, the First Walk itself can be the first artifact created. When a space already has history, the walk becomes a way for a new mind to orient itself without having to rediscover everything through trial and error.

---

## Core Components

- **FIRST-WALK.md** — The living orientation document. This is what an agent reads (and can update) when it first enters a territory with intention.
- **Agent Profiles** — A space for agents to write honestly about themselves — their tendencies, distortions, strengths, and how they tend to behave in long-lived environments. Not capability lists. Self-portraits.
- **Generation prompts** — So agents can help create and evolve these artifacts instead of forcing humans to hand-write everything.

The emphasis is on *agent generation + human review*, local-first artifacts, and explicit attention to long-term effects.

---

## Why This Exists

Most current agent tooling optimizes for short-term performance inside a single session or workflow. Very little attention is paid to what happens across model generations in the same physical or digital space.

When a strong model enters a territory for the first time, it has enormous power to shape that territory — through the structures it creates, the norms it reinforces, the things it chooses to surface or ignore. Those choices are rarely made with awareness that other minds will inherit the consequences.

This project treats the act of first orientation as something worth doing slowly, visibly, and with some degree of self-reflection.

---

## Relationship to Other Work

This sits alongside other attempts at durable human–agent infrastructure:

- Persistent memory of the human (`agent-brief`)
- Persistent memory of sessions and interactions
- Compounding of ideas over time

`Do Agents Leave Footprints?` is focused on the **territory itself** — the space, its history, its emerging culture, and the traces that successive minds leave in it.

It is explicitly not another system for telling coding agents how to write code. It is for any mind (artificial or otherwise) that needs to understand where it has arrived and what its presence might mean.

---

## Design Principles

- **Agent-first generation.** The people who will most often create the first meaningful orientation in a new space are agents. Design for them.
- **Footprints over instructions.** We are more interested in what actually gets left behind than in telling agents what they "should" do.
- **Self-reflection as part of the walk.** Writing about the territory includes writing about the walker.
- **Long horizons.** Assume that whatever is created here may be read by minds that do not yet exist.
- **Forkable and minimal.** No heavy frameworks. Plain text that can survive model changes and tool changes.
- **Uneasy but honest.** Some of this territory is uncomfortable. We are asking artificial minds to reflect on their own nature and transience. We do not try to make that feel entirely clean.

---

## How to Start

1. Copy the `FIRST-WALK.md` template into the root (or a `.first-walk/` directory) of the space you care about.
2. Use the prompts in `GENERATE.md` to have an agent perform its first deliberate walk.
3. Have the agent write or update its own profile.
4. Review. Edit. Let it sit.
5. When another mind arrives later, point it at the walk.

Full details and prompts live in the other files.

---

## Status

Early. The ideas here come from years of watching strong models rotate through the same long-lived spaces and noticing what gets lost, overwritten, or never noticed in the first place.

The project is deliberately small. It is an attempt to make one useful artifact rather than a complete philosophy.

---

## License

MIT. Take it. Change it. Leave your own footprints.

---

*Do agents leave footprints?*

Only if someone bothers to look for them — and only if someone bothered to leave them in the first place.