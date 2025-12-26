

# ConsumeSkillData - An object



Gives the player a potion effect and food points/hunger when the player eats a certain item



## Properties



### type - Required [PotionEffectType](PotionEffectType)



TODO



### duration - Optional number



TODO



Defaults to 5



### potency - Optional integer



TODO



Defaults to 0



### ambient - Optional boolean



TODO



Defaults to true



### hasParticles - Optional boolean



TODO



Defaults to true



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



### material - Optional [Material](Material)



The item that can be consumed



Defaults to DIRT



### hunger - Optional integer



The food points/hunger that the player will get after easting



Defaults to 0

