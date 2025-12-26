

# ItemWrapperCondition - An object



Checks if all inside conditions are true. 
The item will be set as the item in the specified slot of the user or target entity



## Properties



### conditions - Optional [ConditionList](ConditionList)



The conditions to check



Defaults to {}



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



### slot - Optional [InventorySlot](InventorySlot)



The slot for the item



Defaults to HAND

