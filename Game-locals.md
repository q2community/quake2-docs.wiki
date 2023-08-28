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