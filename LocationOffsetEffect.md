

# LocationOffsetEffect - An object



Acts like a trigger. 
Triggers the location of the user or target entity after being offseted. 
The location will be set as the location the trigger triggers for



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



### offset - Optional [Vector](Vector)



The offset from the original location



Defaults to { x: 0, y: 0, z: 0 }

