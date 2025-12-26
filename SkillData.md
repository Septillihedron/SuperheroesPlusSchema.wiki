

# SkillData - A union of types with a differentiator



Differentiator: skill



## Possible Types

| skill | Description | Subtype |
| - | - | - |
| ATTRIBUTE | Modifies an attribute owned by the user or target entity. Does not support conditions | [AttributeSkillData](AttributeSkillData) |
| AURA | Gives every entity in the radius a potion effect | [AuraData](AuraData) |
| BEASTCONTROL |  | [BeastControlData](BeastControlData) |
| BLOCK_SPELL | A spell that places a block | [PlaceBlockSpell](PlaceBlockSpell) |
| BLOCKDROPS | Changes the block drops of a block | [BlockDropsData](BlockDropsData) |
| BLOCKRAY | Changes the block the player is looking at | [BlockRayData](BlockRayData) |
| CLIMB | Lets the player climb walls | [ClimbData](ClimbData) |
| CONSUME | Gives the player a potion effect and food points/hunger when the player eats a certain item | [ConsumeSkillData](ConsumeSkillData) |
| CONVERTBLOCK | Adds the ability to convert a block when right clicking a block | [ConvertBlockData](ConvertBlockData) |
| CONVERTDROPS | Converts item drops from breaking blocks | [ConvertDropsData](ConvertDropsData) |
| CONVERTITEM | Converts the input item into the output item when the user picks up an item | [ConvertItemData](ConvertItemData) |
| CRAFTING | Enables the hero to use this recipe | [CraftingData](CraftingData) |
| CREEPER | Creates an explosion when the user sneaks on the ground until the explosion | [CreeperData](CreeperData) |
| CUSTOM |  | [CustomData](CustomData) |
| CUSTOM_SPELL |  | [CustomSpell](CustomSpell) |
| DAMAGEMODIFIER | Constrains damage, with optional easing out. 
Does not support conditions currently | [DamageModifierData](DamageModifierData) |
| DAMAGEPOTION | Gives the player a potion effect when damaged | [DamagePotionData](DamagePotionData) |
| DAMAGERESISTANCE | Multiplies damages taken, and optionally gives a potion effect | [DamageResistanceData](DamageResistanceData) |
| DECOY | Creates an armour stand in the place of the player when sneaking. The armour stand will be wearing a leather armour and a player head | [DecoyData](DecoyData) |
| EGGLAYER | Creates drops of a specific item | [EggLayerData](EggLayerData) |
| ERASER | Removes another player's power temporarily | [EraserData](EraserData) |
| EXPLOSION_SPELL | A spell that spawns tnt | [ExplosionSpell](ExplosionSpell) |
| FANGS_SPELL | A spell that spawns Evoker fangs | [FangsSpell](FangsSpell) |
| FLIGHT | Let's the hero use creative flight | [BlankData](BlankData) |
| GIVEITEM | Gives the user an item | [GiveItemData](GiveItemData) |
| GUN | Shoots the gun in the direction that the user is looking at when the user right clicks if the user holds the gun item | [GunData](GunData) |
| HEARTSTEAL | Gives max hearts on kill | [HeartStealData](HeartStealData) |
| INSTANTBREAK | Allows the player to break certain blocks instantly. This will use a custom tool with enchantments of the item in hand | [InstantBreakData](InstantBreakData) |
| KILLPOTION | Applies a potion effect everytime the hero kills an entity | [KillPotionData](KillPotionData) |
| LIFESTEAL | Gives a percentage of the damage dealt to an entity as health to the user, cannot exceed maximum hp | [LifestealData](LifestealData) |
| LIGHT | Applies a potion effect when the user is at a light level above 10 | [LightSkillData](LightSkillData) |
| LIGHTNING_SPELL | A spell that summons lightning where the player is looking | [LightningSpell](LightningSpell) |
| NOHUNGER | Makes the hero's hunger not go down after a certain level | [NoHungerData](NoHungerData) |
| OHKO | Kills entities in one hit | [OHKOData](OHKOData) |
| PHASE | Allows the player to phase through the ground | [PhaseData](PhaseData) |
| PICKPOCKET | Allows the hero to look at another player's inventory or drop a villager's inventory with right click | [PickpocketData](PickpocketData) |
| POTIONEFFECT | Applies a potion effect continuously to the hero | [PotionEffectSkillData](PotionEffectSkillData) |
| POTIONGIFTER | Gives a potion effect to right clicked entities | [PotionGifterSkillData](PotionGifterSkillData) |
| PROJECTILE_SPELL | A spell that launches an entity in the direction the player is looking | [LaunchProjectileSpell](LaunchProjectileSpell) |
| REMOTEDETONATION | Creates an explosion at the entity the user is looking at when the user sneaks | [RemoteDetonationData](RemoteDetonationData) |
| REPULSION | Repulses all nearby entities when the user sneaks | [RepulsionData](RepulsionData) |
| SHIELD | Sets the shields cooldown when the user take damage | [ShieldData](ShieldData) |
| SLAM | Allows the player to jump high up in the air and do a slam, damaging entities near the impact
Triggered with punch | [SlamData](SlamData) |
| SLIME | Let's the hero bounce around like a slime, also adds horizontal velocity in the direction the player is facing | [SlimeData](SlimeData) |
| SNEAK | Prevents being targeted by entities | [SneakData](SneakData) |
| SNEAKINGPOTION | Gives the hero a potion effect when sneaking | [SneakingPotionData](SneakingPotionData) |
| STRONGMAN | Allows the player to pick up entities with right click
and throw them in the direction that the player is looking by sneaking
This skill also prevents sitting in a vehicle
 | [StrongmanData](StrongmanData) |
| SUMMON | On punch with an empty hand, summons an entity where the player is looking | [SummonSkillData](SummonSkillData) |
| TELEPORT | Teleports the player in the direction that they are looking at | [TeleportData](TeleportData) |
| THROWER | Throws an entity in the direction the player is looking | [ThrowerData](ThrowerData) |
| TRANSMUTATION_SPELL | A spell that replaces blocks | [TransmutationSpell](TransmutationSpell) |
| WALKER | Places blocks below the player | [WalkerData](WalkerData) |
| WEATHERDAMAGE | Makes the player take damage every  when it's raining | [WeatherDamageData](WeatherDamageData) |
