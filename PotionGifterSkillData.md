

# PotionGifterSkillData - An object



Gives a potion effect to right clicked entities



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



### cooldown - Optional number



The cooldown in seconds



Defaults to 10



### receiverMessage - Optional string



The message for the receiving player

"<player>" will be replaced by the receiving player
"<gifter>" will be replaced by the gifter (this hero)




Defaults to <grey><i>You have received a potion effect.



### giverMessage - Optional string



The message for the gifter (this hero)

"<player>" will be replaced by the gifter




Defaults to <grey><i>You gave them a potion effect.



### cooldownMessage - Optional string



The message given to the gifter (this hero) when the cooldown is active

"<currentcooldown>" will be replaced with the current cooldown is seconds




Defaults to <grey><i>You have <currentcooldown> seconds left until it can be used again!

