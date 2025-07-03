

# CooldownCondition - An object



## Properties



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### cooldown - Optional [Expression](Other-Types/Expression)



The cooldown time that is used in seconds



Defaults to 10

