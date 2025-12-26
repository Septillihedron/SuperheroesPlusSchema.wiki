

# ConvertDropsData - An object



Converts item drops from breaking blocks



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



### dropToNewDrop - Optional Mapping from [Material](Material) to [ItemStack](ItemStack)



The mapping from drop to new drop



Defaults to {}



### ignoredBlocks - Optional Array of [Material](Material)



The list of blocks to not convert drops from



Defaults to []



### ignoreSilkTouch - Optional boolean



Whether to still do the conversion if the block is mined with silk touch



Defaults to false



### convertMap - Optional Mapping from [Material](Material) to [ItemStack](ItemStack)



The mapping from drop to new drop



Defaults to {}

