

# NPCCondition - An object



Checks if the user or target entity is an npc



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



### npc - Optional boolean



If true, checks if the entity is an npc. If false, it checks the opposite



Defaults to true



### isNPC - Optional boolean



If true, checks if the entity is an npc. If false, it checks the opposite



Defaults to true

