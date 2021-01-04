# Naming Rules
To keep Assets in order and not prevent confusion some naming rules were put in place
## Editor assests
When naming **ANY** editor asset you **must** put `prefix` in front of their name<br/>
Example: `BP_Player`, `DT_Quests`
### Prefixes
* Blueprints
  * Blueprint class - `BP_`
  * Struct - `S_`
  * Blueprint Function Library - `BPF_`
  * Effects
    * Effect - `BPE_`
* Textures
  * Texture(optional) - `T_`
  * Material - `M_`
  * Material Instance - `MI_`
* Paper2D
  * Sprite - `PS_`
  * Flipbook - `FB_`
  * Tileset - `TS_`
  * TileMap - `TM_`
* Data
  * Data Table - `DT_`
* UI
  * UI - `UMG_`

* AI
  * Behaviour Tree - `BT_`
  * Blackboard - `BB_`
* Dialog System
  * Dialog Condition - `DC_`
  * Dialog Event - `DE_`
  * Dialog - `D_`

## Code assets
Unreal automaticly applies everything needed so dont add *any* prefixes when creating new class