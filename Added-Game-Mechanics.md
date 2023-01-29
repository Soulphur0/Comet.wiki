  ## Crystallization
Crystallization is the shining star of this first Comet update. This game mechanic allows you to do many things, but before I start explaining it, you must know that there are two types of crystallization: crystallization by a block, and crystallization by status effect. Let's begin by explaining the former.

### Crystallization by a block.

![imagen](https://user-images.githubusercontent.com/75187144/214414041-1ddc3a11-bd06-4142-841f-6b0113b36002.png)

**Design choices**

The End dimension, like any other part of a well thought out game, works around its own specific theme in the gameplay's lifecycle, in this particular case that theme is transport.

And we shouldn't be much surprised, the characteristic ability of endermen is to teleport around! Back in the 1.9 update we saw this thematic developed upon more, with the introduction of elytras which made player transport a lot more convenient, and shulker boxes which made item transport a lot more efficient too.

With crystallization I aimed to make mob transport a lot less tricky, a more vanilla way of making the classical 'golden lassos'. While staying within the thematic of The End and the unifying force (or block) that I introduced with this mod: End Medium, which we will explore later.

**Game Mechanics**

Crystallization by a block occurs when a mob gets in contact with an End Medium block, or an End Medium Layer block; said mob will begin to turn purple and players will also get a screen overlay effect similar to the one powder snow gives.

<ins>**_Crystallizing mobs_**</ins>

When the entity finishes turning purple it will successfully crystallize, turning into a block known as a Crystallized Creature block. This block can be gathered with any tool or your bare hand, and can be placed anywhere in the ground as long as the block has a hitbox in its center (i.e: fences, walls; but not a cauldron or a composter).

![imagen](https://user-images.githubusercontent.com/75187144/214415298-888ddc35-2433-4c4b-83b3-197fe1618199.png)

You can de-crystallize an entity by placing water inside of the crystallized creature block which can be waterlogged. Name, status effects, villager trades, collar color, and any data that is stored in an entity's NBT tag is preserved. The entity that got crystallized and then released back is in fact the same one, so much so that their UUID is kept and duping the block and releasing two copies of the same entity makes the new copy disappear because Minecraft itself doesn't allow two entities of the same UUID.

Bosses (Enderdragon and Wither), semi-bosses (Elder Guardian, Ravager, Warden) and Iron Golems cannot be crystallized, although I have plans to make them crystallizable in the future under certain circumstances, like last-hitting them with a special weapon.

Crystallized creature blocks have a crystal base that can be removed by right-clicking them with a pickaxe, this will give you a 'cleaner' version of your crystallized mob, but if what you want is a decorative statue, you can go a step further.

![imagen](https://user-images.githubusercontent.com/75187144/214413522-82e03d2e-cc02-4022-bcdf-d145fe701367.png)

With a crystallized creature block and four amethyst shards you can craft a Creature Statue, a block that will permanently seal the crystallized mob, and remove the crystallized overlay off it, leaving what looks like the regular version of the mob. You can then, if you want, right click it with quartz to turn it into a quartz statue, or remove the quartz by right-clicking it with a pickaxe if you weren't convinced by the finishing touch. I'll make more materials for statues in the future.

End mobs are naturally immune to crystallization by regular means, but they can still get crystallized.

<ins>**_Crystallizing players_**</ins>

![imagen](https://user-images.githubusercontent.com/75187144/214416828-1c0d497c-fa31-49c7-8729-973522a1398c.png)

When players crystallize they don't turn into blocks, instead, they become unmovable, un-pushable and invulnerable, almost like a block. In this state the player is theoretically invincible, they cannot be hit, their health doesn't lower, their food bar won't deplete and their status effects' timers will freeze in place; these three things are all respectively indicated in a graphic manner by: 

- Displaying their body with a crystallized texture → unhittable. 
- Turning their hearts into heart-shaped crystals → health modification and status effects won't apply.
- Crystallizing their food bar → indicates that natural regeneration won't apply.

These indications will make more sense once we review the other type of crystallization.

If the player moves, tries to use an item, or tries to attack they will break out of the crystallized state, so this is more of a 'preservation' mechanic that could be useful for AFK-ing, but has potential for other uses.

Bear in mind that crystallization is not instant and won't begin on an entity that has recently received damage, so it can't be used to cheat death, at least not with this method…

***

### Crystallization by status effect.

![imagen](https://user-images.githubusercontent.com/75187144/214418471-39f8951c-9d52-4fe9-8a4d-4ad0801bcab4.png)

**Design choices**

Crystallization potions are designed with PvP in mind, although they can be useful in PvE too; they act as a 'stun' or a 'timeout', but not just that, since they can be very lethal or save your life if used properly, because the type of crystallization they apply is slightly different from the one we just saw.

**Mechanics**

Crystallization potions can be brewed with a Bottle of Concentrated End Medium, a material that is showcased ahead in the items section.

These potions will crystallize a player or an entity (without turning it into a block) for a brief period of time: 

- 8 seconds for regular and splash potions and 16 seconds for long duration regular and splash potions.
- 2 seconds for regular lingering potions and 4 seconds for long duration lingering potions.
- 1 second for regular tipped arrows and 2 seconds for long duration tipped arrows.

Unlike with regular crystallization, moving or using an item won't release you from this state, and actions like attacking, placing a block or using an item will just not work, the only thing you can do is drop items, pick up nearby items or move items inside your inventory.

When crystallized by this status effect, your health bar won't appear as crystallized, this means that, while your body and food bar are crystallized; indicating that you won't be affected by external sources of damage nor you can regenerate your health naturally, you will be affected by status effects, that will tick while you are crystallized by this effect.

This can be used both in an offensive and a defensive way:

Offensively, you could poison a player and then crystallize them, they will have to tank that damage since they won't be able to do anything for as long as the crystallized effect lasts.

Defensively, you can use a regeneration potion and then crystallize yourself, you can't regenerate health naturally, but that doesn't account for status effects, so no one will be able to harm you while you are healing inside your crystal shell.

Take into account that once you are crystallized you won't be able to receive any more status effects until you get de-crystallized, so think very well in which order you'll  use your potions.

<ins>Security measures</ins>

To avoid the spam of crystallization potions that could be very annoying for players and unbalanced for both PvP and PvE, any entity that was crystallized recently by a status effect won't be able to be crystallized again for a period of time equal to twice the maximum duration of the last source of crystallization; in the future a gamerule will probably be includen to further secure the spam of this effect.

The duration of the cooldown is regardless of the time that the actual effect lasted, which means that if you got hit by a 16 seconds crystallization potion but only got the effect for 5 seconds because you were not hit point-blank, you can't be crystallized by other players for 32 seconds. 
**Notice:** this cooldown mechanic doesn't apply if you are the one crystallizing yourself, but in case this leads to unbalance, the cooldown may apply to self-crystallization as well in the future.

![imagen](https://user-images.githubusercontent.com/75187144/214418825-6739572b-fdf6-424c-b69f-7147af6dae51.png)

For more balance purposes, mini bosses (Elder Guardians, Ravagers, Wardens) and Iron Golems, although they can be crystallized by a potion, its effect will last for only ⅓ of what is supposed to last and the full cooldown if the effect will still apply, so you can use a potion of crystallization to freeze a Warden for 4 seconds at maximum, but you better run fast the next 32…

The Ender Dragon and Wither bosses are immune to all status effects by default, and, by following these design principles they should be immune to the crystallization effect too, so no changes were made to these mobs.

Finally, for anti-exploit purposes, if a player is surrounded by lava or buried in blocks while it was crystallized, it will teleport to safety the moment it touches the lava (they still catch on fire), or the moment they begin to suffocate; it is not guaranteed if there is not enough room to find a teleport location though.

<ins>**Known issues and what to expect in future versions**</ins>

- Effect duration for potions can be tweaked in the future if it seems too long.
- Crystallized Allays won't appear as crystallized because they are rendered in a different way, expect this to be fixed in future versions.
- Some mobs may still play some movement animations when crystallized, this a very rare occurrence as I only saw it happen once, it is more common to see if they got crystallized by a potion though. I still have to investigate what causes this although I have some theories.
- When placing a crystallized creature duplicated in creative mode, all statues will rotate to the rotation of the last placed statue, since they all hold the same mob, this behavior, while not intended, doesn't do much harm since only affects creative mode and it can be avoided, but I may look into fixing it sometime.
- When releasing a crystallized creature duplicated in creative mode, the creature will instantly despawn if it has been already released and is still alive, since two entities with the same UUID cannot exist in the same world, this behavior is intended.