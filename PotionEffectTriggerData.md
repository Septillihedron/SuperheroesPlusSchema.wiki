

# PotionEffectTriggerData - An object



Triggers when a potion effect is applied to the user



## Properties



### type - Required string



TODO



### types - Optional Array of [PotionEffectType](PotionEffectType)



The potion effects that will trigger this trigger



Defaults to []



### causes - Optional Array of [EntityPotionEffectEvent.Cause](EntityPotionEffectEvent.Cause)



The list of potion effect causes to check (ex. ARROW, BEACON)



### actions - Optional Array of [EntityPotionEffectEvent.Action](EntityPotionEffectEvent.Action)



The list of potion effect actions to check (ex. ADDED, CHANGED)

