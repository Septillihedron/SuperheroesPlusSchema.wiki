

# GunData - An object



Shoots the gun in the direction that the user is looking at when the user right clicks if the user holds the gun item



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



### damage - Optional number



The damage that will be dealt by the bullet



Defaults to 5.0



### maxDistance - Optional number



The max distance the bullet can travel



Defaults to 64



### bulletSize - Optional number



The size of the bullet



Defaults to 1.0



### item - Optional [ItemComparisonData](ItemComparisonData)



The item that will be used as the gun



Defaults to {}



### shootSound - Optional [SoundData](SoundData)



The sound that will be played when the gun shoots



### trailParticle - Optional [ParticleData](ParticleData)



The particle that will be used for the trail



### hitParticle - Optional [ParticleData](ParticleData)



The particle that will be spawned at the hit location

