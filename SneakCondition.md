

# SneakCondition - An object



Checks if the player or entity is shifting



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



### sneak - Optional boolean



If true, checks if the entity is shifting. If false, it checks the opposite



Defaults to true

