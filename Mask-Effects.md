### You can configure any MaskEffect with custom values, to do so I'll explain all the parameters to each effect:
 All the effects contain the parameter @Description so you can use a different description than default.
> Example: EpicPickaxeEffect:@Description: This is the custom description for my effect.

## AdditionalMobDropEffect
 * @Chance
> Example: AdditionalMobDropEffect:@Chance:0.5

## ArrowAsFireballEffect
 * @Chance
> Example: ArrowAsFireballEffect:@Chance:0.5

## ArrowNoDamageEffect
 * @Chance
> Example: ArrowNoDamageEffect:@Chance:0.5

## DealAndStealHealEffect
 * @Chance
 * @Deal
 * @Heal
> Example: DealAndStealHealEffect:@Deal:0.5 @Steal:0.5 @Chance:0.5

## EnderPearlSalvationEffect
> Example: EnderPearlSalvationEffect:

## EpicPickaxeEffect
> Example: EpicPickaxeEffect:

## ExtraHeartEffect
 * @Amount
> Example: ExtraHeartEffect:@Amount:2

## FiretickHealEffect
 * @Chance
 * @Amount {seconds}
> Example: FiretickHealEffect:@Amount:3 @Chance:0.5

## FreezePlayerEffect
 * @Chance
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
 * @Duration {seconds}
> Example: - "FreezePlayerEffect:@Attacker:false @Defender:true @Duration:3 @Chance:0.5"

## GoldenAppleEatBonusEffect
 * @Chance
> Example: GoldenAppleEatBonusEffect:@Chance:0.5

## IgnitePlayerOnHitEffect
 * @Chance
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
 * @Duration {seconds}
> Example: IgnitePlayerOnHitEffect:@Attacker:false @Defender:true @Duration:5 @Chance:0.5

## ImmuneCactusDamageEffect
 * @Armor
 * @Health
> Example: ImmuneCactusDamageEffect:@Armor:true @Health:true

## ImmunePotionEffect
 * @Effects
 * @Chance
> Example: ImmunePotionEffect:@Effects:WEAKNESS @Chance:0.5

## ImmuneToPearlDamageEffect
> Example: ImmuneToPearlDamageEffect:

## IncreaseHeadIntoCauldronEffect
 * @Chance
> Example: IncreaseHeadIntoCauldronEffect:@Chance:0.5

## IncreasePotionEffect
 * @Chance
 * @Effects
 * @Percent
> Example: IncreasePotionEffect:@Effects:SPEED @Percent:20 @Chance:0.15

## InvisibilityOnPearlEffect
 * @Chance
 * @Duration {seconds}
> Example: InvisibilityOnPearlEffect:@Duration:3 @Chance:0.5

## LongerFireAspectEffect
 * @Duration {seconds}
> Example: LongerFireAspectEffect:@Duration:3

## MegaFallEffect
 * @Damage
 * @Height
> Example: MegaFallEffect:@Damage:3 @Height:8

## MinedBlocksToInventoryEffect
> Example: MinedBlocksToInventoryEffect:

## MiningRewardsEffect
 * @Chance
 * @Materials
 * @Multiplier
> Example: MiningRewardsEffect:@Materials:STONE,COBBLESTONE @Multiplier:2 @Chance:0.5

## MoreBowDamageEffect
 * @Percent
> Example: MoreBowDamageEffect:@Percent:25

## MoreDamageWithDebuffsEffect
 * @Percent
> Example: MoreDamageWithDebuffsEffect:@Percent:25

## MoreHeadsDropEffect
 * @Chance
 * @Amount
> Example: MoreHeadsDropEffect:@Amount:2 @Chance:0.5

## NoFallDamageEffect
 * @Chance
> Example: NoFallDamageEffect:@Chance:0.5

## NoPearlCooldownEffect
 * @Chance
> Example: NoPearlCooldownEffect:@Chance:0.5

## PearlCooldownReductionEffect
 * @Duration
> Example: PearlCooldownReductionEffect:@Duration:2

## PermanentPotionEffect
 * @Chance - {Optional} if chance = 1, it's permanent otherwise there is a chance to get this effect for x time.
 * @Effects
> Example: PermanentPotionEffect:@Effects:SATURATION(1) @Chance:1

## PermanentPotionWhileMiningEffect
Only apply the effects if the player is below 13 blocks of height
 * @Chance - {Optional} if chance = 1, it's permanent otherwise there is a chance to get this effect for x time.
 * @Effects
> Example: PermanentPotionWhileMiningEffect:@Effects:SATURATION(1) @Chance:1

## PotionEffectOnHitEffect
 * @Chance
 * @Effects
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
> Example: PotionEffectOnHitEffect:@Effects:ABSORPTION(3) @Attacker:false @Defender:true @Chance:0.5

## PotionOnArrowImpactEffect
 * @Chance
 * @Effects
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
> Example: PotionOnArrowImpactEffect:@Effects:SPEED(1), ABSORPTION(3) @Attacker:false @Defender:true @Chance:0.5

## RandomDebuffOnArrowImpactEffect
This effect can apply: Blindness, Confusion, Hunger, Poison, Slow, Slow-Digging, Weakness and Wither
 * @Chance
 * @AttackPerspective {Optional} default = true
 * @Attacker
 * @Defender
> Example: RandomDebuffOnArrowImpactEffect:@Attacker:false @Defender:true @Chance:0.5

## RandomDebuffOnHit
This effect can apply: Blindness, Confusion, Hunger, Poison, Slow, Slow-Digging, Weakness and Wither
 * @Chance
> Example: RandomDebuffOnHit:@Chance:0.5

## RareFishEffect
 * @Chance
 * @Materials
> Example: RareFishEffect:@Materials:SUPER_GOLDEN_APPLE, DIAMOND_SWORD @Chance:0.5

## ReducedFallDamageEffect
 * @Chance
 * @Percent
> Example: ReducedFallDamageEffect:@Percent:25 @Chance:0.5

## ReflectDamageEffect
 * @Chance
> Example: ReflectDamageEffect:@Chance:0.5

## SaturationReplenishEffect
 * @Amount
> Example: SaturationReplenishEffect:@Amount:2

## SpawnMobOnHitEffect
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