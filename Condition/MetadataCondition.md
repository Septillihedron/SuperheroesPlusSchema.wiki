

# MetadataCondition - An object



## Properties



### value - Required [Expression](Other-Types/Expression)



The value to compare against



### comparison - Optional [ComparisonCondition.Comparison](Other-Types/ComparisonCondition.Comparison)



The comparison to use



Defaults to EQUAL



### mode - Required enum



#### Allowed values

* ALL
* OTHER
* SELF


The mode of operation



Defaults to SELF



### otherwise - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### else - Optional [EffectList](Other-Types/EffectList)



A list of effects that will run if this condition is false



### variable - Required string



The variable to compare

