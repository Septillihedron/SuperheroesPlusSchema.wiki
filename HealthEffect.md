

# HealthEffect - An object



Modifies the health of the user or target entity. Also rounds down to the nearest hitpoint/half a heart



Defaults to {}



## Properties



### operation - Optional [ModifyEffect.Operation](ModifyEffect.Operation)



The operation to do



Defaults to SET



### value - Optional [Expression](Expression)



The number on the right side of the operation



Defaults to 1



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF

