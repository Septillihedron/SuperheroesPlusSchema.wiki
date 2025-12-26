

# BlockEntityEffect - An object



Change the block at target entity for a duration of time, then change it back. Same as WEB



## Properties



### mode - Required enum



#### Allowed values

* ALL
* OTHER


The mode of operation



Defaults to OTHER



### durationInTicks - Optional [Expression](Expression)



The duration of time that the block will be there in ticks. If less than 0, the block will not change back



Defaults to -1



### blockToPlace - Optional [Material](Material)



The block to change to



Defaults to COBWEB



### duration - Required [Expression](Expression)



The duration of time that the block will be there in seconds (1 is 20 ticks). If less than 0, the block will not change back

