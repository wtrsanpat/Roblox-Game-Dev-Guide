# 02 — Studio basics

## The Instance tree

A place is one big hierarchy of `Instance` objects. Top-level services:

- **Workspace** — the 3D world. Everything with physical presence lives here.
- **Players** — one `Player` object per connected player, each holding `leaderstats`, `PlayerGui`, `Backpack` (inventory), `Character`.
- **ReplicatedStorage** — shared assets visible to server *and* clients (RemoteEvents, modules, prefabs).
- **ServerStorage** — assets only the server can see (spawnable enemies, private data). Use it for anything players shouldn't be able to read.
- **ServerScriptService** — server scripts live here.
- **StarterGui / StarterPack / StarterPlayer** — templates copied into each player's GUI/inventory/character on spawn.

Creating objects from code:

```lua
local part = Instance.new("Part")
part.Name = "Coin"
part.Position = Vector3.new(0, 5, 0)
part.Anchored = true
part.Parent = workspace
```

## Parts and models

- A `Part` is the atom: a box/sphere/cylinder with `Size`, `Position`, `Orientation`, `Color`, `Material`, and physics flags. **`Anchored = true`** stops it falling — the most common beginner bug is an unanchored map.
- `Model` groups parts; give it a **PrimaryPart** so `Model:PivotTo()` moves the whole thing.
- `MeshPart` holds imported meshes (Blender → FBX → Studio), `Union` merges parts, `SurfaceAppearance` gives PBR textures.
- **Terrain**: Studio's terrain editor sculpts smooth land with materials like grass, rock, water. `Terrain:FillBlock()`/`FillRegion` for code-generated terrain.
- **Lighting**: set `Technology` (Future = best shadows), `Atmosphere` for fog, `Sky` for skies. A few lighting settings are 80% of how "good" a Roblox game looks.

## Script containers and where code runs

| Container | Who runs it |
|---|---|
| `ServerScriptService` | Server scripts (most of your code) |
| `Workspace` (inside models) | Server scripts that are tied to a specific object |
| `StarterPlayerScripts` | Client scripts that run once per player |
| `StarterCharacterScripts` | Client scripts re-run every respawn |
| `ReplicatedStorage` | ModuleScripts shared by both sides |

## GUIs

Build UI in `StarterGui` with a `ScreenGui` root: `Frame` (containers), `TextLabel`/`TextButton`, `ImageLabel`, `TextBox`, `ScrollingFrame`. Key habits:

- Anchor frames with `AnchorPoint` (0.5,0.5 = center) + `Position` in **Scale** (0–1), not offset pixels, so UI survives different screens.
- `UICorner`, `UIListLayout`, `UIGridLayout`, `UIPadding` make decent-looking UI with little effort.
- Client-side only: change GUIs from LocalScripts, not the server.

## Animation and characters

- Character rigs are **R15** (15 body parts, modern) or **R6** (6 parts, classic). Set per-game in Game Settings → Avatar.
- Animate with the built-in Editor or in Blender; `AnimationController`/`Humanoid:LoadAnimation()` plays them.
- `Humanoid` drives health, walking, jumping; `Humanoid.WalkSpeed`/`JumpPower` are the two properties you'll change most.

## Plugins

Plugins extend Studio itself (grid tools, generators, batch renamers). They run in the editor, not your game, and many are on the Creator Store — or write your own with a `Plugin`-rooted LocalScript.
