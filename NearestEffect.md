

# NearestEffect - An object



Acts like a trigger. 
Triggers for the nearest entity in the radius. 
The target entity will be set as the nearest entity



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



### radius - Optional number



The maximum distance to the entity



Defaults to 5

