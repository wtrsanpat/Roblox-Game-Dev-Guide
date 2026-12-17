# 03 — Luau fundamentals

Luau is Roblox's derivative of Lua 5.1: dynamically typed at heart, with optional gradual type annotations, string interpolation, `continue`, compound assignments (`+=`), and a very fast VM. Reference: <https://luau.org>.

## The language in one screen

```lua
-- Variables. `local` everywhere; a global is a bug waiting to happen.
local coins = 100
local playerName = "Arya"

-- Types (dynamic, with optional annotations)
local isReady: boolean = true

-- Control flow
if coins >= 100 then
	print("rich")
elseif coins >= 10 then
	print("okay")
else
	print("broke")
end

for i = 1, 10 do
	if i == 3 then continue end
	print(i)
end

-- Tables are THE data structure: arrays, dicts, objects
local inventory = { "Sword", "Shield" }          -- array-like
local config = {                                 -- key-value
	name = "Arena",
	maxPlayers = 12,
	spawnRadius = 50,
}
print(`{config.name} holds {config.maxPlayers}`)  -- string interpolation

-- Functions
local function reward(player, amount: number): number
	local stats = player:FindFirstChild("leaderstats")
	if not stats then return 0 end
	local coins = stats:FindFirstChild("Coins")
	coins.Value += amount
	return coins.Value
end

-- Methods on tables (the `:` passes self)
local shop = {}
shop.items = {}
function shop:add(item)
	table.insert(self.items, item)
end
```

## The Instance API patterns

Everything you do with the world goes through Instance methods. Memorize these:

```lua
local workspace = game:GetService("Workspace")

local part = workspace:FindFirstChild("Part")          -- nil if missing
local part = workspace:WaitForChild("Part", 5)         -- waits up to 5s (yielding!)
local coin = workspace:FindFirstChildOfClass("Part")
for _, child in workspace:GetChildren() do             -- iterate (Luau generalized iteration)
	print(child.Name)
end
local clone = coin:Clone()                             -- deep clone; parent it yourself
clone.Parent = workspace
coin:Destroy()                                         -- remove permanently

-- Dot vs colon:
workspace:GetChildren()   -- colon: method call (self passed)
workspace.Name            -- dot: property
```

**Important**: `FindFirstChild` returns instantly (possibly `nil`); `WaitForChild` yields — never call it inside a hot loop, and beware code after it never running if the child never appears.

## Events (signals)

Most of Roblox is event-driven:

```lua
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)   -- subscribe
	print(player.Name, "joined")
end)

local connection = Players.PlayerAdded:Connect(handler)
connection:Disconnect()                        -- unsubscribe (avoid leaks!)

-- Fire your own signals with BindableEvent
local signal = Instance.new("BindableEvent")
signal.Event:Connect(function(msg) print(msg) end)
signal:Fire("hello")
```

## Yielding and scheduling

```lua
task.wait(2)                    -- sleep (prefer over deprecated `wait()`)
task.spawn(function() ... end)  -- run a new thread now
task.delay(5, function() ... end)             -- run in 5s
task.defer(function() ... end)                -- run at end of this frame

-- Frames
local RunService = game:GetService("RunService")
RunService.Heartbeat:Connect(function(dt) end)   -- every frame (server + client)
RunService.RenderStepped:Connect(function(dt) end) -- every render frame (client only)

-- Tweening (animated properties)
local TweenService = game:GetService("TweenService")
local tween = TweenService:Create(part, TweenInfo.new(1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { Transparency = 1 })
tween:Play()
```

## Type annotations (use them as you grow)

```lua
type PlayerStats = {
	coins: number,
	level: number,
}

local function getStats(player: Player): PlayerStats?
	local stats = statsStore[player.UserId]
	return stats -- `?` = may be nil; the checker tracks this
end
```

Gradual typing: annotate nothing and it runs fine; annotate the boundaries (module exports, function signatures) and Studio flags bugs before you press Play.

## Common pitfalls

- **Use `local`** — undeclared variables are globals, which are slow and leak between contexts.
- **`==` compares references for tables** — two identical tables are not equal.
- **Never trust `wait()`-style magic numbers**; drive logic from events, not sleep loops where an event exists.
- **Vector math**: `part.Position = part.Position + Vector3.new(0, 5, 0)`; use `+`/`*` on vectors directly, never per-axis.
- **`math.huge`/`NaN` and negatives** silently break physics — validate numbers you receive from clients.
- **Yielding in event callbacks** is fine (each connection runs its own thread), but yields inside `:GetChildren()` loops can outlive the loop.
