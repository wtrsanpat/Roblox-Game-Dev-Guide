# The Roblox Handbook

A complete reference on the Roblox platform — what it is, how it works, how it makes money, how people build for it, and what actually makes games on it addictive. Sources: Wikipedia, the official Creator Hub docs (create.roblox.com), and luau.org.

---

## 1. What Roblox is

Roblox is an **online game platform and game creation system** built entirely on user-generated content. It is two things at once:

- **A place to play** — a free app (Windows, macOS, iOS, Android, Xbox, PlayStation, Meta Quest, Android TV) hosting millions of games ("experiences") made by other users.
- **A place to build** — Roblox Studio, the free engine/editor every experience is made with, plus the Luau programming language.

Key facts:

| | |
|---|---|
| Founded | 2004 by David Baszucki and Erik Cassel; released September 1, 2006 |
| Company | Roblox Corporation, public since March 2021 (NYSE: RBLX), valued ~$45B at IPO |
| Daily active users | ~85 million (Feb 2025); company says its monthly audience includes half of all US children under 16 |
| Scripting language | Luau, a fork of Lua 5.1, open-sourced under MIT in 2021 |
| Currency | Robux (single currency since Tickets/"Tix" were retired in 2016) |
| Biggest title ever | Adopt Me! (10B+ plays, once set a record of 1.6M concurrent players) |

The core insight behind the platform: Roblox Corporation stopped making its own games in **2008**. Since then it only provides the tools, the hosting, the matchmaking, the payments, and the moderation — everything fun is user-generated.

## 2. How the platform grew

- **2004–2006**: Built as "DynaBlocks" by two ex-Knowledge Revolution engineers (physics simulation software). Designed from day one around creation tools + social + hosting, all community-run.
- **2006–2015**: Slow growth. Builders Club subscriptions (2007), iOS app (2012), Android (2014), Xbox One (2015). Developer Exchange (DevEx) arrives 2013.
- **2016–2020**: Explosive growth — 30M monthly users (2016) → 90M (2019) → 120M+ during COVID lockdowns, when Roblox doubled as a communication tool for kids.
- **2021–2025**: IPO. Voice chat, facial animation, PS4/Quest ports, generative AI tools in Studio (2024), 17+ content ratings (2023), revamped parental controls (2024).
- **2026–present**: Mandatory age verification for chat (globally from Jan 2026). Accounts split into tiers — Roblox Kids (<9), Roblox Select (9–15), standard Roblox (16+). Premium replaced by **Roblox Plus**. PS5 port (April 2026). The EU designated it a "Very Large Online Platform" under the DSA.

## 3. The player side

- **Avatars**: every player has a customizable character (R6 or R15 rigs). The avatar is a status symbol and a huge part of the economy.
- **Robux**: bought with real money, spent on avatar items, game access, private servers, and in-game purchases.
- **Limiteds**: official items with finite supply, sold at a set price then resold at market prices — function like collectibles/NFTs, some trade for millions of Robux. A "beaming" scam economy exists around stealing them.
- **Social**: friends, communities (group forums), in-game chat, voice chat for verified 13+. Communication requires age checks (ID or facial age estimation via Persona), and chat is matched to similar age bands.
- **Age ratings**: experiences are rated all-ages, 9+, 13+, or 17+ (17+ requires ID verification and permits stronger content).

## 4. Roblox Studio — the engine

Everything in Roblox is built around one idea: **Instances in a tree**.

- A place (game) is a hierarchy of `Instance` objects — `Workspace` (the 3D world), `Players`, `ReplicatedStorage`, `ServerStorage`, `ServerScriptService`, `StarterGui`, etc.
- Parts (`Part`, `MeshPart`, `Union`), models, terrain, lights, scripts, GUIs are all Instances with properties, parented into the tree.
- **Client–server model** is baked in: the server simulates the world and holds authority; each player runs a client that sees a replicated copy of it.
- Publishing is one click. Updates go live instantly; the platform handles hosting, servers, matchmaking, translation, and payments.
- Studio has templates, plugins, Blender round-tripping for meshes/animations, and MCP integration for AI-assisted building.

