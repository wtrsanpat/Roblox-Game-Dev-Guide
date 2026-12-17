# 05 — Core systems

The systems nearly every Roblox game needs, with working patterns.

## Leaderstats (the player list)

The conventional stat system; the name `leaderstats` is what Roblox's player list looks for:

```lua
-- ServerScriptService/Leaderstats
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	local coins = Instance.new("IntValue")
	coins.Name = "Coins"
	coins.Parent = leaderstats

	local level = Instance.new("IntValue")
	level.Name = "Level"
	level.Parent = leaderstats
end)
```

Any server script can then read/write `player.leaderstats.Coins.Value`. `IntValue`/`StringValue`/`Folder` are generic "value" instances that replicate automatically.

## DataStores (saving and loading)

Persistence is **opt-in and manual** — nothing saves unless you store it:

```lua
local DataStoreService = game:GetService("DataStoreService")
local Players = game:GetService("Players")
local store = DataStoreService:GetDataStore("PlayerData_v1")

local DEFAULT_DATA = { coins = 0, level = 1, inventory = {} }

local function load(player)
	local ok, data = pcall(function()
		return store:GetAsync("player_" .. player.UserId)
	end)
	if ok and data then
		return data
	end
	-- first session OR a DataStore failure: give defaults (never wipe on error!)
	return table.clone(DEFAULT_DATA)
end

local function save(player, data)
	local ok = pcall(function()
		store:SetAsync("player_" .. player.UserId, data)
	end)
	if not ok then warn("Failed to save", player.Name) end
end

Players.PlayerAdded:Connect(function(player)
	player:SetAttribute("Loaded", false)
	local data = load(player)
	applyData(player, data)                    -- write into leaderstats etc.
	player:SetAttribute("Loaded", true)
end)

Players.PlayerRemoving:Connect(function(player)
	save(player, collectData(player))
end)

game:BindToClose(function()                     -- server shutdown: save everyone
	for _, player in Players:GetPlayers() do
		save(player, collectData(player))
	end
	task.wait(2)
end)
```

The habits that matter:

- **Wrap every call in `pcall`** — DataStore calls fail (rate limits, Roblox outages) and an unprotected call kills your whole script.
- **Never save `nil` over data on a failed read** — the #1 way beginners wipe player inventories.
- **`UpdateAsync` for read-modify-write** (safe against races); `SetAsync` for blind writes.
- **`BindToClose` is not optional** — servers can shut down before `PlayerRemoving` fires.
- Budget: ~`6 × players` requests per minute per store; cache aggressively, don't save every coin.
- **Version your store names** (`PlayerData_v2`) when you change the schema, and migrate.

## Shops (GUI + remote + validation)

The canonical loop: client presses Buy → RemoteEvent → server validates price & funds → mutates state → confirms. See [04](04-client-server-architecture.md) for the exact pattern. Rules:

- Prices live **server-side** only.
- Give items via a single `giveItem(player, itemId)` server function that every purchase path uses.
- Confirm purchases to the client only *after* the server commit succeeds.

## Cooldowns and rate limiting

```lua
local lastUse = {}
local COOLDOWN = 3

local function canUse(player)
	local now = os.clock()
	if lastUse[player.UserId] and now - lastUse[player.UserId] < COOLDOWN then
		return false
	end
	lastUse[player.UserId] = now
	return true
end
```

Apply this to every RemoteEvent that mutates state — it's both gameplay design and anti-exploit.

## A round system (the frame of every "match" game)

```lua
local Players = game:GetService("Players")
local MIN_PLAYERS = 2
local INTERMISSION, ROUND_TIME = 15, 120

while true do
	-- intermission
	repeat
		updateStatus(`Waiting ({#Players:GetPlayers()}/{MIN_PLAYERS} players)`)
		task.wait(1)
	until #Players:GetPlayers() >= MIN_PLAYERS

	-- start: teleport players to the arena
	local playing = table.clone(Players:GetPlayers())
	for _, player in playing do
		moveToArena(player)
	end

	-- round
	local deadline = os.clock() + ROUND_TIME
	repeat
		task.wait(1)
	until os.clock() >= deadline
		or #getAlivePlaying(playing) <= 1          -- last player standing

	-- end: declare winner, return to lobby
	declareWinner(getAlivePlaying(playing)[1])
	for _, player in Players:GetPlayers() do
		returnToLobby(player)
	end
	task.wait(3)
end
```

Track state in server memory (a `playing` table), not in per-player instances, and derive everything from it.

## Effects and feedback

- **TweenService** for motion/transparency/color; **`task.delay`** for timed effects; **`ParticleEmitter`/`Beam`/`Trail`** for juice.
- Play effects on the **client** (instant), decide outcomes on the **server** (true). A 100ms desync between seeing a hit and taking damage is fine — the reverse is not.
