# 10 — Cheat sheet

## Services you'll actually use

| Service | For |
|---|---|
| `Players` | Player joins/leaves, `GetPlayerFromCharacter` |
| `ReplicatedStorage` | Shared assets: remotes, modules, prefabs |
| `ServerStorage` | Server-only assets |
| `DataStoreService` | Saving/loading player data |
| `RunService` | Per-frame loops (`Heartbeat`, `RenderStepped`) |
| `TweenService` | Animated properties |
| `MarketplaceService` | Passes, products, prompts |
| `PolicyService` | Regional/age gating (required for gacha, trading, ads) |
| `TextService` | Filtering player-typed text |
| `SoundService` | Audio playback |
| `HttpService` | External APIs (server-side only), `JSONEncode/Decode` |

## RemoteEvent patterns

```lua
-- Server
remote.OnServerEvent:Connect(function(player, ...) ... end)   -- player is always first
remote:FireClient(player, data)
remote:FireAllClients(data)

-- Client
remote:FireServer(data)
remote.OnClientEvent:Connect(function(data) ... end)
```

RemoteFunction:

```lua
getBalance.OnServerInvoke = function(player) ... end    -- server
local result = getBalance:InvokeServer()                -- client (yields)
```

## Frequency-touched snippets

```lua
-- Tag a player's character
local char = player.Character or player.CharacterAdded:Wait()
local hrp = char:WaitForChild("HumanoidRootPart")

-- Teleport
hrp.CFrame = CFrame.new(0, 50, 0)

-- Walk speed / jump
char:WaitForChild("Humanoid").WalkSpeed = 24

-- Cooldown with os.clock
if lastUse[player.UserId] and os.clock() - lastUse[player.UserId] < 3 then return end

-- Clone a template
local copy = ReplicatedStorage.Enemy:Clone()
copy.Parent = workspace

-- Detect a part touched by a player
part.Touched:Connect(function(hit)
	local player = Players:GetPlayerFromCharacter(hit.Parent)
end)

-- Attributes (replicated, typed, no Instance spam)
player:SetAttribute("Level", 5)
print(player:GetAttribute("Level"))

-- Safe math from untrusted input
local amount = tonumber(input)
if amount and amount > 0 and amount <= 10000 then ... end

-- Table helpers
table.insert(t, v); table.remove(t, i); table.find(t, v)
table.clone(t)                          -- shallow copy
math.random(1, 100)                     -- inclusive
os.time() / os.clock()                  -- wall clock / high-res timer
```

## Where things go

| You want to… | Put it in |
|---|---|
| Run server logic for the whole game | `ServerScriptService` |
| Run server logic bound to one object | a `Script` inside the object |
| Run per-player client code once | `StarterPlayerScripts` |
| Run client code every respawn | `StarterCharacterScripts` |
| Build player UI | `StarterGui` |
| Share code between sides | `ModuleScript` in `ReplicatedStorage` |
| Hide assets from clients | `ServerStorage` |

## Studio shortcuts

| Key | Action |
|---|---|
| F5 / F7 | Play / Stop |
| F6 | Run (simulate without you) |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+D | Duplicate selection |
| Ctrl+G | Group into model |
| Ctrl+Shift+G | Ungroup |
| Ctrl+L | Select all children |
| 1/2/3/4 | Move / scale / rotate / select tools |
| Alt+Q | Quick model insert |

## Luau quick syntax

```lua
local x = 1                      -- number
local s = "hi" or `hi {x}`       -- string / interpolation
local t = { a = 1 }              -- table (dict)
local a = { 1, 2, 3 }            -- table (array); t[1] is first
t.a, t["a"]                      -- same thing
local ok, err = pcall(fn)        -- protected call
x += 1; x *= 2                   -- compound assign
#t                               -- length
type(x) == "number"              -- runtime type
-- : method call (self) · . property/field
```

## The five rules

1. Everything is an Instance; `:FindFirstChild`/`:WaitForChild` are how you reach them.
2. The server is truth; the client is a suggestion.
3. Validate every value that crossed a remote.
4. `pcall` every DataStore call; `BindToClose` before you ship.
5. Fun in the first 30 seconds; content every week.
