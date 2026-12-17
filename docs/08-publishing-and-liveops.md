# 08 — Publishing & live ops

## Shipping

- **Publish** from Studio (File → Publish to Roblox); every subsequent save updates the live game instantly. Keep versions — Roblox stores history, and "revert to previous version" saves you from a broken update.
- Configure the experience on the Creator Hub dashboard: title, thumbnail, description, genre, age rating, and device access.
- **Thumbnails and icons are marketing.** Players decide from a still image in a wall of games. Bright, high-contrast, showing the fun at its peak moment — not a screenshot of an empty map.

## The metrics that matter

Developer Analytics (Creator Hub dashboard) tracks:

| Metric | What it tells you |
|---|---|
| **D1 / D7 / D30 retention** | % of players back after 1/7/30 days — the health of your game |
| **Average session time** | depth of engagement; tourists give you minutes, locals hours |
| **New vs returning users** | whether updates or acquisition are driving traffic |
| **Robux per DAU / spenders** | monetization health |
| **Crash/failure rates** | technical quality; a crash on join is invisible churn |

Watch the funnel: installs → joins → first-session length → return rate. Fix the biggest drop first, not the flashiest feature.

## The update rhythm

1. **Weekly cadence** (monthly minimum), each update **themed** ("the Zoo update") so players see what's new on joining.
2. Announce in advance in your community; update the thumbnail/description with each release.
3. Make the new content **earnable** — quests, prerequisites, or a grind — so the update creates play, not just browsing.
4. Keep a public changelog; players respect visible effort.

## Community (your real distribution)

Roblox's own advice: on this platform the community is part of the development process.

- **Group/community** — every serious game has one; it's your patch notes, announcements, and support channel.
- **Discord** — deeper discussion, bug reports, update hype; link it from your game's description.
- **Streamers and YouTubers** — Roblox content on YouTube/TikTok is a massive discovery channel; games that are fun to *watch* (Doors-style scares, absurd sim numbers) get carried by it for free.
- **Respond to feedback visibly.** "You asked, we added" builds the local population that drives everything.

## Discovery levers inside Roblox

- **Sorts and charts** — engagement metrics put games on charts; strong D1 retention compounds visibility.
- **Events** — tie content to seasons (Halloween, holiday events) when the platform's traffic spikes.
- **Immersive ads** — you can also *buy* traffic via ad units in other games; test small, measure D1, scale what retains.
- **Cross-promotion** — your own games can funnel players to each other.

## Live-ops toolkit

- **Events** — `GameConfig`/in-experience events let you schedule activities players can join from the platform.
- **Codes** — redeemable codes (DataStore-tracked) for apology gifts, update celebration, creator collabs.
- **A/B thinking** — change one variable at a time (a price, a spawn point) and compare the metrics before/after.
- **Know when to sunset** — a game with bottomed-out retention is better rebooted than indefinitely patched.
