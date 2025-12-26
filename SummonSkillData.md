

# SummonSkillData - An object



On punch with an empty hand, summons an entity where the player is looking



## Properties



### conditions - Optional [ConditionListWrapper](ConditionListWrapper)



The conditions to check before running the skill. Requires SkillsLibrary



Defaults to {}



### skill - Optional string



The type of skill



### respectProtectionPlugins - Optional boolean



Whether to respect protection plugins



Defaults to true



### respect_protection_plugins - Optional boolean



Whether to respect protection plugins



Defaults to true



### range - Optional integer



The max distance in blocks the entity will be summoned
If the player is looking at something out of range, it will summon this many blocks away



Defaults to 10



### repel - Optional boolean



Whether to repel the player when summoning



Defaults to false



### mustSneak - Optional boolean



Whether the player must be sneaking



Defaults to true



### entity - Optional [EntityType](EntityType)



The entity to spawn



Defaults to LIGHTNING_BOLT



### action - Optional Array of [Action](Action)



undocumented# # The actions that will trigger the summoning



### cooldown - Optional number



The cooldown in seconds



Defaults to 10.0



### cooldownMessage - Optional string



The cooldown message to the player when the cooldown isn't over yet

"<currentcooldown>" will be replaced with the current cooldown in seconds




Defaults to <white>Cooldown: <currentcooldown> seconds



### sneak - Optional boolean



Whether the player must be sneaking



Defaults to true



### mustsneak - Optional boolean



Whether the player must be sneaking



Defaults to true



### entityType - Optional [EntityType](EntityType)



The entity to spawn



Defaults to LIGHTNING_BOLT

