

# ORCondition - An object



## Properties



### mode - Required enum



#### Allowed values

* ALL
* ITEM
* LOCATION
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### conditions - Optional [ConditionList](Other-Types/ConditionList)



The conditions to OR

