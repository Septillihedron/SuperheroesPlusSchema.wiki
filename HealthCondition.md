

# HealthCondition - An object



Checks if the hp percentage of the user or target entity is in the range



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



### healthPercentage - Optional [RangeData](RangeData)



The health percentage range to check againts



Defaults to -Infinity - Infinity

