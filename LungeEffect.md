

# LungeEffect - An object



Applies an acceleration to the user or the target entity based on the direction the entity is looking



## Properties



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### horizontalVelocity - Optional [Expression](Expression)



The scale to scale the horizontal components of the velocity vector



Defaults to 0



### verticalVelocity - Optional [Expression](Expression)



The scale to scale the vertical components of the velocity vector



Defaults to 0



### overwrite - Optional boolean



If true, sets the velocity vector. If false, adds to the velocity vector



Defaults to true

