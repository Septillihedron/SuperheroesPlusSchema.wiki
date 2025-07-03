

# PotionEffectCondition - An object



## Properties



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



### effect - Required [PotionEffectType](Other-Types/PotionEffectType)



The type of potion to check. If not specified, it will check for any type of potion



### potency - Optional [RangeData](Other-Types/RangeData)



The range of potion potency to check against



Defaults to -Infinity - Infinity



### duration - Optional [RangeData](Other-Types/RangeData)



The range of potion duration to check against (in seconds)



Defaults to -Infinity - Infinity

