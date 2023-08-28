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