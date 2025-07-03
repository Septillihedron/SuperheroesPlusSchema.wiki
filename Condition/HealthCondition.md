

# HealthCondition - An object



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



### healthPercentage - Optional [RangeData](Other-Types/RangeData)



The health percentage range to check againts



Defaults to -Infinity - Infinity

