# Intro
Welcome to the Endshards wiki!

Endshards is a mod for those players who are bored in the endgame. Sure, building has its appeal, but you want challenge! Adventure! Well, you need not look further. Endshards extends the late game by making it more difficult to acquire gear beyond diamond, each set requiring you to defeat a boss. This includes the existing Netherite, which will require defeating the Wither. If that seems a bit mean, don't worry, Netherite and the new gear added by Endshards all have special abilities to make your gameplay more fun!

Finally, Endshards adds a new dimension, the Nightmare Realm, somewhat inspired by the Spirit World from Witchery. This new dimension is still in the works, and even I don't know what will be in it yet, but I can promise a variety of biomes and an exciting new boss fight!

Below is a summary of everything added and planned.

# Progression
Todo

# Items

## Ores
+ Strange Crystals now generate randomly in the End, specifically under the end islands
  + Rare-ish, usually 2-3 per island
  + Drops an End Shard when broken with a Diamond Pickaxe or better ...somewhere in a 16x16x16 area around the player 😃
    + It will land on a block, similar to when a player eats chorus fruit
+ Ancient Debris now requires at least an Ender Pickaxe to mine
+ Soul-Infused Sculk now generates randomly within veins of Sculk blocks
  + Incredibly rare and blends in with the regular Sculk
  + Drops a Soul Fragment when broken with a Netherite Hoe or better

## Raw Items
+ End Shard
  + Dropped by breaking Strange Crystals (see above)
  + Used in making Ender Ingots
+ Soul Fragment
  + Dropped by breaking Soul-Infused Sculk (see above)
  + Rare chance to drop from mobs when killed by Sculk Sword
  + Used in making Sculk Gems
+ Warding Heart
  + Dropped by Warden
  + Used in making Infusion Core (Essence of Warden)
+ Phantom Soul Fragment
  + Rare-ish drop from Phantoms when killed by Sculk Sword
+ Nightmare Fuel
  + Dropped by Entity in Nightmare Realm
  + Used in making Nightmare Ingots
+ Essence of Fear
  + Can be collected from bed with glass bottle after waking up abruptly from a nightmare
  + Used in making Nightmare Ingots
+ Terror Eyes
  + Dropped by Terror Guardian in Nightmare Realm
  + Used in making Infusion Core (Essence of Terror)

## Refined Items
+ Ender Ingots
  + Crafted shapeless with 4 End Shards and 4 Popped Chorus Fruit
+ Sculk Gem
  + Crafted shapeless with 4 Soul Fragments and 4 Redstone
+ Nightmare Pearl
  + Crafted shapeless with 4 Nightmare Fuel and 4 Essence of Fear

## Infusion Cores
+ Infusion Core
  + Mediums that hold the power of great entities
  + Can be used to infuse refined items with power, giving them a glow
  + Required to make gear from Ender Ingots, Netherite Ingots, Sculk Gems, and Nightmare Pearls
  + Crafted with 4 Obsidian in the corners, 4 Diamonds on the sides, and Glass in the middle
  + Reusable! Infusing a refined item with a filled Infusion Core will return an empty core
+ Infusion Core (Essence of Dragon)
  + Fill 3 cores with one Dragon's Breath
  + Craft shapeless with an Ender Ingot to infuse it
+ Infusion Core (Essence of Wither)
  + Fill 3 cores with one Nether Star
  + Craft shapeless with a Netherite Ingot to infuse it
+ Infusion Core (Essence of Warden)
  + Fill 3 cores with one Warding Heart
  + Craft shapeless with a Sculk Gem to infuse it
+ Infusion Core (Essence of Terror)
  + Fill 3 cores with one Terror Eyes
  + Craft shapeless with a Nightmare Pearl to infuse it

# Gear
+ Upgrade Diamond Gear with respective infused refined item in Smithing Table
+ Progression between sets forced by tool breaking power
+ Otherwise, same stats as vanilla Netherite, plus some special abilities

## Ender
+ Armor negates all fall damage on a 30 second cooldown
+ Sword teleports the selected mob to the void on a 60 second cooldown
  + Certain mobs are immune to this (End mobs, minibosses, and bosses)
+ Tools warp items mined directly to inventory

## Netherite
+ When taking damage below half health, Armor provides Resistance effect for 10 seconds on a 60 second cooldown
+ Sword lights all mobs in a 10 block radius on fire on a 30 second cooldown
  + Great for collecting food
+ Tools autosmelt mined items

## Sculk
+ Armor provides permanent night vision
+ Sword will turn simple mobs into "Thralls" which fight for you
  + Limit of 3 thralls at once, and 10 second cooldown between making thralls
  + Will only affect "simple-minded" mobs such as undead and spiders
  + Thralls are not persistent and can despawn (but they will follow you)
  + Thralls will remain yours between world loads (unless they despawn due to being on a server)
+ Sword also allows collection of Soul Fragments and Phantom Soul Fragments
+ Tools have a chance to drop 1XP when breaking non-ore blocks
  + Not enough to sustain a tool with Mending, but good help

## Nightmare
+ Tier above the previous 3
+ Combine Ender/Netherite/Sculk Gear with Nightmare Ingot (infused) in Nightmare Smithing Table
+ Abilities TBD. Will probably partially implement all other abilities

# Nightmare Realm (Future Content)
+ A new dimension full of new and exciting mobs, plus some stronger, scarier vanilla mobs
+ Accessed in a few ways, but primarily by placing a Phantom Soul Fragment under your pillow, then sleeping
  + This can be done by right clicking the bed (yes, you can grief people's beds 😃)
+ You bring your inventory with you into the Nightmare Realm, but Remnants of the Realm will stay behind
+ Upon nearly dying, you "wake up" from the Nightmare Realm. Time has passed in the Overworld but it's still night
+ When it turns day in the Overworld, you "wake up" from the Nightmare Realm. It is morning in the Overworld
  + It may be useful to bring a clock
+ More info on the dedicated pages:
  + [Entrances and Exits](https://github.com/amot-dev/endshards/wiki/Nightmare-Realm-(Entrances-and-Exits))
  + [Layout](https://github.com/amot-dev/endshards/wiki/Nightmare-Realm-(Layout))
  + [Gate of Terror](https://github.com/amot-dev/endshards/wiki/Nightmare-Realm-(Gate-of-Terror))

## Terror Guardian
+ A new boss found in the Nightmare Realm
+ Killing him will allow you to return from the Nightmare Realm with items, 
+ Drops 2 Terror Eyes
  + Terror Eyes can be used to make Infusion Core (Essence of Terror)
  + Can be slotted into a Demonic Obelisk to allow forced entry into the Nightmare Realm
    + This includes being there in the day
    + You can now bring items from the Nightmare Realm to the Overworld

# Other Additions
+ Ability to easily switch armor pieces with right-click
+ Gamerule to remove flicker for Night Vision (true by default)