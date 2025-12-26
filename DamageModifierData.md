

# DamageModifierData - An object



Constrains damage, with optional easing out. 
Does not support conditions currently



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



### entities - Optional Array of [EntityType](EntityType)



The list of entities that is/is not effected



Defaults to []



### causes - Optional Array of [EntityDamageEvent.DamageCause](EntityDamageEvent.DamageCause)



The list of damage causes that is/is not effected



Defaults to []



### whitelist - Optional boolean



Whether to use the `causes` and `entities` list as whitelist



Defaults to false



### expectedMaxDamage - Optional number



The maximum damage used in the easing calculation



Defaults to 30



### maxDamage - Optional number



The maximum resulting damage (after calculation)



Defaults to 15



### minDamage - Optional number



The minimum damage (before calculation)



Defaults to 0



### priority - Optional integer



The priority of the skill. Only the highest priority between the skills of the two players will be applied



Defaults to 0



### incoming - Optional boolean



Whether to apply this for incoming damage



Defaults to false



### outgoing - Optional boolean



Whether to apply this for outgoing damage / attacks



Defaults to false



### eased - Optional boolean



Whether to ease out the damage quadratically



Defaults to false



### limitProjectiles - Optional boolean



Whether to also limit damage from projectiles



Defaults to true

