

# TransmutationSpell - An object



A spell that replaces blocks



## Properties



### fuel - Optional [Material](Material)



The fuel that will be used to cast the spell



Defaults to REDSTONE



### spellName - Optional string



undocumented# # The name of the spell.
 
Defaults to the type of spell



### displayName - Optional string



The display name of the book to cast the spell
 
"<spellName>" will be replaced with the spell name
"<cooldown>" will be replaced with the cooldown time
"<fuel>" will be replaced with the fuel item
"<cost>" will be replaced with the fuel cost




Defaults to <purple><spellName>



### cooldownMessage - Optional string



The message to display when the spell is on cooldown
     
    "<currentcooldown>" will be replaced to the current cooldown in seconds
    "<spellName>" will be replaced to the spell name




Defaults to <spellName> has <currentcooldown> seconds remaining.



### moreFuelMessage - Optional string



The message to display when the spell needs more fuel
 
"<fuelneeded>" will be replaced to the amount of fuel needed
"<fuel>" will be replaced to the fuel material




Defaults to This spell needs <fuelneeded> more <fuel>



### cooldown - Optional number



The cooldown of the spell in seconds



Defaults to 1



### cost - Optional integer



How much fuel is needed to cast the spell



Defaults to 1



### lore - Optional Array of string



The lore of the book to cast the spell
 
"<spellName>" will be replaced with the spell name
"<cooldown>" will be replaced with the cooldown time
"<fuel>" will be replaced with the fuel item
"<cost>" will be replaced with the fuel cost




Defaults to []



### displayNameFormat - Optional string



The display name of the book to cast the spell
 
"<spellName>" will be replaced with the spell name
"<cooldown>" will be replaced with the cooldown time
"<fuel>" will be replaced with the fuel item
"<cost>" will be replaced with the fuel cost




Defaults to <purple><spellName>



### loreFormat - Optional Array of string



The lore of the book to cast the spell
 
"<spellName>" will be replaced with the spell name
"<cooldown>" will be replaced with the cooldown time
"<fuel>" will be replaced with the fuel item
"<cost>" will be replaced with the fuel cost




Defaults to []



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



### transmutableBlocks - Optional Array of [Material](Material)



The list of blocks that can be replaced



Defaults to []



### block - Optional [BlockData](BlockData)



undocumented# # The resulting block



### resultantBlock - Optional [BlockData](BlockData)



undocumented# # The resulting block

