# 09 — Safety & compliance

Roblox is a platform whose audience is mostly children, and its rules around safety and compliance are enforced — violating them gets content moderated, experiences age-gated, or accounts terminated. This doc covers what a developer must do.

## Age ratings

Every experience gets a content maturity rating (All ages, 9+, 13+, 17+) based on declared content (violence, horror, romance, alcohol, etc.). Consequences:

- 17+ experiences require ID-verified users and can contain stronger content; they're a smaller audience.
- A mismatch between declared rating and actual content is a moderation risk — rate honestly.
- Players under the relevant age simply can't join higher-rated games.

## PolicyService (mandatory for several features)

`PolicyService` tells you what each player is allowed to see/do based on their **region, age, and platform**. You are required to use it for:

- **Paid random items** (loot boxes/gacha) — hide for players in regions that ban them (e.g., Netherlands/Belgium loot-box rules).
- **Paid item trading** — hide trading in regions that disallow it.
- **Subscriptions / commerce eligibility**.
- **Immersive ads** — only show where allowed.

```lua
local PolicyService = game:GetService("PolicyService")

local function canBuyRandomItems(player)
	local ok, info = pcall(function()
		return PolicyService:GetPolicyInfoForPlayerAsync(player)
	end)
	return ok and info.ArePaidRandomItemsRestricted == false
end
```

Call it once per player at join, cache the result, and gate the relevant UI/remotes on it.

## Monetization conduct

From Roblox's monetization guidelines:

- **No fake scarcity or pressure**: no inaccurate countdowns, no "almost out of stock" lies, no auto-restarting "24 hour" deals.
- **No high-pressure language toward minors**: "GET IT NOW!" → "View Item"; "LAST CHANCE, ACT NOW!" → "See Price".
- **Disclose odds** for any chance-based purchase.
- **No misleading discounts** (permanently "on sale" prices).
- Purchases must always be a clear, deliberate user choice.

## Chat, UGC, and content you create

- **Text filtering**: any user-visible text a player types must go through Roblox's `TextService:FilterStringAsync` before display (chat, custom names, signs). Displaying unfiltered player text is a strikeable offense.
- **Audio/images**: only upload content you have rights to; copyrighted audio gets assets removed and can end in takedowns (Roblox has been sued over music licensing before).
- **No off-platform bait**: links soliciting players to external sites (or "free Robux" scams) are removed and ban-worthy.
- **Moderate your community**: if your game has trading or chat, watch for scams and exploitation; you're an operator, not just a builder.

## The platform context

Roblox's biggest structural changes all came from safety enforcement — mandatory age verification for communication (2025–2026), account tiers (Kids/Select/16+), revamped parental controls, and bans or warnings in several countries. Designing with these constraints in mind isn't just compliance: games that treat young players honestly (fair timers, honest pricing, filtered chat) are also the ones that build a community instead of a moderation queue.

## A developer's compliance checklist

1. Declared age rating matches actual content.
2. `PolicyService` gates every region-sensitive feature (gacha, trading, ads).
3. Odds disclosed for all chance-based purchases.
4. No fake timers, fake scarcity, or pressure language.
5. All player-generated displayed text passes through `FilterStringAsync`.
6. Admin actions check `UserId`, not username.
7. Player data stored securely (server-side only), never exposed to clients.
