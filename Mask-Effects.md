### You can configure any MaskEffect with custom values, to do so I'll explain all the parameters to each effect:
 All the effects contain the parameter @Description so you can use a different description than default.
> Example: EpicPickaxeEffect:@Description: This is the custom description for my effect.

## AdditionalMobDropEffect
`When a mob is killed, there is a chance to recive an additional drop`
 * @Chance
> Example: AdditionalMobDropEffect:@Chance:0.5

## ArrowAsFireballEffect
`Shooting a bow will have a chance to turn your arrow into a fireball`
 * @Chance
> Example: ArrowAsFireballEffect:@Chance:0.5

## ArrowNoDamageEffect
`There is a chance to an arrow not to deal damage`
 * @Chance
> Example: ArrowNoDamageEffect:@Chance:0.5

## DealAndStealHealEffect
`Take {x} hearts from the enemy, and heals {x} hearts to the player`
 * @Chance
 * @Deal
 * @Heal
> Example: DealAndStealHealEffect:@Deal:0.5 @Steal:0.5 @Chance:0.5

## EnderPearlSalvationEffect
`On a pearl hit that would kill the player, grants swiftness and restore 4 hearts to the player`
> Example: EnderPearlSalvationEffect:

## EpicPickaxeEffect
`Gain a 3x3x3 mining effect`
> Example: EpicPickaxeEffect:

## ExtraHeartEffect
`Gain {x} extra hearts`
 * @Amount
> Example: ExtraHeartEffect:@Amount:2

## FiretickHealEffect
`There is a chance upon firetick to be healed {x} hearts`
 * @Chance
 * @Amount {seconds}
> Example: FiretickHealEffect:@Amount:3 @Chance:0.5

## FreezePlayerEffect
`Chance to freeze a player in place for {x} seconds`
 * @Chance
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
 * @Duration {seconds}
> Example: - "FreezePlayerEffect:@Attacker:false @Defender:true @Duration:3 @Chance:0.5"

## GoldenAppleEatBonusEffect
`Chance to be given golden apples back upon eating them`
 * @Chance
> Example: GoldenAppleEatBonusEffect:@Chance:0.5

## IgnitePlayerOnHitEffect
`Chance to ignite your enemy when hit`
 * @Chance
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
 * @Duration {seconds}
> Example: IgnitePlayerOnHitEffect:@Attacker:false @Defender:true @Duration:5 @Chance:0.5

## ImmuneCactusDamageEffect
`Immune to cactus armor & health damage`
 * @Armor
 * @Health
> Example: ImmuneCactusDamageEffect:@Armor:true @Health:true

## ImmunePotionEffect
`Immune to {x} effect or any effect`
 * @Effects
 * @Chance
> Example: ImmunePotionEffect:@Effects:WEAKNESS @Chance:0.5

## ImmuneToPearlDamageEffect
`Gain immunity to enderpearl damage`
> Example: ImmuneToPearlDamageEffect:

## IncreaseHeadIntoCauldronEffect
`Chance to gain a head of the mob killed into your cauldron`
 * @Chance
> Example: IncreaseHeadIntoCauldronEffect:@Chance:0.5

## IncreasePotionEffect
`Increase the duration of a potion effect or any potion effect`
 * @Chance
 * @Effects If empty, any potion effect will be increased
 * @Percent
> Example: IncreasePotionEffect:@Effects:SPEED @Percent:20 @Chance:0.15

## InvisibilityOnPearlEffect
`There is a chance that your thrown enderpearl will give you invisibility for {x} seconds`
 * @Chance
 * @Duration {seconds}
> Example: InvisibilityOnPearlEffect:@Duration:3 @Chance:0.5

## LongerFireAspectEffect
`Fire aspect last {x} seconds longer`
 * @Duration {seconds}
> Example: LongerFireAspectEffect:@Duration:3

## MegaFallEffect
`When the player fall, all players in an 8 block radius of thelanding location will recive {x} damage`
 * @Damage
 * @Height
> Example: MegaFallEffect:@Damage:3 @Height:8

## MinedBlocksToInventoryEffect
`Mined blocks will make them instantly go into the player's inventory (if there is space)`
> Example: MinedBlocksToInventoryEffect:

## MiningRewardsEffect
`Chance to gain {x} more blocks`
 * @Chance
 * @Materials
 * @Multiplier
> Example: MiningRewardsEffect:@Materials:STONE,COBBLESTONE @Multiplier:2 @Chance:0.5

