# 04 — Client–server architecture

Roblox games are multiplayer by default. Every experience runs one **server** simulating the world, and one **client** per player, each seeing a replicated copy. Understanding what runs where is the single biggest skill gap between beginners and real Roblox developers.

## Who runs what

| | Script (server) | LocalScript (client) |
|---|---|---|
| Truth about state | ✅ authoritative | ❌ a copy, can be faked |
| Where it lives | `ServerScriptService`, `Workspace`, `ServerStorage` | `StarterPlayerScripts`, `StarterCharacterScripts`, `StarterGui` |
| Sees | all players, all instances | own player + replicated world |
| Stores data | `DataStoreService` | nothing persistent |
| Trust | absolute | **zero** |

**Replication rules of thumb:**

- Changes the *server* makes to `Workspace` replicate to everyone.
- Changes a *client* makes locally (own GUI, own effects) stay on that client — perfect for visuals, meaningless for gameplay.
- Client scripts *cannot see* `ServerStorage` or `ServerScriptService`.
- A client can create/modify anything it likes locally, including pretending it bought something — hence: **never trust the client**.

## RemoteEvents and RemoteFunctions

The bridge between sides, usually parented to `ReplicatedStorage`:

```lua
-- ReplicatedStorage/BuyItem (RemoteEvent)
-- SERVER (Script in ServerScriptService)
local RS = game:GetService("ReplicatedStorage")
local buyItem = RS:WaitForChild("BuyItem")
local prices = { Sword = 100, Shield = 250 }

buyItem.OnServerEvent:Connect(function(player, itemName)
	-- VALIDATE EVERYTHING: the client is an enemy
	local price = prices[itemName]
	if not price then return end                    -- unknown item
	local coins = player.leaderstats.Coins
	if coins.Value < price then return end          -- can't afford
	coins.Value -= price
	giveItem(player, itemName)
end)

-- CLIENT (LocalScript)
local RS = game:GetService("ReplicatedStorage")
local buyItem = RS:WaitForChild("BuyItem")
buyButton.MouseButton1Click:Connect(function()
	buyItem:FireServer("Sword")
end)
```

```lua
-- RemoteFunction: a request that waits for a reply
-- SERVER
getBalance.OnServerInvoke = function(player)
	return player.leaderstats.Coins.Value
end

-- CLIENT
local balance = getBalance:InvokeServer()  -- yields
```

**RemoteFunction caution**: `InvokeServer` yields, and an erroring callback surfaces on the caller; prefer RemoteEvents + a local prediction for anything latency-sensitive, and keep RemoteFunctions for occasional queries.

## Patterns that work

**Server does logic, client does feel.** The server decides "the sword hit, health went down"; the client shows the swing animation and the particle burst instantly, without waiting for the round trip.

**Client → server: send intent, not state.** `FireServer("useAbility", "dash")` — never `FireServer(myCoinsValue)`. The server re-derives everything from its own state.

**Server → client: broadcast facts.** `remote:FireClient(player, event)` for personal messages, `:FireAllClients()` for announcements.

**Rate-limit every remote.** Track last-call timestamps per player per remote and drop spammers — or an exploiter will call it 1000×/second.

## The security checklist

1. **Validate all client input** — type, range, existence, permissions.
2. **Never trust client-reported values** (damage, position of others, purchase results).
3. **Keep secrets server-side** — loot tables, reward logic, admin lists.
4. **Sanitize names/strings** before display or storage (they can hold filter-evasion text).
5. **Check `player.UserId`** for admin actions — never usernames.
6. Exploiters have full access to the client's code and memory; anything a LocalScript knows, they know.
