# Metal Arms Gamedata Parameters

**Database Revision:** 2026-01-04 22:05:27

## Statistics

| Item | Count | Labeled % |
|------|------|-----------|
| Groups | 7 | 100.000% |
| Classes | 46 | 97.826% |
| Parameters | 647 | 15.920% |

## Key

| Field | Meaning |
|------|---------|
| Status | Optional = not required. Required = must exist. Obsolete = deprecated or unused. |
| Parameter Name | The gamedata key name. |
| Type | Expected data type. |
| Description | What the parameter does. |

## Groups

### Entity

Parameters inherited by all entities.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | Type | String |  |
| Optional | Include | String | Append the gamedata parameters from the specified CSV file to this entity. |
| Optional | Name | String | Unique identifier for this entity to be referenced by other entities, scripting, etc. |
| Optional | AttachBone | String | Parents entity with the name of another entity's bone |
| Optional | InWorld | Boolean | Makes an entity invisible and intangible. Useful if you want to spawn entity with a script |
| Optional | HealthContainer | Integer | Max number of life batteries for this entity. ( e.g., 2 = two batteries ). |
| Optional | Health | Float | The number of fully filled life batteries for this entity, with fractions giving partial batteries ( e.g., 1.5 = one and a half batteries ) |
| Optional | DamageProfile | String |  |
| Optional | ArmorModifier | Integer |  |
| Optional | ArmorProfile | String | Uses an entry in armor.csv as armor. Use nohitpoint if entity recieves no damage |
| Obsolete | ArmorBullet | Integer | Replaced with ArmorProfile |
| Obsolete | ArmorFlame | Integer | Replaced with ArmorProfile |
| Obsolete | ArmorExplosion | Integer | Replaced with ArmorProfile |
| Optional | Attach | String | Parents entity with another entity so they move together |
| Optional | Goodie | String | Item in bag, first two digits are amount of item and must be the same |
| Obsolete | GoodieBag | String | Replaced with Goodie |
| Obsolete | Collectable | String | Replaced with Goodie |
| Optional | Tripper | Boolean | TRUE if this entity can activate tripwire triggers. |
| Optional | TripwireArm | Boolean |  |
| Optional | Targetable | Boolean |  |
| Obsolete | IsTargetable | Boolean | Replaced with Targetable |
| Optional | Sound_Ambient_Tag | String | Sound Wav name or sfb tag to play |
| Optional | Sound_Ambient_Volume | Float | Sound volume |
| Optional | Sound_Ambient_Radius | Integer | The distance from this entity the sound will linearly falloff from in audibility, |
| Optional | Sound_Ambient_Off | Boolean | Whether the sound should start off |
| Optional | ProjReact | String | Default | Ricochet | DeathToAll | Sticky | HurtMe | Shield |
| Optional | Actionable | Boolean |  |

### Bot

Parameters inherited by all bots

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | TalkData | String | Name of the BTA ( Bot Talk Action ) .csv to load and play for this bot instance. |
| Optional | TalkInst_HighPri | Boolean | TRUE if this bot instance is allowed to interrupt an in progress BTA ( Bot Talk Action ) with it's own. |
| Optional | TalkInst_GiveChip | Boolean | TRUE if this bot instance will give the player a chip when finished with it's BTA. ( Bot Talk Action ) |
| Optional | TalkInst_TriggerEventStart | Boolean | TRUE if this bot instance will trigger a script event when starting it's BTA. ( Bot Talk Action ) |
| Optional | TalkInst_TriggerEventEnd | Boolean | TRUE if this bot instance will trigger a script event when finished it's BTA. ( Bot Talk Action ) |
| Optional | DataPort | String | Set the state of the dataport used by the control tether for this bot instance. ( None, Close, Closed, Open, Opened ) |
| Optional | PossessDist | Float | Set the distance this bot instance is allowed to walk from it's posession point before being forcefully ejected. ( 100.0 ( Min Distance ) - 100000.0 (Max Distance ) ) |
| Optional | DisguiseTIme | Float | Set the time it takes for this bot instance to be discovered as posessed and be attacked. ( 0.0 ( Immediate ) - 100000.0 ( Never ) ) |
| Optional | MeshVersion | Integer | Set the index for a replacement .ape mesh to use for this bot instance. Replacement meshes are hardcoded by bot. ( Corrosive, Glitch and Grunt Only ) |
| Optional | MeshReplace | String | Set the name of the replacement .ape model to load for this bot instance. Bones must match. ( Glitch, Grunt, Krunk, Miner, Mortar, Mozer, Slosh, zombiebot king Only ) |
| Optional | Sleeping | Boolean | TRUE if this bot instance should not notice the player until alerted by noise or attacked. |
| Optional | PowerDownUntilPosessed | Boolean | TRUE if this bot instance should be turned off until posessed or recruited. |
| Optional | RunMultiplier | Float | The maximum running speed for this bot instance ( 1.0 ( Walking ) - 100.0 ( Full Sprint ) ) |
| Optional | NPCWeapon0 | String | Set the primary weapon this bot should use ( HAND,  LASER, SPEW, FLAMER, BLASTER, ROCKET, RIVET ) ( Miner and Grunt Only ) |
| Optional | NPCWeapon1 | String | Set the secondary weapon this bot should use ( HAND, GRENADE ) ( Grunt only ) |
| Optional | KeepLimb | String | Set the following limbs to never dislodge or break ( Head | Torso | Arms | Legs | | Wings | RL | Light | Misc | All ) ( TODO: Bot Limb Table ) |
| Optional | SpotLightOn | Boolean | TRUE if this bot instance should enable it's light to illuminate the environment. |
| Optional | DisableVelocityImpulses | String |  |
| Optional | CanBeRecruited | Boolean | TRUE if this bot instance can be converted to the player's team by the recruiter grenade. A recruiter grenade symbol will appear above this bot's head for indication. |
| Optional | Babble | Boolean | TRUE if this bot instance should pitch shift and distort it's voice when speaking. |
| Optional | CanBeRecruitedWithoutDataport | Boolean | TRUE if this bot instance can be recruited by a recruiter grenade without needing a dataport opened. |
| Optional | NoEmp | Boolean | TRUE if this bot instance should not be affected by emp grenades |

