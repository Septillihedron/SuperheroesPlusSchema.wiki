

# MetadataEffect - An object



Modifies a user defined variable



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



### variable - Required string



The name of the variable

