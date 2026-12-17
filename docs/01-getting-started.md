# 01 — Getting started

## Install and set up

1. Install **Roblox Studio** from <https://create.roblox.com/studio> (free; a Roblox account is required).
2. Open Studio → **New** → pick a template. `Baseplate` for a blank world; `Obby`, `Racing`, or `FPS` templates come pre-wired.
3. Enable useful things early: **File → Studio Settings → Studio → "Luau type checking"** (set to Non-strict or Strict), and turn on the **Output** and **Explorer** windows if hidden (View tab).

## Your first experience in ten minutes

1. In the **Explorer**, expand `Workspace`.
2. Right-click → Insert Object → `Part`. Scale it with the move/scale tools (or set `Size` in Properties) and place it on the baseplate.
3. Insert a `Script` into `ServerScriptService` and paste:

```lua
local part = workspace:WaitForChild("Part")
local Players = game:GetService("Players")

part.Touched:Connect(function(hit)
	local player = Players:GetPlayerFromCharacter(hit.Parent)
	if player then
		print(player.Name .. " stepped on the part!")
		part.BrickColor = BrickColor.random()
	end
end)
```

4. Press **Play (F5)** and step on the part. Watch the Output window — that's the entire dev loop: edit, play, read output, repeat.

## The editor's key windows

| Window | Purpose |
|---|---|
| Explorer | The Instance tree of your place — where all objects live |
| Properties | Edit the selected Instance's properties |
| Output | `print()`, errors, and warnings |
| Script Editor | Write Luau code |
| Toolbox | Free models/audio meshes — use carefully (see "Free models" below) |

## Test properly

- **F5 (Play)** — you as one player.
- **Play → Test → Clients and Servers** — simulates multiple players with separate clients; this is how you test RemoteEvents and replication.
- **F6 (Run)** — the simulation runs without you as a player.

## Publish

- **File → Publish to Roblox** gives you a place; **File → Publish Selected Places** updates it.
- Update any time — players get changes the moment they rejoin. Version history is kept by Roblox.
- Configure the experience (name, icon, description, age rating) on <https://create.roblox.com>.

## Free models: a warning

Toolbox models are fine for trees and furniture, but never drop a random model's scripts into your game unexamined — "infected" free models with hidden backdoor scripts are the classic way beginner games get exploited. Insert the model, inspect every `Script` inside it, or delete any script you don't understand.

## Learning path

1. Official Core curriculum: <https://create.roblox.com/docs/tutorials/curriculums/core>
2. Introduction to Coding curriculum (Luau from zero).
3. Then read [03 — Luau fundamentals](03-luau-fundamentals.md) and [04 — Client–server architecture](04-client-server-architecture.md) in this repo.
