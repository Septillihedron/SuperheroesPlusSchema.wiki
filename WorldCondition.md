

# WorldCondition - An object



Checks if the world that the user, target entity, or location is in is one of the listed worlds



## Properties



### mode - Required enum



#### Allowed values

* ALL
* LOCATION
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### worlds - Optional Array of string



TODO



Defaults to []

