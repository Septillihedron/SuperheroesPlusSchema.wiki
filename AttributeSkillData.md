

# AttributeSkillData - An object



Modifies an attribute owned by the user or target entity. Does not support conditions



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



### attributes - Required Mapping from [Attribute](Attribute) to number



A mapping from attributes to the value



### equipmentSlot - Required [EquipmentSlotGroup](EquipmentSlotGroup)



TODO



### operation - Required [AttributesData.Operation](AttributesData.Operation)



The operation to do to the previous attribute and the attributes listed



### uniqueKey - Required string



The unique key to identify this attributes with



### equipment_slot - Required [EquipmentSlotGroup](EquipmentSlotGroup)



TODO



### unique_key - Required string



The unique key to identify this attributes with

