

# TeleportData - An object



Teleports the player in the direction that they are looking at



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



### actions - Optional Array of [Action](Action)



undocumented# # The set of actions that trigger this skill



### distance - Optional integer



The max distance to teleport



Defaults to 30



### yAxisMultiplier - Optional number



Defaults to 1



### teleportCause - Optional [PlayerTeleportEvent.TeleportCause](PlayerTeleportEvent.TeleportCause)



The cause of this teleport will be set to this value



Defaults to ENDER_PEARL



### particle - Optional [ParticleData](ParticleData)



The particles to add after teleportation



### teleportItem - Optional [ItemComparisonData](ItemComparisonData)



undocumented# # The item that has to be in hand to teleport



### action - Optional Array of [Action](Action)



undocumented# # The set of actions that trigger this skill

