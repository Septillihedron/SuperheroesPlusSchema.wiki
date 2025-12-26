

# WaitEffect - An object



Acts like a trigger. 
Waits a duration of time before it triggers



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
* ITEM
* LOCATION
* OTHER
* SELF


The mode of operation



Defaults to SELF



### ticksDelay - Optional [Duration](Duration)



The delay time in seconds (1 is 20 ticks)



Defaults to 20.0



### delay - Optional [Duration](Duration)



The delay time in seconds (1 is 20 ticks)



Defaults to 20.0

