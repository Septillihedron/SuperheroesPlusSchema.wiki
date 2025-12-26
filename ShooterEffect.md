

# ShooterEffect - An object



Acts like a trigger. 
Triggers for the target entity. 
The new target entity will be set as the source of the projectile if the old target entity is a projectile, otherwise the target entity will remain the same



## Properties



### conditions - Optional [ConditionList](ConditionList)



The list of conditions



Defaults to {}



### effects - Optional [EffectList](EffectList)



The list of effects



Defaults to {}



### mode - Required enum



#### Allowed values

* ALL
* OTHER


The mode of operation



Defaults to OTHER



### onlyProjectiles - Optional boolean



If true, only triggers if the original target entity is a projectile. If false, keep the target entity the same



Defaults to true

