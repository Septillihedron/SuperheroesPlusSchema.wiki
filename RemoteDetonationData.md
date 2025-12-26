

# RemoteDetonationData - An object



Creates an explosion at the entity the user is looking at when the user sneaks



## Properties



### cooldown - Optional number



The cooldown in seconds



Defaults to 0



### cooldownMessage - Optional string



The message for when the cooldown is not over

"<currentcooldown>" will be replaced by the remaining cooldown in seconds



Defaults to You have <currentcooldown> seconds remaining before you can use the ability again!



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



### spawnsFire - Optional boolean



If true, explosion will spawn fire



Defaults to false



### breakBlocks - Optional boolean



If true, the explosion will break blocks



Defaults to true



### removeDetonatedEntity - Optional boolean



If true, the entity that was detonated will be removed



Defaults to true



### explosionStrength - Optional number



The strength of the explosion



Defaults to 1



### explodable - Optional Array of [EntityType](EntityType)



The types of entities that can be exploded



Defaults to []

