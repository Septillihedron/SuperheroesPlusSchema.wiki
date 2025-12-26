

# ItemStackWrapperEffect - An object



Acts like a trigger. 
Triggers for the item in the slot. 
The item will be set to the item in the slot



## Properties



### conditions - Optional [ConditionList](ConditionList)



The list of conditions



Defaults to {}



### effects - Optional [EffectList](EffectList)



The list of effects



Defaults to {}



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### slot - Optional [InventorySlot](InventorySlot)



The slot of the item



Defaults to HAND



### equipmentSlot - Optional [InventorySlot](InventorySlot)



The slot of the item



Defaults to HAND

