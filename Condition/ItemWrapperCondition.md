

# ItemWrapperCondition - An object



## Properties



### conditions - Optional [ConditionList](Other-Types/ConditionList)



The conditions to check



Defaults to {}



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### slot - Optional [InventorySlot](Other-Types/InventorySlot)



The slot for the item



Defaults to HAND

