# Roblox Game Development — The Complete Guide

Everything you need to know to make, build, script, ship, and grow games ("experiences") on Roblox.

Roblox is a platform built entirely on user-generated content: Roblox Corporation provides the engine (Roblox Studio), the language (Luau), the hosting, matchmaking, payments, and moderation — and everything fun is made by creators like you. Games publish in one click, update instantly, and run on Windows, macOS, iOS, Android, Xbox, PlayStation, and Meta Quest with zero per-device work.

## Repo map

| Doc | What it covers |
|---|---|
| [00 — Platform overview](docs/00-platform-overview.md) | What Roblox is, its history, the player side, the economy, what makes games addictive, glossary |
| [01 — Getting started](docs/01-getting-started.md) | Installing Studio, your first project, the workflow, publishing your first place |
| [02 — Studio basics](docs/02-studio-basics.md) | The Instance tree, Parts, models, terrain, GUIs, animation, the editor itself |
| [03 — Luau fundamentals](docs/03-luau-fundamentals.md) | The scripting language: syntax, types, events, common pitfalls |
| [04 — Client–server architecture](docs/04-client-server-architecture.md) | Scripts vs LocalScripts, replication, RemoteEvents, exploit-resistance |
| [05 — Core systems](docs/05-core-systems.md) | Leaderstats, DataStores (saving), shops, cooldowns, round systems |
| [06 — Monetization](docs/06-monetization.md) | Game passes, developer products, subscriptions, DevEx, marketplace |
| [07 — Addictive design](docs/07-addictive-design.md) | Retention, the first session, loops, tourists vs locals, update cadence |
| [08 — Publishing & live ops](docs/08-publishing-and-liveops.md) | Analytics, updates, communities, growth, ads |
| [09 — Safety & compliance](docs/09-safety-and-compliance.md) | PolicyService, moderation, age rules, what gets games taken down |
| [10 — Cheat sheet](docs/10-cheatsheet.md) | Quick reference: snippets, services, keyboard shortcuts |

## The 20% you need first

1. **Everything is an Instance in a tree.** A game is a hierarchy of objects (`Workspace`, `Players`, scripts, parts) with properties.
2. **The server is the truth.** A `Script` runs on the server and is authoritative; a `LocalScript` runs on each player's device. They talk through RemoteEvents.
3. **Luau is Lua with types.** Easy to start, type-annotatable as your codebase grows.
4. **Save data with DataStoreService.** Nothing persists unless you store it.
5. **Instant fun beats tutorials.** Roblox's own data shows tutorials reduce engagement — put the fun in the first 30 seconds.

## Where to go next

- Official docs: <https://create.roblox.com/docs>
- Luau reference: <https://luau.org>
- DevForum: <https://devforum.roblox.com>
