# Getting the HPlayer:
#### You can get the hplayer with a player object, uuid, or name.
`HPlayer hp = HPlayer.get(player);`

#### The HeadHunterAPI class contains fast methods to get the level, xp, player and mob skulls sold, etc 
`int level = HeadHunterAPI.getPlayerLevel(player);`

### HeadHunter contains multiple events so you can listen when a player level up, sell a skull, wear a mask, etc.
* HHLevelUpEvent
* HHSkullDropEvent
* HHSkullSellHeadEvent
* HHSpawnerBreakEvent
* HHSpawnerChangevent
* HHSpawnerPlaceEvent
* MaskUnwearEvent
* MaskWearEvent 



### You can get the player mask at any time, remember that can return null if the player is not wearing any.
`MaskSkull mask = MaskTools.getWearingMask(player);`
 




