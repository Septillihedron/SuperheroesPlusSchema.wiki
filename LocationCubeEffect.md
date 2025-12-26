

# LocationCubeEffect - An object



Acts like a trigger. 
Triggers for every location in the cube around the user or target entity. 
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



### verticalRadius - Optional integer



Distance from the center to the vertical size of the cube



Defaults to 0



### horizontalRadius - Optional integer



Distance from the center to the horizontal size of the cube



Defaults to 0



### offset - Optional [Vector](Vector)



The offset from the original location



Defaults to { x: 0, y: 0, z: 0 }

