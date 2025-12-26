

# CreeperData - An object



Creates an explosion when the user sneaks on the ground until the explosion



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



### fuse - Optional [Duration](Duration)



The time to wait until the explosion in seconds (1 is 20 ticks)



Defaults to 2.0



### creeperPower - Optional number



The power of the explosion



Defaults to 1



### upwardsVelocity - Optional number



The upwards velocity to apply to the user



Defaults to 2.5



### slowfallDuration - Optional [Duration](Duration)



The duration of the slowfall potion in seconds (1 is 20 ticks)



Defaults to 7.0



### creeper_power - Optional number



The power of the explosion



Defaults to 1



### upwards_velocity - Optional number



The upwards velocity to apply to the user



Defaults to 2.5



### slowfall_duration - Optional [Duration](Duration)



The duration of the slowfall potion in seconds (1 is 20 ticks)



Defaults to 7.0

