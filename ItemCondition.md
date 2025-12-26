

# ItemCondition - An object



Checks the item or the item in the declared slot against the declared item



## Properties



### mode - Required enum



#### Allowed values

* ALL
* ITEM
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](EffectList)



A list of effects that will run if this condition is false



### itemComparison - Required [ItemComparisonData](ItemComparisonData)



The item to check against



### slot - Optional [InventorySlot](InventorySlot)



The slot to check



Defaults to HAND



### item - Required [ItemComparisonData](ItemComparisonData)



The item to check against

