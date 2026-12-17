# 07 — Addictive design (the retention playbook)

This is the doc that matters for making a game people don't want to quit. It's built from Roblox's own engagement research and the patterns of its biggest titles (Adopt Me!, Blox Fruits, Pet Simulator, Doors).

## The three findings that contradict industry wisdom

Roblox's own data (reported by TechCrunch) shows successful Roblox games:

1. **Deliver immediate satisfaction** — the fun starts in the first seconds, not after progression.
2. **Get *worse* with tutorials.** Adding tutorials measurably decreases engagement. Teach through play: signposts, tooltips, and a first task that *is* the tutorial.
3. **Are social first.** The audience judges a game on "can my friends and I hang out in this?"

## The first session (designed for tourists)

Most players are **tourists**: they play for minutes, and decide in ~30 seconds. Design those seconds:

- **0–5s: spawn into fun.** Nothing to click before playing. No loading walls, no "press E to begin your journey".
- **5–30s: the core loop triggers.** For a simulator: numbers going up. For an obby: first obstacle cleared. For a horror game: the first scare.
- **30–90s: one visible reward.** A coin pickup, a pet, a badge — something that shows progression exists and is *visible to others*.
- **Exit on a hook, not a wall.** End the natural session with "one more": a nearly-filled meter, a hatch almost done, friends still inside.

## The long game (designed for locals)

Locals are a small fraction of players but nearly all deep engagement and spending. They need:

- **Depth systems**: prestige/rebirth loops, mastery, collections, trading economies.
- **Status**: leaderboards, cosmetic rarity, title/flex items others can see.
- **A reason to return**: events, season passes, rotating stock.
- **A trading system.** Nothing creates retention and social interaction like player-to-player trading — pair it with limited-time items and it's the Adopt Me! formula.

## Loop architecture

A healthy game has three nested loops:

| Loop | Length | Example |
|---|---|---|
| Core | seconds | Click → coins tick up |
| Session | minutes | Earn enough → buy an upgrade → core gets faster |
| Meta | days/weeks | Season event → new pet tier → trading market shifts |

If your core loop doesn't make the session loop faster/bigger, players plateau and leave; if there's no meta loop, locals have nothing to return for.

## Update cadence (the actual retention lever)

- **Weekly updates ideal, monthly minimum.** Players churn without fresh content, and re-acquiring a lapsed player is much harder than keeping an active one.
- **Theme every update** ("the Zoo update") so players instantly see what's new.
- **Make content earnable and limited.** Let players work for access to the new content — that's engagement, not friction.
- Announce updates in your group/community before they ship (see [08](08-publishing-and-liveops.md)).

## Scarcity, done fairly

Limited-time availability genuinely excites this audience — but Roblox's monetization guidelines ban fake urgency, and players punish dishonest FOMO. Rules:

- Every timer tells the truth.
- Limited items return (or rotate) rather than vanishing forever.
- Owning the thing beats being pressured about the thing.

## What to avoid

- **Appointment mechanics / timers that lock fun** ("come back in 8 hours") — Roblox players actively hate these and downvote them.
- Long tutorials, unskippable cutscenes, walls of text.
- Grind walls inside the first session.
- Paywalls before the first taste of fun.
- Boring first visual: dark empty maps read as "dead game" in the thumbnail-generation world.

## Fast feedback checklist

When testing a new feature, ask:

1. Can a brand-new player see and touch it within 30 seconds?
2. Does it give something visible to others?
3. Does it connect the core loop to the meta loop?
4. Is it earnable, not only purchasable?
5. Would I be annoyed if a game I loved did this to me?
