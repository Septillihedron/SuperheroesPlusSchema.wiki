

# SizeCondition - An object



Checks if the size of the user or target entity is in the range (for slimes, magma cubes, and phantoms)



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



### size - Optional [RangeData](RangeData)



The range of sizes



Defaults to -Infinity - Infinity

