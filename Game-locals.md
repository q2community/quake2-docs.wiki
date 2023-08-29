# Locals

## Edict locals

### edict_s

| Internal name | Type | Description |
| --- | --- | --- |
| s | entity_state_t | Struct that stores information on the entity's state |
| client | struct gclient_s | Allows control over client controlling ent (player pawn) |
| inuse | qboolean | Checks to see if the ent is in use (?) |
| linkcount | int | TBA |
| area | link_t | TBA |
| num_clusters | int | TBA |
| clusternums [MAX_ENT_CLUSTERS] | int | TBA: MAX_ENT_CLUSTERS is equal to 16 |
| headnode | int | TBA |
| areanum | int | TBA |
| areanum2 | int | TBA |
| svflags | int | TBA | 
| mins | vec3_t | TBA | 
| maxs | vec3_t | TBA | 
| absmin | vec3_t | TBA | 
| absmax | vec3_t | TBA | 
| size | vec3_t | TBA | 
| solid | solid_t | TBA |
| clipmask | int | TBA |
| owner | edict_t | Owner ent? TBA |

**Very important: when modifying the edict_s struct for any reason, do NOT modify anything above this line as the server expects the fields in the exact order it is written out above. Any modification of the above, for any reason, will most likely require a custom built client/server.**

| Internal name | Type | Description |
| --- | --- | --- |
| movetype | int | TBA |
| flags | int | TBA |
| model | char | TBA. md2? |
| freetime | float | TBA |
| message | char | Used mostly by triggers to print to the center of the screen. |
| classname | char | TBA |
| spawnflags | int | Binary flags that affect the behavior (or even appearance) of an entity, usually on spawn |
| timestamp | float | TBA |
| angle | float | TBA |
| target | char | the targetname of any entities the ent will use |
| targetname | char | a specific identifier for any ent to find and use |
| killtarget | char | like target, but activates upon ent being killed (for instance, this can be used to chain multiple monsters to a trigger_counter) |
| team | char | if ent is used, activates all other ents with the same teamname - this can be used for doors that are made of multiple brushes, for instance |
| pathtarget | char | mostly used for func_trains and path_corners - when a train hits a path_corner, it will activate its pathtarget, if one exists |
| deathtarget | char | TBA |
| combattarget | char | TBA |
| target_ent | edict_t | TBA |
| speed | float | TBA |
| accel | float | TBA |
| decel | float | TBA |
| movedir | vec3_t | TBA |
| pos1 | vec3_t | TBA |
| pos2 | vec3_t | TBA |
| velocity | vec3_t | TBA |
| avelocity | vec3_t | TBA |
| mass | int | TBA |
| air_finished | float | TBA |
| gravity | float | per-ent gravity - "use for lowgrav artifact, flares" |
| goalentity | edict_t | TBA |
| movetarget | edict_t | TBA |
| yaw_speed | float | TBA |
| ideal_yaw | float | TBA |
| nextthink | float | TBA |
| prethink | void | TBA |
| think | void | TBA |
| blocked | void | TBA |
| touch | void | TBA |
| use | void | TBA |
| pain | void | TBA |
| die | void | TBA |
| touch_debounce_time | float | TBA |
| pain_debounce_time | float | TBA |
| damage_debounce_time | float | TBA |
| fly_sound_debounce_time | float | TBA |
| last_move_time | float | TBA |
| health | int | Self-explanatory. |
| max_health | int | Maximum health limit allowed for this ent. |
| gib_health | int | When reaching below this number, the ent gibs. |
| deadflag | int | TBA |
| show_hostile | qboolean | TBA |
| powerarmor_time | float | TBA |
| map | char | TBA |
| viewheight | int | "height above origin where eyesight is determined"
| takedamage | int | TBA |
| dmg | int | TBA |
| radius_dmg | int | TBA |
| sounds | int | TBA |
| count | int | TBA |
| chain | edict_t | TBA |
| enemy | edict_t | TBA |
| oldenemy | edict_t | TBA |
| activator | edict_t | TBA |
| groundentity | edict_t | TBA |
| count | int | TBA |
| teamchain | edict_t | TBA |
| teammaster | edict_t | TBA |
| mynoise | edict_t | TBA |
| mynoise2 | edict_t | TBA |
| noise_index | int | TBA |
| noise_index2 | int | TBA |
| volume | float | TBA |
| attenuation | float | TBA |
| wait | float | TBA |
| delay | float | TBA |
| random | float | TBA |
| teleport_time | float | TBA |
| watertype | int | TBA |
| waterlevel | int | TBA |
| move_origin | vec3_t | TBA |
| move_angles | vec3_t | TBA |
| light_level | int | TBA |
| style | int | TBA |
| item | gitem_t | TBA |
| moveinfo | moveinfo_t | TBA |
| monsterinfo | monsterinfo_t | TBA |

### gclient_s

