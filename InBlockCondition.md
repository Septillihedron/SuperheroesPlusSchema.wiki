

# InBlockCondition - An object



Checks if the user or target entity is in one of the listed blocks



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



### blocks - Optional Array of [Material](Material)



The list of blocks



Defaults to []

