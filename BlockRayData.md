

# BlockRayData - An object



Changes the block the player is looking at



## Properties



### conditions - Optional [ConditionListWrapper](ConditionListWrapper)



The conditions to check before running the skill. Requires SkillsLibrary



Defaults to {}



### skill - Optional string



The type of skill



### respectProtectionPlugins - Optional boolean



Whether to respect protection plugins



Defaults to true



### respect_protection_plugins - Optional boolean



Whether to respect protection plugins



Defaults to true



### maxDistance - Optional integer



The max distance to the block to change



Defaults to 20



### shouldRevert - Optional boolean



Whether to revert the block after it changes



Defaults to false



### blocksToPlace - Optional Array of [Material](Material)



The list of blocks to change to, it will randomly pick one from the list



Defaults to []



### blocksToReplace - Optional Array of [Material](Material)



The list of blocks that can be replaced



Defaults to []



### blockRayMode - Optional [BlockRayMode](BlockRayMode)



The mode of operation



### revertsAfter - Optional [Duration](Duration)



How long it takes for the block to revert in seconds. Only works if `shouldRevert` is true



Defaults to 15.0

