

# SpeedCondition - An object



Checks whether the speed of the user or target entity is in the range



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



### speedRange - Optional [RangeData](RangeData)



The speed range to check againts



### speed - Optional [RangeData](RangeData)



The speed range to check againts

