

# LaunchEffect - An object



Launches an entity. 
Mode `OTHER`: Launched in the direction of the target entity. 
Mode `SELF`: Launched in the direction the user is facing



## Properties



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### entity - Optional [EntityData](EntityData)



The entity to launch



Defaults to { type: \"FIREBALL\"}



### velocity - Optional [Expression](Expression)



The speed to launch at



Defaults to 1.0

