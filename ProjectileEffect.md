

# ProjectileEffect - An object



Shoots an entity from the user. 
Mode `SELF`: Shoots in the direction that the user is looking. 
Mode `OTHER`: Shoots at the target entity. 
Mode `LOCATION`: Shoots at the location



## Properties



### mode - Required enum



#### Allowed values

* ALL
* LOCATION
* OTHER
* SELF


The mode of operation



Defaults to SELF



### projectile - Optional [EntityData](EntityData)



The entity to shoot



Defaults to { type: \"SNOWBALL\"}



### velocity - Optional number



The shooting velocity



Defaults to 1.0

