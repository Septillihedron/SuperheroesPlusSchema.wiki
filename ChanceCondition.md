

# ChanceCondition - An object



A chance for this condition to be true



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



### chance - Optional [Expression](Expression)



The chance that is used



Defaults to 1.0

