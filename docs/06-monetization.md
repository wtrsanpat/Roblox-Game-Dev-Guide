# 06 — Monetization

Every creator earns Robux from purchases, then converts Robux to USD through **DevEx** (requires 30,000 Robux minimum and a DevEx-eligible account; the conversion rate has been raised over time — check the current figure at <https://create.roblox.com/docs> before doing the math).

## The tools

| Tool | What it is | Best for |
|---|---|---|
| **Game Pass** | One-time Robux purchase, permanent | VIP, permanent boosts, extra areas |
| **Developer Product** | Repeatable purchase | Coins, currency packs, revives, temporary boosts |
| **Subscription** | Recurring monthly | Member perks, daily drops, seasonal passes |
| **Paid access** | One-time fee to enter the game | Premium experiences, closed betas |
| **Private server** | Monthly fee for a friends-only server | Roleplay, building communities |
| **Immersive ads** | Roblox-served ad units in your world | Passive income in high-traffic games |
| **Marketplace** | Sell avatar items for commission | Fashion games, item designers |
| **Creator Store** | Sell plugins (min $4.99) / models (min $2.99) for USD | Tooling for other devs |

## Implementing a Game Pass

```lua
local MarketplaceService = game:GetService("MarketplaceService")
local VIP_PASS_ID = 123456789

-- Check on join
Players.PlayerAdded:Connect(function(player)
	local hasPass = false
	local ok, result = pcall(function()
		return MarketplaceService:UserOwnsGamePassAsync(player.UserId, VIP_PASS_ID)
	end)
	if ok then hasPass = result end
	player:SetAttribute("VIP", hasPass)
end)

-- Handle purchases made while in-game
MarketplaceService.PromptGamePassPurchaseFinished:Connect(function(player, passId, purchased)
	if purchased and passId == VIP_PASS_ID then
		player:SetAttribute("VIP", true)
	end
end)
```

## Implementing a Developer Product

```lua
local MarketplaceService = game:GetService("MarketplaceService")
local PRODUCT_COIN_PACK = 987654321

MarketplaceService.ProcessReceipt = function(receiptInfo)
	local player = Players:GetPlayerByUserId(receiptInfo.PlayerId)
	if not player then
		-- they left; tell Roblox to retry later
		return Enum.ProductPurchaseDecision.NotProcessedYet
	end

	if receiptInfo.ProductId == PRODUCT_COIN_PACK then
		player.leaderstats.Coins.Value += 1000
		return Enum.ProductPurchaseDecision.PurchaseGranted
	end
	return Enum.ProductPurchaseDecision.NotProcessedYet
end
```

**ProcessReceipt rules:** assign it exactly once (a single server function); **always** return `PurchaseGranted` only after granting; `NotProcessedYet` makes Roblox retry the receipt — so your handler must be idempotent. Record granted receipts (e.g., a DataStore of processed `PurchaseId`s) to be safe against double-grants.

```lua
-- Prompting a purchase (client or server)
MarketplaceService:PromptProductPurchase(player, PRODUCT_COIN_PACK)
```

## Design guidance from Roblox's own docs

- **Tourists vs locals.** Tourists hop between games and buy items with immediate, visible effects ("make me stand out"); locals commit to your game and buy long-term value (battle passes, multipliers). Price a small tourist range ($1-ish) and a deeper local range.
- **Social features sell.** Limited-time items and trading systems create excitement and interaction — strongest combined.
- **Live ops beat launches.** Weekly updates (monthly minimum), themed, so players can see what's new. Regaining a lapsed player is far harder than keeping an active one.
- **Let players earn content** through play as well as purchase; a purely paywalled game reads as greedy.
- **Never fake urgency.** False scarcity, restarting countdowns, and "LAST CHANCE!" pressure are against Roblox's monetization guidelines — and Roblox users punish it with downvotes.
- **Chance-based purchases** (loot boxes) must disclose odds and be gated with `PolicyService` (see [09 — Safety & compliance](09-safety-and-compliance.md)).

## Creator payouts, honestly

Top experiences earn $10M+; thousands of creators earn meaningful money; but the revenue share on in-experience purchases has historically been a fraction of face value after Roblox's cut, and critics (People Make Games) argue the structure underpays young devs. Do the DevEx math on your projected Robux before treating it as income — and build because you enjoy it, with monetization as the bonus.
