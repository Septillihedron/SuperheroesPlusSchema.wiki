

# DistanceCondition - An object



Checks if the distance between the user and target entity is in the range



## Properties



### mode - Required enum



#### Allowed values

* ALL
* LOCATION
* OTHER


The mode of operation



Defaults to OTHER



### otherwise - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### distance - Optional [RangeData](RangeData)



The distance range in blocks



Defaults to -Infinity - Infinity

