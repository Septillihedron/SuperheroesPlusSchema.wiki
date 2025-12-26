

# HeightCondition - An object



Checks if the user or target entity y coordinate is in the range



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



### height - Optional [RangeData](RangeData)



The range in blocks



Defaults to -Infinity - Infinity

