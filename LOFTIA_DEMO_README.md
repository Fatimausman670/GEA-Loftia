# Loftia – Cozy Interior Design Demo (UE 5.8)

## How to open and run
1. Open `D:\Loftia\Loftia.uproject` in Unreal Engine 5.8.
2. The editor opens the map **/Game/Game** (it is also the game default map).
3. Press **Play** (Alt+P). The game mode `BP_LoftiaGameMode` spawns `BP_PlayerCharacter` at the PlayerStart outside the house.

### Controls
| Input | Action |
|---|---|
| W A S D | Move |
| Hold Right Mouse + move mouse | Rotate camera (Q / E also turn the camera) |
| Space | Jump |
| Tablet icon (bottom centre) | Open the furniture tablet |
| Left click furniture | Select it and show the colour palette; hold and drag to move it on the floor |
| Left click a wall | Select the wall and show the colour palette |
| Left click empty floor/sky | Clear selection |
| R | Rotate the selected furniture 45° |
| Menu button (top right) | Pause menu: Resume, Music On/Off, Restart, Quit Game |

## Blueprints (all in /Game/Loftia)
| Asset | Purpose |
|---|---|
| Blueprints/BP_PlayerCharacter | Third-person character: spring-arm camera, WASD/mouse, click-select, drag on floor, R rotate |
| Blueprints/BP_HouseDoor | Door that swings open via a trigger box and plays the door sound; also holds a camera-only blocker box |
| Blueprints/BP_Furniture | Spawned furniture piece: sets mesh, grounds itself, creates its dynamic material, spawns Niagara + sound |
| Blueprints/BP_Wall | Room wall with its own dynamic material |
| Blueprints/BP_GameManager | Music, HUD creation, furniture catalogue, spawn, selection, colour application |
| Blueprints/BP_LoftiaGameMode | Game mode (default pawn = BP_PlayerCharacter) |
| Widgets/WBP_HUD | Tablet icon, Menu button, hint text, hosts palette and tablet |
| Widgets/WBP_Tablet | Tablet screen with the two furniture sets and Close |
| Widgets/WBP_ColorPalette | 9 colour buttons (White, Black, Grey, Beige, Brown, Pink, Blue, Green, Yellow) |
| Widgets/WBP_PauseMenu | Resume, Music On/Off, Restart, Quit Game (pauses the game) |
| FX/NS_FurniturePop | Niagara system played when furniture appears |

## Where each lab is implemented (all Blueprint nodes)
**Lab 10 – Audio**
- `BP_GameManager` → component `MusicAudio` (Audio Component, looping `S_BackgroundMusic`). BeginPlay → **Fade In**.
- `BP_GameManager` → function `ToggleMusic`: **Fade Out** / **Fade In** on the Audio Component, called from `WBP_PauseMenu` → BtnMusic.
- `BP_HouseDoor` → OnComponentBeginOverlap(DoorTrigger) → **Spawn Sound at Location** `S_DoorOpen`.
- `BP_GameManager` → function `PlayClick` → **Play Sound 2D** `S_UIClick`, called by every UI button.
- `BP_Furniture` → `InitFurniture` → **Spawn Sound at Location** `S_FurniturePop` (optional furniture-appear sound).

**Lab 6 – Dynamic Materials**
- Material `Materials/M_Tintable` with Vector Parameter **TintColor** (plus scalar `TintAmount`, texture `BaseTex`).
- `BP_Furniture` → `InitFurniture` → **Create Dynamic Material Instance** → stored in variable `DynMat`.
- `BP_Wall` → BeginPlay → **Create Dynamic Material Instance** → `DynMat`.
- `BP_Furniture.SetTint` / `BP_Wall.SetTint` → **Set Vector Parameter Value** (`TintColor`) + Set Scalar Parameter Value (`TintAmount` = 1).
- `WBP_ColorPalette` buttons → `BP_GameManager.ApplyColor` → SetTint on the selected furniture or wall.

**Lab 7 – Niagara**
- `FX/NS_FurniturePop`: Fountain-based emitter "Pop", **Spawn Burst Instantaneous = 30**, no Spawn Rate, Emitter State **Loop Behavior = Once**.
- Triggered in `BP_Furniture.InitFurniture` by **Spawn System at Location** (at the piece's location + 40 Z).

## Other content added
- `/Game/Loftia/Audio`: S_BackgroundMusic (loop), S_DoorOpen, S_UIClick, S_FurniturePop (placeholder sounds synthesized for the demo; source WAVs in `D:\Loftia\SourceAudio`).
- `/Game/Loftia/Materials`: M_Tintable and its instances, MI_House, wall/floor/ceiling/door MIs, M_UI_KeyedImage (tablet images with their grey/white backgrounds keyed out), M_Water.
- `/Game/Assets/center_island/SM_Island_Walkable`: **copy** of the island mesh using "complex as simple" collision so the player walks on the real terrain. The original `ci` asset is unchanged.
- Level `/Game/Game`: island, cottage exterior scaled up to 16 (collision off on the level actor only), interior bedroom made of BP_Walls + floor + ceiling, entrance ramp, door, 3 warm lights, ocean plane, GameManager.
- Bedroom size: about 1200 × 970 units, floor top at Z = -130, ceiling at about Z = 250, door opening 160 wide × 240 tall. Furniture spawns at (-40, 120, -130) and is clamped to X -540…460, Y -250…490 (set as `SpawnPoint` / `RoomMin` / `RoomMax` defaults on `BP_GameManager`).

## Tested in Play-In-Editor
- Player spawns outside; WASD movement; camera follows; camera rotation (RMB / Q,E).
- Door opens on approach and `S_DoorOpen` plays (confirmed with `au.Debug.Sounds`); player walks into the empty bedroom.
- Tablet opens/closes; spawning items from both sets; Niagara burst visible on spawn; `S_FurniturePop` and `S_UIClick` play.
- Click-select furniture, drag on the floor (stays at floor height, clamped to the room), R rotates 45°.
- Palette recolours furniture (bed → pink) and walls (back wall → blue).
- Menu pauses the game; Music Off fades the music out and Music On fades it back; Resume; Restart reloads the level; Quit Game ends the session.

## Limitations
- The character asset is a static mesh with no skeleton, so it glides without a walk animation.
- Neither furniture set contains a wardrobe or dresser; the tablet offers 4 pieces per set (bed, side table/stool, armchair, lamp/vanity chair).
- Furniture can overlap other furniture (no physics or snapping, as requested); it is clamped inside the room.
- The interior room is a separate simple box placed inside the cottage model (the cottage mesh is a solid exterior shell).
- Sounds are simple synthesized placeholders.
