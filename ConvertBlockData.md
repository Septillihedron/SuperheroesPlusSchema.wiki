

# ConvertBlockData - An object



Adds the ability to convert a block when right clicking a block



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



### inputBlocks - Optional Array of [Material](Material)



The list of blocks that can be converted



Defaults to []



### outputBlock - Optional [Material](Material)



The result of the conversion



Defaults to GOLD_BLOCK