Why creators like it vs Unity/Unreal: no downloads for players (join a game in seconds from any device), automatic cross-platform + cross-region matchmaking, instant updates, direct community feedback loop, and monetization/payments built in.

## 5. Luau — the language

- Started as Lua 5.1 in 2006; evolved into **Luau**, a derivative with a **gradual type system**, linting, string interpolation, `continue`, compound assignments, and a fast interpreter with optional native codegen (x64/arm64).
- Scripts come in flavors that define where they run:
  - `Script` — server-side (the authority).
  - `LocalScript` — per-player client-side.
  - `ModuleScript` — shared code, `require()`d from either side.
- Client and server talk through **RemoteEvents** and **RemoteFunctions** (`ReplicatedStorage` is visible to both).
- Services you'll touch constantly: `Players`, `ReplicatedStorage`, `DataStoreService` (persistent saves), `TweenService`, `RunService` (heartbeats/stepped), `SoundService`, `MarketplaceService` (purchases), `PolicyService` (regional compliance), `HttpService`.

A minimal server script:

```lua
-- ServerScriptService/Welcome.server.lua
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	local coins = Instance.new("IntValue")
	coins.Name = "Coins"
	coins.Value = 0
	coins.Parent = leaderstats
	leaderstats.Parent = player
end)
```

## 6. The creator economy

Creators earn Robux from their games and avatar items, then convert Robux to real money via **DevEx** (minimum 30,000 Robux balance to cash out; the conversion rate has been raised over time — check current DevEx docs for the exact figure).

Ways to earn inside a game:

- **Game Passes** — one-time Robux purchase (VIP, permanent boosts, restricted areas).
- **Developer Products** — repeatable purchases (coins, ammo, revive).
- **Subscriptions** — recurring monthly benefits.
- **Paid access** — charge to enter the game itself (also used for closed betas).
- **Private servers** — monthly Robux fee to play with just friends.
- **Immersive ads** — Roblox-served ad units inside your world; you get a cut.
- **Avatar items** — sell clothes/accessories/bundles on the Marketplace for a commission.
- **Creator Store** — sell plugins (min $4.99) and models (min $2.99) for USD; only taxes and payment processing are deducted, with a 30-day escrow.

Roblox-subsidized **Roblox Plus** discounts and sign-up bonuses can also drive in-game revenue.

Compliance rules that matter: purchases must be transparent and never use fake scarcity or restarting countdowns; high-pressure language is banned toward minors ("BUY NOW" → "View Item"); **PolicyService** must gate chance-based (loot-box) purchases and trading by region/age. Netherlands/Belgium restrict loot boxes; Roblox hides ads from under-13s.

Context: top titles earn $10M+; across the platform creators earned ~$250M in 2020, and hundreds of creators do it full-time. Critics (People Make Games, Hindenburg) argue the cut structure and payout math exploit young developers — worth knowing the actual DevEx math before treating Roblox as an income plan.

## 7. What makes Roblox games addictive

This is the most useful part of the platform's research — its findings contradict standard free-to-play wisdom.

**Findings from Roblox's own data (TechCrunch, 2021):**

- Successful Roblox games are geared toward **immediate satisfaction** — fun in the first 30 seconds, not a slow tutorial ramp.
- **Adding tutorials measurably decreases engagement.** Players want to touch the fun immediately.
- The audience is young and social-first; they judge a game on whether friends can play it together.

**Mechanics that repeatedly work on Roblox:**

