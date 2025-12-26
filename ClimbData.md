

# ClimbData - An object



Lets the player climb walls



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



### proximity - Optional number



The distance in blocks the player needs to be to climb



Defaults to 0.2



### climbSpeed - Optional number



The speed the player will climb the wall in blocks/second



Defaults to 0.2



### debug - Optional boolean



Whether to show debug particles showing how close blocks need to be for the player to climb



Defaults to false



### blocks - Optional Array of [Material](Material)



The list of blocks the player is allowed/disallowed from climbing. See `whitelist` property



Defaults to []



### whitelist - Optional boolean



Whether to use the list of blocks as a whitelist or as a blacklist



Defaults to true



### speed - Optional number



The speed the player will climb the wall in blocks/second



Defaults to 0.2

