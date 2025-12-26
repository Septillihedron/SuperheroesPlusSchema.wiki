

# SlamData - An object



Allows the player to jump high up in the air and do a slam, damaging entities near the impact
Triggered with punch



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



### hand - Optional [ItemStack](ItemStack)



The item that has to be in hand to perform this skill



Defaults to AIR



### airCooldown - Optional number



Cooldown from the start of the slam



Defaults to 1



### foodCost - Optional integer



How much food points/hunger this takes



Defaults to 0



### minimumFood - Optional integer



The minimum food points needed to perform this skill



Defaults to 0



### radius - Optional number



The horizontal radius where entities inside the radius will be damaged



Defaults to 5



### damage - Optional number



The amount of damage this skill will do



Defaults to 0



### item - Optional [ItemStack](ItemStack)



The item that has to be in hand to perform this skill



Defaults to AIR



### diameterRadius - Optional number



The horizontal radius where entities inside the radius will be damaged



Defaults to 5