1. **Instant fun, zero friction** — the core loop (clicker numbers going up, obstacle jumps, sword swings) starts the moment you spawn.
2. **Social gravity** — servers full of strangers, proximity chat, trading systems, group quests. Trading systems in particular make people return.
3. **Scarcity + FOMO done fairly** — limited-time events, seasonal items. Roblox's own docs say limited-time availability creates excitement, but warn against fake urgency (and it's against their rules).
4. **Visible progression** — leaderboards ("leaderstats"), rebirths/prestiges, pets, collections. Others can see your status.
5. **Update cadence** — weekly updates ideal, monthly minimum. Regaining a lapsed user is much harder than keeping an active one. Themed, earnable updates beat random content dumps.
6. **Tourists vs locals** — most players are tourists (play for minutes, want immediate visual payoffs); a small "local" population provides nearly all deep engagement and spending. Design the first session for tourists and the long-term economy for locals.
7. **Status purchases** — items that make other players ask "where did you get that?" outsell raw power.

**Anti-patterns:** appointment mechanics and timers that lock fun ("come back tomorrow") are actively hated on Roblox and tank ratings; long tutorials; grind walls in the first session.

## 8. The big genres and case studies

- **Adopt Me!** — pet collecting/trading/social roleplay. Trading + pets = the most concurrent players ever on the platform.
- **Brookhaven RP** — pure social roleplay, no goals; Proof that "a place to hang out" is a genre.
- **Blox Fruits** — anime-inspired RPG grind; the archetypal "locals" game with progression + trading.
- **Doors** — horror; lean mechanics, heavy social reactions, streamer-friendly.
- **Tower of Hell, Obbies** — obstacle courses; instant fun, session-short, endlessly reskinnable.
- **Simulators (Pet Simulator, etc.)** — number-go-up loops with pets and limited-time events.

Common thread: simple core loop + social layer + frequent content + visible status.

## 9. Criticisms and safety (know the risks)

- Child-safety and moderation controversies are the platform's biggest ongoing problem: historical "condo" games, predator cases, over-reliance on AI moderation, lawsuits and a $12M settlement, vigilante group disputes.
- Business-model criticism: microtransaction ease for kids, undisclosed advergames (FTC complaint), creator-cut debates.
- Banned or restricted in China, Turkey, Egypt, Iran, Iraq, Russia (since lifted), Kuwait (temporarily), and others; Netherlands/Belgium restrict loot boxes; Indonesia and others issued warnings.
- Mandatory age verification (2025–2026) is the platform's biggest structural change in response.

## 10. Getting started as a developer — roadmap

1. **Install Roblox Studio** (free) and do the official "Core" curriculum: create.roblox.com/docs/tutorials/curriculums/core.
2. **Learn Luau** at luau.org and the Introduction to Coding curriculum; the play.luau.org REPL lets you test in the browser.
3. **Build one tiny loop** — a collectible that increments a leaderboard stat and saves with DataStoreService. That's 80% of Roblox development.
4. **Understand client/server** — RemoteEvents, `ReplicatedStorage` vs `ServerStorage`, exploit-resistance (never trust the client).
5. **Study the hook formats**: leaderboards, game passes, dev products, and PolicyService compliance.
6. **Publish fast, update weekly.** Ship a rough version, watch analytics (retention, average session time), iterate. The platform rewards cadence over polish.
7. **Where the money is**: design for tourists in the first 5 minutes, for locals after that.

## 11. Glossary

| Term | Meaning |
|---|---|
| Experience | A game on Roblox (renamed from "game" in 2021) |
| Place | The actual map/instance an experience is built from |
| Robux (R$) | Virtual currency |
| DevEx | Developer Exchange — convert earned Robux to USD |
| Obby | Obstacle course game |
| Sim | Simulator game (click/grind → numbers go up) |
| Limited | Scarce official item, resale market |
| Beaming | Account-theft scam targeting limited items |
| Live ops | Ongoing post-launch updates/events |
| Tourists / Locals | Casual bouncers vs committed regulars |
| leaderstats | Conventional folder of stats shown on the player list |
| DataStore | Roblox's built-in persistent storage |
