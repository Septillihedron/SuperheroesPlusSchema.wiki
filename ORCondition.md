

# ORCondition - An object



ORs all the conditions inside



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



### otherwise - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### conditions - Optional [ConditionList](ConditionList)



The conditions to OR