| Internal name | Type | Description |
| --- | --- | --- |
| ps | player_state_t | TBA |
| ping | int | TBA |
| pers | client_persistant_t | TBA |
| resp | client_respawn_t | TBA |
| old_pmove | pmove_state_t | TBA |
| showscores | qboolean | TBA | 
| showinventory | qboolean | TBA | 
| showhelp | qboolean | TBA | 
| showhelpicon | qboolean | TBA | 
| ammo_index | int | TBA |
| buttons | int | TBA |
| old_buttons | int | TBA |
| latched_buttons | int | TBA |
| weapon_thunk | qboolean | TBA |
| newweapon | gitem_t | TBA |
| damage_armor | int | damage absorbed by armor |
| damage_parmor | int | damage absorbed by power armor |
| damage_blood | int | damage taken out of health |
| damage_knockback | int | impact damage |
| damage_from | vec3_t | origin for vector calculation |
| killer_yaw | float | when dead, look at killer |
| weaponstate | weaponstate_t | TBA |
| kick_angles | vec3_t | TBA |
| kick_origin | vec3_t | TBA |
| v_dmg_roll | float | damage kicks |
| v_dmg_pitch | float | damage kicks |
| v_dmg_time | float | damage kicks |
| fall_time | float | for view drop on fall |
| fall_value | float | for view drop on fall |
| damage_alpha | float | TBA |
| bonus_alpha | float | TBA |
| damage_blend | vec3_t | TBA |
| v_angle | vec3_t | aiming direction |
| bobtime | float | so off-ground doesn't change it |
| oldviewangles | vec3_t | TBA |
| oldvelocity | vec3_t | TBA |
| next_drown_time | float | TBA |
| old_waterlevel | int | TBA |
| breather_sound | int | TBA |
| machinegun_shots | int | "for weapon raising" |
| anim_end | int | TBA |
| anim_priority | int | TBA |
| anim_duck | qboolean | TBA |
| anim_run | qboolean | TBA |
| quad_framenum | float | TBA |
| invincible_framenum | float | TBA |
| breather_framenum | float | TBA |
| enviro_framenum | float | TBA |
| grenade_blew_up | qboolean | TBA |
| grenade_time | float | TBA |
| silencer_shots | int | TBA |
| weapon_sound | int | TBA |
| pickup_msg_time | float | TBA |
| flood_locktill | float | locked from talking |
| flood_when[10] | float | when messages were said |
| flood_whenhead | int | head pointer for when said |
| respawn_time | float | can respawn when time > this |
| chase_target | edict_t | player we are chasing |
| qboolean | update_chase | "need to update chase info?" |

### client_persistant_t

| Internal name | Type | Description |
| --- | --- | --- |
| userinfo | char | TBA |
| netname | char | TBA |
| hand | int | Whether the client is playing left, right, or center handed. |
| connected | qboolean | Whether the client is connected to the game or not |
| health | int | Client's health level. |
| max_health | int | Client's maximum health level. |
| savedFlags | int | Flags that are saved across levels. |
| selected_item | int | TBA |
| inventory[MAX_ITEMS] | int | MAX_ITEMS is equal to 256 |
| max_bullets | int | Self-explanatory |
| max_shells | int | Self-explanatory |
| max_rockets | int | Self-explanatory |
| max_grenades | int | Self-explanatory |
| max_cells | int | Self-explanatory |
| max_slugs | int | Self-explanatory |
| weapon | gitem_t | Current weapon |
| lastweapon | gitem_t | Previously carried weapon |
| power_cubes | int | Amount of power cubes carried |
| score | int | for calculating total unit score in coop games |
| game_helpchanged | int | TBA |
| helpchanged | int | TBA |
| spectator | qboolean | Whether or not the client is a spectator |

### client_respawn_t

| Internal name | Type | Description |
| --- | --- | --- |
| coop_respawn | client_persistant_t | What to set client->pers to on a respawn |
| enterframe | int | The level.framenum that the client joined the game. Only really used for scoreboards and playerlists. |
| score | int | Amount of frags per game. |
| vec3_t | cmd_angles | angles sent over in the last command |
| spectator | qboolean | Whether or not the client is a spectator |

### Edict flags

#### State flags

| Internal name | Description |
| --- | --- |
| **FL_FLY** | |
| **FL_SWIM** | |
| **FL_IMMUNE_LASER** | |
| **FL_INWATER** | |
| **FL_GODMODE** | |
| **FL_NOTARGET** | |
| **FL_IMMUNE_SLIME** | |
| **FL_IMMUNE_LAVA** | |
| **FL_PARTIALGROUND** | |
| **FL_WATERJUMP** | |
| **FL_TEAMSLAVE** | |
| **FL_NO_KNOCKBACK** | |
| **FL_POWER_ARMOR** | |
| **FL_RESPAWN** | |
#### Spawnflags
| Internal name | Description |
| --- | --- |
| **SPAWNFLAG_NOT_EASY** | do not spawn in Easy skill |
| **SPAWNFLAG_NOT_MEDIUM** | do not spawn in Medium skill |
| **SPAWNFLAG_NOT_HARD** | do not spawn in Hard/Nightmare skill |
| **SPAWNFLAG_NOT_DEATHMATCH** | do not spawn in Deathmatch games |
| **SPAWNFLAG_NOT_COOP** | do not spawn in Coop games (?) |