

# BiomeCondition - An object



Checks if the biome that the user, target entity, or location is in is one of the listed biomes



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



### biomes - Optional Array of [Biome](Biome)



The list of biomes



Defaults to []

