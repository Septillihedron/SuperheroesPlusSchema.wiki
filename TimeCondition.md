

# TimeCondition - An object



Checks the relative in-game time (time of day) of the world that the player is in against the range. Measured in milli-hours or hours*1000



## Properties



### mode - Required enum



#### Allowed values

* ALL
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### time - Optional [RangeData](RangeData)



A range for time



Defaults to -Infinity - Infinity

