

# CooldownCondition - An object



Checks if the time since the get last effect triggered is after the cooldown



## Properties



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### cooldown - Optional [Expression](Expression)



The cooldown time that is used in seconds



Defaults to 10

