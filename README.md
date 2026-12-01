# UE_Ivan

**Early Action-Adventure Prototype built with Unreal Engine 5.2 (Blueprints)**

> **Note:** This is an early 2024 Blueprint prototype created prior to my C++ projects. For my primary **Unreal Engine 5.7 C++ / GAS / StateTree** showcase, see **[ThreadTales](https://github.com/Vamsilver/ThreadTales)**.

---

## Implemented Systems (Blueprints)

- **Enemy AI (`Content/Enemy/`):** `AIC_Enemy` with sight & sound perception driving Behavior Trees (`BT_enemy`, `BBD_Enemy`), patrol routes (`BP_PatrolRoute`), and custom `BTTask_*` / `BTDecorator_*` nodes for chasing, blocking, and combo attacks.
- **Combat & Movement (`Content/Player/`, `CombatComponents`, `MotionWarping`):** Melee sword & shield combat, blocking, target lock, vaulting, weapon drop physics on death, and overhead enemy health bars.
- **Levels & Interactive World (`Content/Levels/`, `Content/Environment/`):**
  - Maps: `MenuLevel`, `Forrest`, `Dungeon_FirstLvl`, `Dungeon_BossLvl`.
  - Level mechanics: checkpoints (`BP_CheckPoint`), levers & doors (`BP_Lever`, `BP_LeverChecker`, `BP_Door`), spawners, death zones, quest items, sound triggers, and an opening story sequence.
- **UI & Session Prototypes (`Content/UI/`):** Settings menu, scoreboard, and in-game chat (`WP_Chat`).

---

## Project Stack & Contributors

- **Engine:** Unreal Engine **5.2** (Blueprints only, no custom C++ module)
- **Plugins:** `CombatComponents`, `MotionWarping`, `ModelingToolsEditorMode`
- **Contributors:** Roman Vasilev (`Vamsilver`) — gameplay, AI, checkpoints, combat/UI integration; `bulatello28` — environment/forest & UI widgets.
