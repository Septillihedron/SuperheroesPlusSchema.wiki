

# EraserData - An object



Removes another player's power temporarily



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



### range - Optional number



The maximum distance to the target player to be erased



Defaults to 30



### removedMessage - Optional string



The message to send to the user and erased player when their powers are removed



Defaults to <player> has had their power erased temporarily!



### returnedMessage - Optional string



The message to send to the user and erased player when their powers are reinstated



Defaults to <player> has had their power reinstated!



### duration - Optional [Duration](Duration)



How long the powers are erased in seconds



Defaults to 7.5

