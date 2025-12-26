

# HotbarSlotCondition - An object



Checks if the held item/main hand in in a range of hotbar slots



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



### slot - Optional [RangeData](RangeData)



The range of slots it could be in