### Physics

Parameters related to the Verlet Integration Physics Implementation. Sourced from the 2001 paper Advanced Character Physics by Thomas Jakobsen.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | Physics | Boolean | TRUE if this entity should enable all the bones tagged for verlet integration physics simulation for it's corresponding .ape mesh |
| Optional | PhysFreeze | Boolean | TRUE if this entity starts with no active physics. Can be unfrozen to enable physics via scripting |
| Optional | PhysFreezeWhenStill | Boolean | TRUE if this entity should freeze itself once it becomes motionless and stops moving |
| Optional | PhysDieWhenCollide | Boolean | TRUE if this entity should Auto-die when the Verlet object passes through a surface |
| Optional | PhysMass | Float | Resistance of change for this entity. The higher this value, the harder and more force required to move this object. |
| Optional | PhysDampening | Float | ( 0.0 - 1.0 ) Set the intensity for this entity to gradually come to rest when under physics to move, the higher the value the more relaxed the motion. |
| Optional | PhysPrimeSecs | Integer | Number of seconds ( 0 - 60 ) specifying delay  this entity enables physics after they have been enabled. |
| Optional | PhysGravity | Integer | Gravity of the object, negative values |
| Optional | PhysDim | String | Physics diminishment. Higher number reduces physics on x, y, or z |
| Optional | PhysAnchorEnable | String | PhysAnchorEnable tackname, on/off - TRUE if setting the corresponding tack for this entity to simulate physics. |
| Optional | PhysAnchorNone | String | PhysAnchorNone tackname - Set the name of the coresponding tack for this entity to not be anchored. |
| Optional | PhysAnchorToInitialPos | String | PhysAnchorToInitialPos tackname - Set the anchor point to the tack position making this tack static ( ??? VERIFY THIS ) |
| Optional | PhysAnchorToAnotherTack | String | PhysAnchorToAnotherTack tackname, anchorentityname, anchortackname - ... |
| Optional | PhysAnchorToStaticEntity | String | PhysAnchorToStaticEntity tackname, anchorentityname - ... |
| Optional | PhysAnchorToDynamicEntity | String | PhysAnchorToDynamicEntity tackname, anchorentityname - ... |
| Optional | PhysAnchorRange | String | PhysAnchorRange tackname, mindist, maxdist - Distance between tack and anchor point in meters |
| Optional | PhysAnchorDraw | String | PhysAnchorDraw tackname, wire_style_code - Draw a wire connecting tack to the anchor point. Style value sets the color of the wire. 1=Grey, 2=Black, 3=Red, 4=Violet, 5=Green, 6=Brown, 7=Orange, 8=Tan |
| Optional | PhysAnchorSlice | String | PhysAnchorSlice tackname, on/off - Allow this anchor point to be severed from the tack. |
| Optional | PhysAnchorHealth | String | PhysAnchorHealth tackname, health - Amount of damage ( 0 - 100000 ) this anchor can sustain before breaking connection with it's tack. |
| Optional | PhysAnchorArmorProfile | String | The name of a corresponding entry from armor.csv controlling the intensity of damage taken from an attacking type. ( Projectiles, Explosives, Fire, etc. ) |
| Optional | PhysAnchorExplosionProfile | String | The name of a corresponding entry from explsn_grps.csv controlling ( when this anchor is destroyed ??? VERIFY THIS ) |
| Optional | PhysCollSurf | String | List of Verlet Collision Surfaces this entity can collide with, not setting this will cause the entity to collide with nothing, falling through the ground. |

### AI

