

# Effect - A union of types with a differentiator



Differentiator: type



## Possible Types

| type | Description | Subtype |
| - | - | - |
| ACTIONBAR | Sends an action bar to the user or target entity | [ActionBarEffect](Effect/ActionBarEffect) |
| AOE | Acts like a trigger. \nTriggers for every entity in the range. \nThe target entity will be set to the entity this trigger triggers for | [AOE](Effect/AOE) |
| ARROW | Shoot an arrow to the location of the target entity | [ArrowEffect](Effect/ArrowEffect) |
| ATTRIBUTE | Modifies an attribute owned by the user or target entity | [AttributeEffect](Effect/AttributeEffect) |
| BLOCKENTITY | Change the block at target entity for a duration of time, then change it back. Same as WEB | [BlockEntityEffect](Effect/BlockEntityEffect) |
| BONEMEAL | Applies bonemeal to the location or location of the user or target entity | [BonemealEffect](Effect/BonemealEffect) |
| CANCEL | Cancels the event that triggered this effect | [CancelEffect](Effect/CancelEffect) |
| CHANGEHERO |  | [ChangeHeroEffect](Effect/ChangeHeroEffect) |
| COMMAND | Excecutes a list of commands | [CommandEffect](Effect/CommandEffect) |
| DAMAGE | Damages the user or the target entity | [DamageEffect](Effect/DamageEffect) |
| DISGUISE |  | [DisguiseEffect](Effect/DisguiseEffect) |
| FIRE | Sets the user or target entity on fire. Same as FIRE | [IgniteEffect](Effect/IgniteEffect) |
| FLING | Modifies the velocity of the user or target entity. Same as FLING | [VelocityEffect](Effect/VelocityEffect) |
| FLY | Sets the ability for the creative flight. Alias for FLYING \n\nModes: \nSELF: For the user;\nOTHER: For the target entity. | [FlyEffect](Effect/FlyEffect) |
| FLYING | Sets the ability for the creative flight. Alias for FLYING \n\nModes: \nSELF: For the user;\nOTHER: For the target entity. | [FlyEffect](Effect/FlyEffect) |
| FREEZE | Modifies the user or target entity freezing ticks (ie. powdered snow effect) | [FreezeEffect](Effect/FreezeEffect) |
| FURNACEBURNTIME | Modifies a furnace's burn time | [FurnaceBurnTimeEffect](Effect/FurnaceBurnTimeEffect) |
| GIVEITEM | Gives the user or target entity an item | [GiveItemEffect](Effect/GiveItemEffect) |
| GLIDING | Sets the gliding mode of the user or target entity (works even if an Elytra is not equipped) | [GlidingEffect](Effect/GlidingEffect) |
| HEALTH | Modifies the health of the user or target entity. Also rounds down to the nearest hitpoint/half a heart | [HealthEffect](Effect/HealthEffect) |
| HUNGER | Modifies the hunger value of the user or target entity | [HungerEffect](Effect/HungerEffect) |
| IGNITE | Sets the user or target entity on fire. Same as FIRE | [IgniteEffect](Effect/IgniteEffect) |
| ITEMAMOUNT | Modifies the item amount | [ItemAmountEffect](Effect/ItemAmountEffect) |
| ITEMMATERIAL | Changes the item type in a slot | [ItemMaterialEffect](Effect/ItemMaterialEffect) |
| ITEMSTACK | Acts like a trigger. \nTriggers for the item in the slot. \nThe item will be set to the item in the slot | [ItemStackWrapperEffect](Effect/ItemStackWrapperEffect) |
| KNOCKBACK | Applies a velocity to the target entity in the direction that the user is looking as the direction | [KnockbackEffect](Effect/KnockbackEffect) |
| LAUNCH | Launches an entity. \nMode `OTHER`: Launched in the direction of the target entity. \nMode `SELF`: Launched in the direction the user is facing | [LaunchEffect](Effect/LaunchEffect) |
| LIGHTNING | Summons lightning on the user or target entity. | [LightningEffect](Effect/LightningEffect) |
| LOCATIONCUBE | Acts like a trigger. \nTriggers for every location in the cube around the user or target entity. \nThe location will be set as the location the trigger triggers for | [LocationCubeEffect](Effect/LocationCubeEffect) |
| LOCATIONOFFSET | Acts like a trigger. \nTriggers the location of the user or target entity after being offseted. \nThe location will be set as the location the trigger triggers for | [LocationOffsetEffect](Effect/LocationOffsetEffect) |
| LOSETARGET | Make the user lose interest in the current target | [LoseTargetEffect](Effect/LoseTargetEffect) |
| LUNGE | Applies an acceleration to the user or the target entity based on the direction the entity is looking | [LungeEffect](Effect/LungeEffect) |
| MESSAGE | Sends a chat message to the user or target player | [MessageEffect](Effect/MessageEffect) |
| METADATA | Modifies a user defined variable | [MetadataEffect](Effect/MetadataEffect) |
| MODIFY | Modifies a variable, either user defined or not | [ModifyEffect](Effect/ModifyEffect) |
| NEAREST | Acts like a trigger. \nTriggers for the nearest entity in the radius. \nThe target entity will be set as the nearest entity | [NearestEffect](Effect/NearestEffect) |
| PARTICLE | Spawns particles | [ParticleEffect](Effect/ParticleEffect) |
| PICKUP | Pick up the target entity and places it on the user's head | [Pickup](Effect/Pickup) |
| PLACEBLOCK | Replaces a block at the location for an amount of time. Retains the original block data | [PlaceBlockEffect](Effect/PlaceBlockEffect) |
| PLAYTRACK |  | [PlayTrackEffect](Effect/PlayTrackEffect) |
| POTION | Applies the potion effect to the user or target entity | [Potion](Effect/Potion) |
| PROJECTILE | Shoots an entity from the user. \nMode `SELF`: Shoots in the direction that the user is looking. \nMode `OTHER`: Shoots at the target entity. \nMode `LOCATION`: Shoots at the location | [ProjectileEffect](Effect/ProjectileEffect) |
| RANDOMTELEPORT | Teleports the user or target entity a random distance | [RandomTeleportEffect](Effect/RandomTeleportEffect) |
| RAYTRACE | Acts like a trigger. \nSends out a raytrace that collides with entities or blocks in the direction that the user or target entity is looking. \nThe target entity will be set as the collided entity. \nThe location will be set as the location of the collided block | [RaytraceEffect](Effect/RaytraceEffect) |
| REMOVEENTITY | Removes the user or target entity | [RemoveEntityEffect](Effect/RemoveEntityEffect) |
| REMOVEPOTION | Removes potion effects from the user or target entity | [RemovePotionEffect](Effect/RemovePotionEffect) |
| REPULSE | Repulse the target entity | [RepulseEffect](Effect/RepulseEffect) |
| RESIZE | Resizes the user or target entity (for slimes, magma cubes, and phantoms) | [ResizeEffect](Effect/ResizeEffect) |
| SCRAMBLEINVENTORY | Scrambles the inventory of the user or target entity | [ScrambleInventoryEffect](Effect/ScrambleInventoryEffect) |
| SHOOTER | Acts like a trigger. \nTriggers for the target entity. \nThe new target entity will be set as the source of the projectile if the old target entity is a projectile, otherwise the target entity will remain the same | [ShooterEffect](Effect/ShooterEffect) |
| SMITE | Summons lightning on the user or target entity. | [LightningEffect](Effect/LightningEffect) |
| SOUND | Plays a sound at the location or at the location of the user or target entity | [SoundEffect](Effect/SoundEffect) |
| SPAWNENTITY | Spawns an entity at the location or the location of the user or target entity | [SpawnEffect](Effect/SpawnEffect) |
| SWAP | Swaps the position of the user and target entity | [SwapEffect](Effect/SwapEffect) |
| SWITCHEROO | Acts like a trigger. \nThe target entity will be set as the original user.\n the user will be set as the original target entity | [SwitcherooWrapperEffect](Effect/SwitcherooWrapperEffect) |
| TARGET | If the user is a mob, sets the target of the user to the target entity | [TargetEntityEffect](Effect/TargetEntityEffect) |
| TELEPORT | Teleports the user to the location or the location of the target entity | [TeleportEffect](Effect/TeleportEffect) |
| TIMER | Acts like a trigger. \nTriggers for a number of times with a period and initial delay. \nTarget items will be forwarded | [TimerEffect](Effect/TimerEffect) |
| VEINMINER | Breaks surrounding blocks around a location recursively | [VeinMinerEffect](Effect/VeinMinerEffect) |
| VELOCITY | Modifies the velocity of the user or target entity. Same as FLING | [VelocityEffect](Effect/VelocityEffect) |
| WAIT | Acts like a trigger. \nWaits a duration of time before it triggers | [WaitEffect](Effect/WaitEffect) |
| WEB | Change the block at target entity for a duration of time, then change it back. Same as WEB | [BlockEntityEffect](Effect/BlockEntityEffect) |
| WRAPPER | Acts like a trigger | [WrapperEffect](Effect/WrapperEffect) |
