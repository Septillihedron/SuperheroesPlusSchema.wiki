

# ThrowerData - An object



Throws an entity in the direction the player is looking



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



### ammoCost - Optional integer



How much ammo is consumed per throw



Defaults to 1



### ammo - Optional [ItemComparisonData](ItemComparisonData)



The item that is consumed as ammo per throw



Defaults to {}



### projectile - Optional [EntityType](EntityType)



The entity that is thrown



Defaults to SNOWBALL



### actions - Optional Array of [Action](Action)



undocumented# # The actions that trigger the throw



### canPickUp - Optional boolean



Whether the projectile can be picked up by the player. Only for arrows and tridents



Defaults to false



### velocity - Optional number



The speed of the projectile



Defaults to 1.4



### damage - Optional number



The damage of the projectile. Only for arrows and tridents



Defaults to 3



### item - Optional [ItemComparisonData](ItemComparisonData)



The item that is consumed as ammo per throw



Defaults to {}

