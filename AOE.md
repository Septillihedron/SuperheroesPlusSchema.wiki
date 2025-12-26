

# AOE - An object



Acts like a trigger. 
Triggers for every entity in the range. 
The target entity will be set to the entity this trigger triggers for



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
* LOCATION
* OTHER
* SELF


The mode of operation



Defaults to SELF



### radius - Optional [Expression](Expression)



Half the side length of the box



Defaults to 5