## MoreBowDamageEffect
`The bow deals more damage`
 * @Percent
> Example: MoreBowDamageEffect:@Percent:25

## MoreDamageWithDebuffsEffect
`When a negative potion effect is active, the player deals more damage`
 * @Percent
> Example: MoreDamageWithDebuffsEffect:@Percent:25

## MoreHeadsDropEffect
`Chance for the mob killed to drop more heads`
 * @Chance
 * @Amount
> Example: MoreHeadsDropEffect:@Amount:2 @Chance:0.5

## NoFallDamageEffect
`Chance to not take fall damage, or immune to fall damage`
 * @Chance
> Example: NoFallDamageEffect:@Chance:0.5

## NoPearlCooldownEffect
`There is a chance that the thrown enderpearl does not have cooldown`
 * @Chance
> Example: NoPearlCooldownEffect:@Chance:0.5

## PearlCooldownReductionEffect
`Enderpearl cooldown is reduced by {x} seconds`
 * @Duration {Seconds}
> Example: PearlCooldownReductionEffect:@Duration:2

## PermanentPotionEffect
`Gain permanent effects or temporary effects`
 * @Chance - {Optional} if chance = 1, it's permanent otherwise there is a chance to get this effect for x time.
 * @Effects
> Example: PermanentPotionEffect:@Effects:SATURATION(1) @Chance:1

## PermanentPotionWhileMiningEffect
`Gain permanent effects or temporary effects while mining`
Only apply the effects if the player is below 13 blocks of height
 * @Chance - {Optional} if chance = 1, it's permanent otherwise there is a chance to get this effect for x time.
 * @Effects
> Example: PermanentPotionWhileMiningEffect:@Effects:SATURATION(1) @Chance:1

## PotionEffectOnHitEffect
`Give potion effects to the attacker or defender.`
 * @Chance
 * @Effects
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
> Example: PotionEffectOnHitEffect:@Effects:ABSORPTION(3) @Attacker:false @Defender:true @Chance:0.5

## PotionOnArrowImpactEffect
`Apply potion effects to the player when he gets shot by a bow`
 * @Chance
 * @Effects
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
> Example: PotionOnArrowImpactEffect:@Effects:SPEED(1), ABSORPTION(3) @Attacker:false @Defender:true @Chance:0.5

## RandomDebuffOnArrowImpactEffect
`Apply negative effects to the player when he gets shot by a bow`
This effect can apply: Blindness, Confusion, Hunger, Poison, Slow, Slow-Digging, Weakness and Wither
 * @Chance
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
> Example: RandomDebuffOnArrowImpactEffect:@Attacker:false @Defender:true @Chance:0.5

## RandomDebuffOnHit
`Apply potion effects to the player when he gets damaged by other player`
This effect can apply: Blindness, Confusion, Hunger, Poison, Slow, Slow-Digging, Weakness and Wither
 * @Chance
> Example: RandomDebuffOnHit:@Chance:0.5

## RareFishEffect
`Chance to gain rare loot from fishing`
 * @Chance
 * @Materials
> Example: RareFishEffect:@Materials:SUPER_GOLDEN_APPLE, DIAMOND_SWORD @Chance:0.5

## ReducedFallDamageEffect
`Chance to reduce fall damage`
 * @Chance
 * @Percent
> Example: ReducedFallDamageEffect:@Percent:25 @Chance:0.5

## ReflectDamageEffect
`When hit, there is a chance to reflect the damage`
 * @Chance
> Example: ReflectDamageEffect:@Chance:0.5

## SaturationReplenishEffect
`Walking over grass replenishes saturation while out of combat`
 * @Amount
> Example: SaturationReplenishEffect:@Amount:2

## SpawnMobOnHitEffect
`Chance to spawn mobs that will attack your enemies`
 * @Chance
 * @Amount
 * @EntityType
> Example: SpawnMobOnHitEffect:@EntityType:COW @Amount:2 @Chance:0.5

## SpawnBufferedPigmanEffect
 * @Chance
 * @Amount
> Example: SpawnBufferedPigmanEffect:@Amount:5 @Chance:0.5

## SpawnPigmanEffect
 * @Chance
 * @Amount
> Example: SpawnPigmanEffect:@Amount:5 @Chance:0.5

## SpawnWolfEffect
 * @Chance
 * @Amount
> Example: SpawnWolfEffect:@Amount:5 @Chance:0.5

## SpawnZombieEffect
 * @Chance
 * @Amount
> Example: SpawnZombieEffect:@Amount:5 @Chance:0.5