Parameters related to controlling bot behavior.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | AI_JOB | String | Set the initial action this AI entity will follow ( WAIT, WANDER, PATROL ) |
| Optional | AI_AGGRESSION | Integer | Higher values cause this bot to fire more shots and search longer when losing line of sight with target. |
| Optional | AI_COURAGE | Integer | Setting to higher numbers will cause this bot entity to behave more agressively and more likely to kamikazee vs fleeing when at low health. |
| Optional | AI_INTELLIGENCE | Integer | If set to 100, Titans will aim their rockets at the feet of targets instead of the chest. setting to 100 along with courage and agression for zombiebots will make them deform at spawn point if lost track of target. |
| Optional | AI_BASESPEED | Float |  |
| Optional | AI_TORSOALIGNMENTSPEEDCONSTRAINT | Float |  |
| Optional | AI_TORSOALIGNMENTVELCONSTRAINT | Float |  |
| Optional | AI_TORSOALIGNMENTCONSTRAINTIGNORABLE | Boolean |  |
| Obsolete | AI_GREETINGLEVEL | Integer | Greeting code was removed. |
| Optional | AI_FOLLOWLEADER | Boolean |  |
| Optional | AI_LOD_OVERRIDE_ALWAYS | Boolean |  |
| Obsolete | AI_LOD_OVERRIDE_WHEN_CONVENIENT | Boolean | Game code never sets when it would be convenient to override making this useless. |
| Optional | AI_BRAINTYPE | String |  |
| Optional | AI_MOVERTYPE | String |  |
| Optional | AI_RACE | String | Set the faction this ai entity belongs to determing who it will fight against, ally with and be neutral towards. ( MIL, DROID, ZOMBIE, AMBIENT ) ( Obsolete Good, Evil ) |
| Optional | AI_JUMPDIST | Float | Override this bot's maximum vert 2 vert jump distance |
| Optional | AI_HEARINGSCALE | Float |  |
| Optional | AI_EYE_SCAN_DIST | Float |  |
| Optional | AI_BONUS_EYE_SCAN_DIST_FOR_PLAYERS | Float |  |
| Optional | AI_EYECOSHALFFOV | Float |  |
| Optional | AI_HEARINGSCALE_ALERT | Float |  |
| Optional | AI_EYE_SCAN_DIST_ALERT | Float |  |
| Optional | AI_BONUS_EYE_SCAN_DIST_FOR_PLAYERS_ALERT | Float |  |
| Optional | AI_EYECOSHALFFOV_ALERT | Float |  |
| Optional | AI_IGNOREPLAYERODDS_AT_SCANDIST | Float |  |
| Optional | AI_INNER_RADIUS_FOR_IGNOREPLAYERODDS | Float |  |
| Optional | AI_ODDSOF_IGNORING_NEARBY_GRENADES | Float |  |
| Optional | AI_ODDSOF_IGNORING_BOTFOOD_SOUNDS | Float |  |
| Optional | AI_ATTACK_NOTIFY_RADIUS | Float |  |
| Optional | AI_WAITLOOKAT | Boolean |  |
| Optional | AI_WAITLOOKAROUNDODDS | Float |  |
| Optional | AI_WANDERRADIUS | Float |  |
| Obsolete | AI_WANDERSTAYINROOM | Boolean | Does not work because game code always returns room ID 0. |
| Optional | AI_WANDERSPEEDMIN | Float |  |
| Optional | AI_WANDERSPEEDMAX | Float |  |
| Obsolete | AI_WANDERSOCIABLE | Integer | Parameter exists but does nothing. |
| Optional | AI_WANDERCURIOSITY | Integer |  |
| Optional | AI_WANDERPOINTS | Integer |  |
| Optional | AI_PATROLPATH | String |  |
| Optional | AI_PATROLDIR | String |  |
| Optional | AI_PATROLSPEED | Float |  |
| Optional | AI_WEAPON1TIMEDBURSTS | Boolean |  |
| Optional | AI_WEAPON1BURSTDELAY_MIN | Float |  |
| Optional | AI_WEAPON1BURSTDELAY_BONUS | Float |  |
| Optional | AI_WEAPON1BURSTCOUNT_MIN | Integer |  |
| Optional | AI_WEAPON1BURSTCOUNT_BONUS | Integer |  |
| Optional | AI_WEAPON1FIREDELAY_MIN | Float |  |
| Optional | AI_WEAPON1FIREDELAY_BONUS | Float |  |
| Optional | AI_WEAPON1BURST_MIN | Integer |  |
| Optional | AI_WEAPON1BURST_BONUS | Integer |  |
| Optional | AI_WEAPON1ACCURACY | Float |  |
| Optional | AI_WEAPON2TIMEDBURSTS | Boolean |  |
| Optional | AI_WEAPON2BURSTDELAY_MIN | Float |  |
| Optional | AI_WEAPON2BURSTDELAY_BONUS | Float |  |
| Optional | AI_WEAPON2BURSTCOUNT_MIN | Integer |  |
| Optional | AI_WEAPON2BURSTCOUNT_BONUS | Integer |  |
| Optional | AI_WEAPON2FIREDELAY_MIN | Float |  |
| Optional | AI_WEAPON2FIREDELAY_BONUS | Float |  |
| Optional | AI_WEAPON2BURST_MIN | Integer |  |
| Optional | AI_WEAPON2BURST_BONUS | Integer |  |
| Optional | AI_WEAPON2ACCURACY | Float |  |
| Optional | AI_NUMGRENADESATSTART | Integer |  |
| Optional | AI_GRENADE_USE | Boolean |  |
| Optional | AI_GRENADE_USE_ODDS | Float |  |
| Optional | AI_PREFERSTOPANDSHOOT | Boolean | TRUE for while in combat this entity will come to a complete stop before firing at it's target. |
| Optional | AI_ATTACKRULESET | String | The combat strategy to use when fighting against another combatant. ( GENERIC0, GENERIC1, NPC, TITAN0, PRED0, PROBE0, RAT0, ELITEGUARD0, ZOMBIE0, CORROSIVE0, ZOMBIEBOSS0, JUMPER0, JUMPER1, SCIENTIST0, NONE ) |
| Obsolete | AI_ALTATTACKRULESET | String | Not implemented. |
| Obsolete | AI_ALTATTACKRULESETODDS | Integer | Not implemented. |
| Optional | AI_ATTACKSPEEDMIN | Integer | Minimum Percentage speed ( 0 - 100 ) This entity is allowed to run at while in combat. |
| Optional | AI_ATTACKSPEEDMAX | Integer | Maximum Percentage speed ( 0 - 100 ) This entity is allowed to run at while in combat. |
| Optional | AI_ATTACKMELEERAD | Float |  |
| Optional | AI_STAYPUTDIST | Integer | While in combat, AI will stay in position as long as this set distance is greater than it's current distance  to it's target. |
| Optional | AI_ATTACKMAXDISTFROMORIGIN | Float |  |
| Optional | AI_STARTLEMIN | Float |  |
| Optional | AI_STARTLEMAX | Float |  |
| Optional | AI_ATTACKWHO | String | Specify the targets this bot entity will fight against. ( ENEMY | NEUTRAL | FRIENDLY ) ( PLAYERS | NPC ) ( TODO: How does this work? ) |
| Optional | AI_USEVEHICLERADIUS | Float | When the bot decides to query for a vehicle the radius it should search for an unoperated vehicle starting from it's position. |
| Optional | AI_USEVEHICLEWHEN | String | Specify when this AI will attempt to use vehicles ( NONE, AUTO, INIT ) |
| Optional | AI_USEVEHICLETYPE | String | Specify the types of vehicles this bot entity is allowed to use ( "NONE | PILL | LOADER | SENTINEL | RAT | RATGUN ) |
| Optional | AI_NEVERUNARMED | Boolean | Set the bot flag BRAINFLAG_NEVER_UNARMED. ( TODO: How does this affect bot behavior? ) |
| Optional | AI_WAKEUP_MIN_RAD | Float |  |
| Optional | AI_COMM_GROUP | String | TEST ME! - Set a group this entity is apart of that will notify the each other when one enters combat. |
| Optional | AI_BUDDY_CTRL | String |  |

### Spawn System

Parameters related to how bots spawn

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | SS_NET_NAME | String |  |
| Optional | SS_NET_ONTIME_MIN | Float |  |
| Optional | SS_NET_ONTIME_MAX | Float |  |
| Optional | SS_NET_BOTTYPE | String |  |
| Optional | SS_NET_NUMTOSPAWN_LIFE | Integer |  |
| Optional | SS_NET_CTRL | String |  |
| Optional | SS_NET_NUMLIVING_LIMIT_0 | Integer |  |
| Optional | SS_NET_BURSTDELAY_0 | Float |  |
| Optional | SS_NET_SPAWNDELAY_0 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_0 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_BONUS_0 | Integer |  |
| Optional | SS_NET_BURSTDELAY_BONUS_0 | Float |  |
| Optional | SS_NET_SPAWNDELAY_BONUS_0 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_BONUS_0 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_1 | Integer |  |
| Optional | SS_NET_BURSTDELAY_1 | Float |  |
| Optional | SS_NET_SPAWNDELAY_1 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_1 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_BONUS_1 | Integer |  |
| Optional | SS_NET_BURSTDELAY_BONUS_1 | Float |  |
| Optional | SS_NET_SPAWNDELAY_BONUS_1 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_BONUS_1 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_2 | Integer |  |
| Optional | SS_NET_BURSTDELAY_2 | Float |  |
| Optional | SS_NET_SPAWNDELAY_2 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_2 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_BONUS_2 | Integer |  |
| Optional | SS_NET_BURSTDELAY_BONUS_2 | Float |  |
| Optional | SS_NET_SPAWNDELAY_BONUS_2 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_BONUS_2 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_3 | Integer |  |
| Optional | SS_NET_BURSTDELAY_3 | Float |  |
| Optional | SS_NET_SPAWNDELAY_3 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_3 | Integer |  |
| Optional | SS_NET_NUMLIVING_LIMIT_BONUS_3 | Integer |  |
| Optional | SS_NET_BURSTDELAY_BONUS_3 | Float |  |
| Optional | SS_NET_SPAWNDELAY_BONUS_3 | Float |  |
| Optional | SS_NET_SPAWNSPERBURST_BONUS_3 | Integer |  |
| Optional | SS_NET_BOT_WANDER_DIST | Float |  |
| Optional | SS_NET_BOT_ATTACK_DIST | Float |  |
| Optional | SS_NET_BOT_SPEED | Float |  |
| Optional | SS_NET_HIDDEN_PT_SPLINE | String |  |
| Optional | SS_NET_VISIBLE_PT_SPLINE | String |  |
| Optional | SS_NET_DOORWAY_PT_SPLINE | String |  |
| Optional | SS_NET_PREPLACED_PT_SPLINE | String |  |
| Optional | SS_NET_DEFCONTRIPWIRE | String |  |
| Optional | SS_NET_SWARMEROBSTACLE | String |  |
| Optional | SS_NET_SWARMEROBSTACLE_CTRL | String |  |
| Optional | SS_NET_SWARMEROBSTACLE_RADIUS | Float |  |
| Optional | SS_NET_ENTIYSPAWNER | String |  |
| Optional | SS_ENTITYSPAWNER_CTRL | String |  |
| Optional | SS_ENTITYSPAWNER_NUM | Integer |  |
| Optional | SS_DEFCONTRIPWIRE_CTRL | String |  |
| Optional | SS_DEFCONTRIPWIRE_DEFCON | Integer |  |

### Alarm System

Parameters related to the alarm and dispenser system.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | XA_ISALARM | Boolean |  |
| Optional | XA_ALARM_NOTIFY_RAD | Float |  |
| Optional | XA_ALARMNETNAME | String |  |
| Optional | XA_ISALARMSWITCH | Boolean |  |
| Optional | XA_ISALARMDOOR | Boolean |  |
| Optional | XA_ALARMNET_CTRL | String |  |
| Optional | XA_ALARMDOOR_CTRL | String |  |
| Optional | XA_ALARMNET_ONTIME_MIN | Float |  |
| Optional | XA_ALARMNET_ONTIME_MAX | Float |  |
| Optional | XA_ALARMNET_TOTALBOTSTOAUTOSPAWN | Integer |  |
| Optional | XA_SWITCH_PRESSTIME | Float |  |
| Obsolete | XA_ISAUTOBOT_SPAWN_PTS | String | Replaced with XA_ISHIDDEN_SPAWN_PTS. |
| Optional | XA_ISHIDDEN_SPAWN_PTS | Boolean |  |
| Optional | XA_ISVISIBLE_SPAWN_PTS | Boolean |  |
| Optional | XA_ISDOORWAY_SPAWN_PTS | Boolean |  |
| Optional | XA_ALARMNET_MAX_LIVING_AUTOBOTS | Integer |  |
| Optional | XA_ALARMNET_BOT_GROUP | Integer |  |
| Optional | XA_SPAWN_DELAY_MIN | Float |  |
| Optional | XA_SPAWN_DELAY_MAX | Float |  |
| Optional | XA_ALARMNET_MAX_NUM_TURNONS | Integer |  |
| Optional | XA_ISDISPENSER | Boolean |  |
| Optional | XA_DISPENSER_BOT1NAME | String | Entity name of a bot this dispenser will spawn. |
| Optional | XA_DISPENSER_BOT2NAME | String | Entity name of a bot this dispenser will spawn. |
| Optional | XA_DISPENSER_BOT3NAME | String | Entity name of a bot this dispenser will spawn. |
| Optional | XA_DISPENSER_BOT4NAME | String | Entity name of a bot this dispenser will spawn. |
| Optional | XA_DISPENSER_WAIT_FOR_BOT_DEATH | Boolean |  |
| Optional | XA_DISPENSER_RANDOMIZE_BOTS | Boolean |  |
| Optional | XA_DISPENSER_BOTS_PER_SESSION | Integer |  |
| Optional | XA_DISPENSER_SECS_BETWEEN_SPAWNS | Float |  |
| Optional | XA_DISPENSER_SECS_BETWEEN_SESSIONS | Float |  |
| Optional | XA_DISPENSER_FX_MESH_NAME | String |  |
| Optional | XA_DISPENSER_MIN_FX_SCALE | Float |  |
| Optional | XA_DISPENSER_MAX_FX_SCALE | Float |  |
| Optional | XA_DISPENSER_SECS_TO_MAX_SCALE | Float |  |
| Optional | XA_DISPENSER_SECS_BACK_TO_MIN_SCALE | Float |  |
| Optional | XA_DISPENSER_DROP_PARTS_BONENAME | String |  |
| Optional | XA_DISPENSER_BOT_POSITION_BONENAME | String |  |
| Optional | XA_DISPENSER_SECS_TO_DROP_PARTS | Float |  |
| Optional | XA_DISPENSER_UNIT_PART_OVERLAP | Float |  |
| Optional | XA_DISPENSER_ARM_ANIMATION_FILENAME | String |  |
| Optional | XA_DISPENSER_SPARK_NAME | String |  |
| Optional | XA_DISPENSER_SMOKE_NAME | String |  |
| Optional | XA_DISPENSER_LEFT_ARM_BONENAME | String |  |
| Optional | XA_DISPENSER_RIGHT_ARM_BONENAME | String |  |
| Optional | XA_DISPENSER_SECS_BEFORE_FIRST_HAND_CONTACT | Float |  |
| Optional | XA_DISPENSER_SECS_OF_ARM_STOW | Float |  |
| Optional | XA_DISPENSER_BEAM_BONENAME | String |  |
| Optional | XA_DISPENSER_SPARKLE_FX_NAME | String |  |
| Optional | XA_DISPENSER_SPARKLE_FX_INTENSITY | Float |  |
| Optional | XA_DISPENSER_SOUND_BANK | String |  |
| Optional | XA_DISPENSER_ARMS_SOUND_GROUP_NAME | String |  |
| Optional | XA_DISPENSER_BEAMS_SOUND_GROUP_NAME | String |  |
| Optional | XA_DISPENSER_PARTS_SOUND_GROUP_NAME | String |  |
| Optional | XA_DISPENSER_BELL_DING | Boolean |  |
| Optional | XA_DISPENSER_ONLY_SPECIFIED_BOTS | Boolean |  |

### Vehicle

Parameters inherited by all vehicles

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | No_Player_Drive | Boolean |  |
| Optional | No_Entity_Drive | Boolean |  |
| Optional | DetPackOnly | Boolean |  |
| Optional | DriverExit | Boolean |  |
| Optional | GunnerExit | Boolean |  |

## Classes

### Point

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### Spline

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### Sphere

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### Line

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### Box

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | PhysSurf | String |  |
| Optional | PhysSurfFriction | Float |  |
| Optional | PhysSurfPlaneDist | Float |  |
| Optional | PhysSurfDynamic | Boolean |  |
| Optional | PhysSurfPreserveVelocity | Boolean |  |

### Cylinder

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### MeshEntity

Not a selectable type.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | Mesh | String |  |
| Optional | MeshSeq | String |  |
| Optional | Anim | String |  |
| Optional | AnimSeq | String |  |
| Optional | StartMesh | String |  |
| Optional | MeshFlip | String |  |
| Optional | MeshFlipDir | String |  |
| Optional | AnimFlip | String |  |
| Optional | AnimSpeed | String |  |
| Optional | Animate | String |  |
| Optional | CullDist | String |  |
| Optional | NoAnimLOD | String |  |
| Optional | PosterX | String |  |
| Optional | PosterY | String |  |
| Optional | PosterZ | String |  |
| Optional | Coll | String |  |
| Optional | Light | String |  |
| Optional | mesh_always_work | String |  |
| Optional | VehicleCollOnly | String |  |
| Optional | AIAvoid | String |  |
| Optional | TranslatorBone | String |  |
| Optional | UpdateBoundingSphere | String |  |
| Optional | LoaderPickup | String |  |

### SiteWeapon

Sentry Turret that fires from a fixed location. Some variations can act autonomously and/or be mounted by bots.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | weapontype | String |  |
| Optional | SpotLight | String |  |
| Optional | SpotLightRange | String |  |
| Optional | MaximumPitch | String |  |
| Optional | MinimumPitch | String |  |
| Optional | MaximumYaw | String |  |
| Optional | MinimumYaw | String |  |
| Optional | PatrolPitch | String |  |
| Optional | PatrolMinYaw | String |  |
| Optional | PatrolMaxYaw | String |  |
| Optional | VisionCosHalfFOV | String |  |
| Optional | VisionDistance | String |  |
| Optional | RadarDistance | String |  |
| Optional | TargetingYawSin | String |  |
| Optional | SpewFireYawSin | String |  |
| Optional | RocketFireYawSin | String |  |
| Optional | AttackDelayTime | String |  |
| Optional | StrafingTime | String |  |
| Optional | SearchingTime | String |  |
| Optional | DefendingTime | String |  |

### BotAAGun

Giant mounted turret that provides outputs massive firepower.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | AAGun_Full360 | Boolean |  |
| Optional | AAGun_MaxHeading | Float |  |
| Optional | AAGun_MaxPitch | Float |  |
| Optional | AAGun_Morter | Boolean |  |
| Optional | AAGun_PitchPerSec | Float |  |
| Optional | AAGun_HeadingPerSec | Float |  |

### BotCorrosive

Leader of the Mil Army. A giant robot that attacks with his fists and mounted missles.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | BotTossSpawnPtName | String |  |
| Optional | BotTossAlarmName | String |  |

### BotEliteGuard

Melee Mil combatant, armed with a lethal staff, excellent in close quarter combat.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotGrunt

Common Mil Combatant, jack of all trades master of none. Varis from fierce combatants to spineless cowards.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Obsolete | GruntWeapon | String | Predecessor to the "NPCWeapon0" gamedata. |
| Optional | ANIM_REP | String |  |
| Optional | dropweapon | Boolean | TRUE if this grunt should spawn its current primary weapon as a pickup when killed. |
| Optional | Vlax | Boolean | TRUE if the color for this bot instance should be set to purple. |

### BotGlitch

Amnesiac Hero of the Droid Army. A walking arsenal of weapons and tide turner in any battlefield.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotJumper

Agile Mil Combatant, Able to traverse any terrain with ease with the ability to attack from afar or close the distance with sharp blades.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotBlink

Standard Droid Combatant, weak individually but strong in numbers.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Obsolete | Weapon | String | Predecessor to the "NPCWeapon0" gamedata. |
| Optional | StoredWeapon | String | Assign an additional weapon to this miner's backpack. AI will never use this weapon without code edits. (HAND, LASER, SPEW, FLAMER, BLASTER, RIVET, ROCKET ) |
| Optional | ANIM_REP | String |  |

### BotMortar

Artiliary Mil Combatant, stays in place and fires powerful arcing shots.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | entityrange | Float |  |

### BotMozer

Colossus Droid Combatant, can attack from afar with a rivet gun or get up close and personal with a lethal girder.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotKrunk

Mechanic Droid Combatant, armed with a control tether and EMP greandes to take out mils from the inside.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotPred

Heavy Flying Mil Combatant, equiped with a quad laser to reign annihilation from above

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | MaxAltitude | Float |  |
| Optional | PredSpeed | Float |  |

### BotProbe

Aerial Mil Combatant that attacks with razor sharp tendrils

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotScientist

Mil Researcher, only cares about science, neutral until provoked

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | SCI_FRIENDS_IN_NEED_SCAN_DIST | Integer | ( Default: 50 ) Setting to 0 will make this scientist not heal buddies, setting to higher than 1 will. Despite the name this does not influence scan distance, only whether this bot heals or not. |

### BotScout

Surveillance Mil Combatant, patrols an area until it finds a target upon which it will locate the nearest alarm then kamakaze.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotSlosh

Flame Droid Combatant, equiped with a powerful flame thrower and magma bombs for incendiary based damage.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotSnarq

Mini Aerial Mil Combatant, small variant of the Predator equiped with twin lasers

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotSwarmer

Small spider like entity, latches onto bots and deals contact damage

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### BotTitan

Heavy Mil Combatant. One of the most dangerous bots equiped with dual chainguns and a rocket launcher for mass destruction.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | SpotLight | Boolean | Set this titan instance to create and attach the spotlight mesh. |
| Optional | Shield | Boolean |  |

### BotZombie

Reanimated remains of a former bot, attacks with vicious melee attacks and is capable of surviving a fatal strike for a second life.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | ZombieStartFormed | Boolean |  |

### BotZombieBoss

The Zombiebot King, attacks with a giant flail to crush bots.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### VehicleLoader

A hover vehicle that flies very fast and can pick up small entities.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | Gun | Boolean |  |

### VehicleRat

A fast driving vehicle equiped with a turret.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | DroidRatMesh | Boolean |  |
| Optional | RatDeathFlip | Boolean |  |
| Optional | AIStayBehind | Boolean |  |
| Required | AIStayBeside | Boolean |  |
| Optional | ZobbyDriving | Boolean |  |

### VehicleTank

Slow moving vehicle equiped with a cannon.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|

### Goodie

Entity that can be picked up by the player.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | goodietype | String |  |
| Obsolete | goodieduration | Float | Leftover from an older system. |
| Obsolete | mesh | String | Leftover from an older system. |
| Optional | scale | Float |  |
| Optional | spawntime | Float |  |
| Optional | ammo | Integer |  |
| Optional | gametype | String |  |
| Optional | batterynum | Integer |  |

### Destruct

Referred to internally as Boomer

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | Explosion | String |  |
| Optional | Damage | Float |  |
| Optional | DamageOnly | Boolean |  |
| Optional | SoundBoom | String |  |
| Optional | SoundAlive | String |  |
| Optional | SoundDead | String |  |
| Optional | Particle1 | String |  |
| Optional | Particle2 | String |  |
| Optional | Particle3 | String |  |
| Optional | Particle4 | String |  |
| Optional | DetPackOnly | Boolean |  |
| Optional | VehicleCOllide | Boolean |  |
| Optional | VehicleSlowdown | Boolean |  |
| Optional | ZombieBossBallOnly | Boolean |  |
| Optional | DeadMeshTexFlipID | Integer |  |

### Door

Entity that can function as a door or a lift.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | door1move | String |  |
| Optional | door2move | String |  |
| Optional | movetime1 | String |  |
| Optional | movetime2 | String |  |
| Optional | anim | String |  |
| Optional | meshg | String |  |
| Optional | useaccel | String |  |
| Optional | aiaccess | String |  |
| Optional | playeraccess | String |  |
| Optional | pathtype1 | String |  |
| Optional | pathdata1 | String |  |
| Optional | pathtype2 | String |  |
| Optional | pathdata2 | String |  |
| Optional | eventopen | String |  |
| Optional | eventclose | String |  |
| Optional | behavtype | String |  |
| Optional | behavetype | String |  |
| Optional | displace | String |  |
| Optional | rotatey | String |  |
| Optional | rotatez | String |  |
| Optional | activeradius | String |  |
| Optional | activeradius2 | String |  |
| Optional | startlocked | String |  |
| Optional | aiswitch | String |  |
| Optional | aiswitch1 | String |  |
| Optional | aiswitch2 | String |  |
| Optional | autoclose | String |  |
| Optional | autoclosedelay | String |  |
| Optional | autoopenfront | String |  |
| Optional | autoopenback | String |  |
| Optional | disablecall0 | String |  |
| Optional | disablecall1 | String |  |
| Optional | startopen | String |  |
| Optional | noliftblockchecking | String |  |
| Optional | isportal | String |  |
| Optional | open_start | String |  |
| Optional | lift_start | String |  |
| Optional | open_stop | String |  |
| Optional | lift_stop | String |  |
| Optional | open_close | String |  |
| Optional | open_loop | String |  |
| Optional | lift_loop | String |  |
| Optional | close_start | String |  |
| Optional | close_stop | String |  |
| Optional | close_loop | String |  |

### Lift

Entity that can function as a door or a lift.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | door1move | String |  |
| Optional | door2move | String |  |
| Optional | movetime1 | String |  |
| Optional | movetime2 | String |  |
| Optional | anim | String |  |
| Optional | meshg | String |  |
| Optional | useaccel | String |  |
| Optional | aiaccess | String |  |
| Optional | playeraccess | String |  |
| Optional | pathtype1 | String |  |
| Optional | pathdata1 | String |  |
| Optional | pathtype2 | String |  |
| Optional | pathdata2 | String |  |
| Optional | eventopen | String |  |
| Optional | eventclose | String |  |
| Optional | behavtype | String |  |
| Optional | behavetype | String |  |
| Optional | displace | String |  |
| Optional | rotatey | String |  |
| Optional | rotatez | String |  |
| Optional | activeradius | String |  |
| Optional | activeradius2 | String |  |
| Optional | startlocked | String |  |
| Optional | aiswitch | String |  |
| Optional | aiswitch1 | String |  |
| Optional | aiswitch2 | String |  |
| Optional | autoclose | String |  |
| Optional | autoclosedelay | String |  |
| Optional | autoopenfront | String |  |
| Optional | autoopenback | String |  |
| Optional | disablecall0 | String |  |
| Optional | disablecall1 | String |  |
| Optional | startopen | String |  |
| Optional | noliftblockchecking | String |  |
| Optional | isportal | String |  |
| Optional | open_start | String |  |
| Optional | lift_start | String |  |
| Optional | open_stop | String |  |
| Optional | lift_stop | String |  |
| Optional | open_close | String |  |
| Optional | open_loop | String |  |
| Optional | lift_loop | String |  |
| Optional | close_start | String |  |
| Optional | close_stop | String |  |
| Optional | close_loop | String |  |

### Console

Entity that allows a bot to control another.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | StickMesh | String |  |
| Optional | ConsoleMesh | String |  |
| Optional | EnemyName | String |  |
| Optional | SocketName | String |  |
| Optional | SocketCount | Integer |  |
| Optional | InsertedChipCount | Integer |  |
| Optional | ChipScale | Float |  |
| Optional | Dispenser | String |  |
| Optional | UseOnce | Boolean |  |

### Debris

Variation of particle effects that are physics simulated against the world geometry.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | DebrisGroupSmall | String |  |
| Optional | DebrisGroupMedium | String |  |
| Optional | DebrisGroupLarge | String |  |
| Optional | DebrisCountPerShake | Integer |  |
| Optional | DebrisDuration | Float |  |
| Optional | DebrisShakesPerSec | Float |  |
| Optional | DebrisFadeSecs | Float |  |
| Optional | DebrisSpeed | Float |  |
| Optional | DebrisDirSpread | Float |  |
| Optional | DebrisScaleMult | Float |  |
| Optional | DebrisGravityMult | Float |  |
| Optional | DebrisRotSpeedMult | Float |  |
| Optional | DebrisAutoShakeSecs | Float |  |
| Optional | DebrisRumbleShake | Boolean |  |
| Optional | DebrisSound | String |  |
| Optional | DebrisSoundVolume | Float |  |
| Optional | DebrisSoundRadius | Float |  |
| Optional | DebrisSoundPitch | Float |  |
| Optional | DebrisSoundAtten | Float |  |
| Optional | DebrisPlayImpactSound | Boolean |  |
| Optional | DebrisPlayFlamingSound | Boolean |  |

### DetPackDrop

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | activate_sound | String |  |
| Optional | master | String |  |
| Optional | explosion | String |  |
| Optional | countdown_time | Float |  |
| Optional | alpha_freq | Float |  |
| Optional | alpha_min | Float |  |
| Optional | alpha_max | Float |  |
| Optional | faster_beep | Boolean |  |

### Jumppad

An .ape mesh instance that when touched will launch a bot towards a target entity.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | target | String |  |
| Optional | sound | String |  |
| Optional | hangtime | Float |  |
| Optional | slowdown | Float |  |
| Optional | effect | String |  |

### LiquidMesh

Procedurally generated waterfall mesh.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | LiqType | String |  |
| Optional | ColorRed | Float |  |
| Optional | ColorGreen | Float |  |
| Optional | ColorBlue | Float |  |
| Optional | Opacity | Float |  |
| Optional | Tile | Float |  |
| Optional | Curvature | Float |  |
| Optional | Texture1 | String |  |
| Optional | Texture2 | String |  |

### LiquidVolume

A box volume of water with a liquid surface on the top face.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | LiqType | String |  |
| Optional | ColorRed | Float |  |
| Optional | ColorGreen | Float |  |
| Optional | ColorBlue | Float |  |
| Optional | Fog | Float |  |
| Optional | DropFreq | Float |  |
| Optional | CullDist | Float |  |
| Optional | Opacity | Float |  |
| Optional | Tile | Float |  |
| Optional | BumpTile | Float |  |
| Optional | GlowScale | Float |  |
| Optional | CurrentX | Float |  |
| Optional | CurrentY | Float |  |
| Optional | Texture1 | String |  |
| Optional | Texture2 | String |  |
| Optional | Particle | String |  |
| Optional | PartImpact | String |  |
| Optional | PartExplode | String |  |
| Optional | DamageIntensity | Float |  |
| Optional | EnableSplashes | Boolean |  |
| Optional | EnableRender | Boolean |  |

### Particle

A .fpr particle instance for adding additional animated flares to levels.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | PartDef | String | Name of the .fpr file to use for this particle entity. |
| Optional | Intensity | String |  |
| Optional | DelaySpawn | String |  |
| Optional | BurstSound | String |  |
| Optional | CanChangeVolumes | String |  |
| Obsolete | CanEliminateOnLesserSystems | Boolean | Likely to be used for PS2 but never implemented. |

### Switch

An Actionable entity that can trigger an event in the world.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | doorname | String |  |
| Optional | dooraction | String |  |
| Optional | triggerevent | String |  |
| Optional | reqchip | Integer |  |
| Optional | useby | String |  |

### GoodieProps

Effectively deprecated but leaving here to remember to test if we can trigger a response from any of these properties.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Obsolete | gp_dispersion | Float |  |
| Obsolete | gp_speed1 | Float |  |
| Obsolete | gp_speed2 | Float |  |

### Tripwire

A Box Volume that triggers an event when an entity steps inside.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | TripwireEvent | String |  |
| Optional | TripwireFilterEntityName | String |  |
| Optional | TripwireWho | String |  |
| Optional | TripwireBuild | String |  |
| Optional | TripwireIsAIZone | String |  |
| Optional | aizone_behavior | String |  |
| Optional | aizone_param1min | String |  |
| Optional | aizone_param1max | String |  |
| Optional | aizone_param2 | String |  |
| Optional | aizone_paramname | String |  |
| Optional | aizone_paramtime | String |  |
| Optional | DoorToOpen | String |  |
| Optional | TriggerMode | String |  |
| Optional | TripwireDamageBuild | String |  |
| Optional | TripwireDamageEnable | String |  |
| Optional | TripwireDamageNormIntensity | String |  |
| Optional | TripwireKillMode | String |  |
| Optional | TripwireSpawnDeathEffects | String |  |

### Zipline

A wire that certain bots and hang onto to slide from one end to the other.

| Status | Parameter Name | Type | Description |
|-------|----------------|------|-------------|
| Optional | Give | String |  |
| Optional | Friction | Float |  |
| Optional | Accel | Float |  |
| Optional | Visible | Boolean |  |
| Optional | Opaque | Boolean |  |
| Optional | Texture | String |  |
| Optional | TextureRepeat | Float |  |
| Optional | ColorBias | Float |  |
| Optional | Particle | String |  |

