Every recipe in the mod's files except the Biomancy ones, which have [their own page](Biomancy-recipes). This build has 279 recipes in all.

How to read the tables:

- Ingredients of this mod are shown by name. Everything else is shown by id, and `#` marks a tag.
- A crafting row lists what the recipe needs, not the pattern. JEI shows the pattern in the game.
- "Condition" says when a recipe exists: with a mod, or without one. A recipe without an entry there has no condition.
- Some recipes have two versions, one for when a mod is installed and one for when it is not. Each version has its own row, and the game uses the one whose condition holds.

## Every way to make each item

77 items of this mod have a recipe in this build. 26 of them can be made with only the required mods installed.

The other 51 need an optional mod:

- Biomancy: Aetheric Morphogenic Matrix, Ancestral Medium, Helix Archive Fragment, Sleeping Ark Memory, Aetheric Aroma Culture, Bastion Maw Genesis Serum, Bellback Genesis Serum, Brine Button Genesis Serum, Carapace Strain Serum, Cathedral Ray Genesis Serum, Censerling Genesis Serum, Choir Spindle Genesis Serum, Cinder Broth, Cinder Morphogenic Matrix, Cradleback Genesis Serum, Cultured Protein, Glass Harrier Genesis Serum, Haze Comb Genesis Serum, Jovian Bell Genesis Serum, Knuckleback Genesis Serum, Lode Grazer Genesis Serum, Loomkeeper Genesis Serum, Marbled Culture Cut, Marrow Lantern Genesis Serum, Needlejack Genesis Serum, Ossuary Duelist Genesis Serum, Pavement Crawler Genesis Serum, Pelagic Pearl Roe, Pelagic Morphogenic Matrix, Pelagic Terrine, Ravel Hound Genesis Serum, Rift Hopper Genesis Serum, Silt Pilgrim Genesis Serum, Spindrift Genesis Serum, Osmotic Stabilizer, Sterile Culture Carrier, Suture Strider Genesis Serum, Tendon Strain Serum, Thimblemaw Genesis Serum, Tholin Kite Genesis Serum, Thornback Genesis Serum, Veilkit Genesis Serum, Veilwing Genesis Serum, Vital Strain Serum.
- Biomancy or Create: Aetheric Parfait, Astral Bento, Marbled Roast, Pearl Caviar, Precision Growth Lattice.
- Mekanism: Heavy Nuclear Thruster.
- Mekanism with Mekanism Generators: Nuclear Thruster.

The table lists each item once, with every recipe that makes it. The words in bold say when a way exists: **always**, or only with or without a mod. **No mod condition** marks a recipe that always exists but asks for an item that only another mod has. The last column says whether at least one way works with only the required mods installed. A way counts when it has no mod condition, its recipe type belongs to Minecraft or a required mod, and every ingredient is an item of Minecraft, this mod or a required mod, or a tag that holds such an item. The wiki does not follow how each ingredient is made in turn.

16 items have a crafting recipe that works with only the required mods, and further crafting recipes from the parts of two other mods: Air thruster, Drag inducer, Thruster Fuel Injector, Gravity inducer, Gyroscope, Magnet block, Magnet Boots, Powerful thruster, Rocket Assembler, Thruster vent, Wrench, `cosmos:nickel_rover_spawn_egg`, `cosmos:steel_fueltank`, `cosmos:steel_rover_spawn_egg`, `cosmos:steelengine` and `cosmos:titanium_rover_spawn_egg`.

Items that only Biomancy recipes make are on [Biomancy recipes](Biomancy-recipes).

| Item | Ways to make it | With only the required mods |
| --- | --- | --- |
| `ad_astra:steel_ingot` | Create mixing: `minecraft:iron_ingot`, 25 mB `#forge:boron` (**with Create, if the item `bons_space_program:boron_bucket` exists**) | No |
| Aetheric Culture (`bons_space_program:aetheric_culture`) | Biomancy bio brewing: reactant Aetheric Culture, `biomancy:genetic_compound`, Sterile Culture Carrier, `biomancy:organic_compound` (**with Biomancy**)<br>Biomancy decomposing: Aetheric Meteor Sample (**with Biomancy**)<br>Create mixing: Aetheric Meteor Sample, `minecraft:bone_meal`, 250 mB `minecraft:water` (**without Biomancy, with Create**)<br>Mekanism reaction: Aetheric Meteor Sample, 250 mB `#minecraft:water`, 100 mB gas `mekanism:oxygen` (**with Mekanism, without Biomancy**)<br>Crafting: Aetheric Meteor Sample, `minecraft:bone_meal`, `minecraft:water_bucket` (**without Biomancy**) | Yes |
| Aetheric Parfait (`bons_space_program:aetheric_parfait`) | Biomancy bio forging: Aetheric Aroma Culture, Pelagic Pearl Roe, `minecraft:sugar`, `minecraft:honey_bottle` (**with Biomancy**)<br>Biomancy bio forging: Aetheric Aroma Culture, Pelagic Pearl Roe, `minecraft:sugar`, `bloblings_genesis:caviaryogurt` (**with Bloblings Genesis, with Biomancy**)<br>Create mixing: Aetheric Aroma Culture, Pelagic Pearl Roe, `minecraft:sugar`, `bloblings_genesis:caviaryogurt` (**with Bloblings Genesis, with Create**)<br>Create mixing: Aetheric Aroma Culture, Pelagic Pearl Roe, `minecraft:sugar`, `minecraft:honey_bottle` (**with Create**) | No |
| Air thruster (`bons_space_program:air_thruster_block`) | Crafting: `ad_astra:fan`, 3 x `#forge:plates/iron`, `ad_astra:steel_rod` (**always**)<br>Crafting: `create:propeller`, 2 x `create:andesite_alloy`, `create:andesite_casing`, `create:shaft` (**with Create**)<br>Crafting: `#forge:circuits/basic`, 2 x `#mekanism:alloys/infused`, 2 x `#forge:ingots/osmium` (**with Mekanism**) | Yes |
| Astral Bento (`bons_space_program:astral_bento`) | Biomancy bio forging: Ancestral Medium, Marbled Culture Cut, Pelagic Pearl Roe, Aetheric Aroma Culture (**with Biomancy**)<br>Create mixing: Ancestral Medium, Marbled Culture Cut, Pelagic Pearl Roe, Aetheric Aroma Culture (**with Create**) | No |
| Block of Vent Chitin (`bons_space_program:vent_chitin_block`) | Crafting: 9 x Vent Chitin (**always**) | Yes |
| Bridge Console (`bons_space_program:bridge_console`) | Crafting: `minecraft:glass`, 2 x `minecraft:iron_ingot`, `minecraft:compass`, `minecraft:redstone` (**always**) | Yes |
| Bulb Lantern (`bons_space_program:bulb_lantern`) | Crafting: 8 x `minecraft:iron_nugget`, `#bons_space_program:lantern_cores` (**if the item `bons_space_program:bulb_lantern` exists**) | Yes |
| Cargo Pad (`bons_space_program:cargo_pad`) | Crafting: 7 x `#ad_astra:steel_plates`, `minecraft:chest`, `ad_astra:launch_pad` (**always**) | Yes |
| Cinder Broth (`bons_space_program:cinder_broth`) | Biomancy bio forging: Cultured Protein, Cinder Culture, `minecraft:bowl`, `biomancy:gelling_agent` (**with Biomancy**)<br>Create mixing: Cultured Protein, Cinder Culture, `minecraft:bowl`, `biomancy:gelling_agent` (**with Create, with Biomancy**) | No |
| Cinder Culture (`bons_space_program:cinder_culture`) | Biomancy bio brewing: reactant Cinder Culture, `biomancy:genetic_compound`, Sterile Culture Carrier, `biomancy:organic_compound` (**with Biomancy**)<br>Biomancy decomposing: Cinder Meteor Sample (**with Biomancy**)<br>Create mixing: Cinder Meteor Sample, `minecraft:bone_meal`, 250 mB `minecraft:water` (**without Biomancy, with Create**)<br>Mekanism reaction: Cinder Meteor Sample, 250 mB `#minecraft:water`, 100 mB gas `mekanism:oxygen` (**with Mekanism, without Biomancy**)<br>Crafting: Cinder Meteor Sample, `minecraft:bone_meal`, `minecraft:water_bucket` (**without Biomancy**) | Yes |
| Cooked Glimmerfin (`bons_space_program:cooked_glimmerfin`) | Campfire: Glimmerfin (**always**)<br>Smelting: Glimmerfin (**always**)<br>Smoking: Glimmerfin (**always**) | Yes |
| `cosmos:ashed_sulpher_dust` | Create crushing: `cosmos:ashed_sulpher_stone` (**with Create**)<br>Mekanism crushing: `cosmos:ashed_sulpher_stone` (**with Mekanism**)<br>Stonecutting: `cosmos:ashed_sulpher_stone` (**always**) | Yes |
| `cosmos:largesolarpanel` | Crafting: 4 x `cosmos:smallsolarpanel` (**always**) | Yes |
| `cosmos:nickel_axe` | Crafting: 3 x `cosmos:nickle_ingot`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:nickel_hoe` | Crafting: 2 x `cosmos:nickle_ingot`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:nickel_pickaxe` | Crafting: 3 x `cosmos:nickle_ingot`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:nickel_rover_spawn_egg` | Crafting: 2 x `#forge:plates/nickel`, `ad_astra:engine_frame`, 2 x `ad_astra:wheel`, `cosmos:steelengine` (**always**)<br>Crafting: 2 x `#forge:plates/nickel`, `mekanism:steel_casing`, 2 x `mekanism:hdpe_sheet`, `cosmos:steelengine` (**with Mekanism**)<br>Crafting: 2 x `#forge:plates/nickel`, `create:brass_casing`, 2 x `create:large_cogwheel`, `cosmos:steelengine` (**with Create**) | Yes |
| `cosmos:nickel_shovel` | Crafting: `cosmos:nickle_ingot`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:nickel_space_nodule` | Crafting: 6 x `#forge:plates/nickel`, `#forge:glass_panes`, `cosmos:titanium_space_nodule`, `cosmos:t_4_thruster` (**always**) | Yes |
| `cosmos:nickel_suit_boots` | Crafting: 4 x `#forge:plates/nickel`, `cosmos:titanium_suit_boots` (**always**) | Yes |
| `cosmos:nickel_suit_chestplate` | Crafting: 7 x `#forge:plates/nickel`, `cosmos:titanium_suit_chestplate` (**always**) | Yes |
| `cosmos:nickel_suit_helmet` | Crafting: 5 x `#forge:plates/nickel`, `cosmos:titanium_suit_helmet` (**always**) | Yes |
| `cosmos:nickel_suit_leggings` | Crafting: 7 x `#forge:plates/nickel`, `cosmos:titanium_suit_leggings` (**always**) | Yes |
| `cosmos:nickel_sword` | Crafting: 2 x `cosmos:nickle_ingot`, `minecraft:stick` (**always**) | Yes |
| `cosmos:nickelarmour_boots` | Crafting: 4 x `cosmos:nickle_ingot` (**always**) | Yes |
| `cosmos:nickelarmour_chestplate` | Crafting: 8 x `cosmos:nickle_ingot` (**always**) | Yes |
| `cosmos:nickelarmour_helmet` | Crafting: 5 x `cosmos:nickle_ingot` (**always**) | Yes |
| `cosmos:nickelarmour_leggings` | Crafting: 7 x `cosmos:nickle_ingot` (**always**) | Yes |
| `cosmos:nickle_block` | Crafting: 9 x `cosmos:nickle_ingot` (**always**) | Yes |
| `cosmos:nickle_ingot` | Blasting: `cosmos:raw_nickel_stone` (**always**)<br>Crafting: `#forge:ingots/nickel` (**always**)<br>Crafting: `cosmos:nickle_block` (**always**)<br>Smelting: `cosmos:raw_nickel_stone` (**always**) | Yes |
| `cosmos:nickle_plate` | Ad Astra compressing: `cosmos:nickle_ingot` (**always**)<br>Create pressing: `cosmos:nickle_ingot` (**with Create**) | Yes |
| `cosmos:projector_table` | Crafting: 3 x `#forge:glass_panes`, 4 x `#forge:plates/steel`, `cosmos:siliconchip`, `#forge:dusts/redstone` (**always**) | Yes |
| `cosmos:siliconcrystal` | Crafting: `#forge:silicon` (**no mod condition**) Not with only the required mods: no required mod has an item in `#forge:silicon`. | No |
| `cosmos:smallsolarpanel` | Crafting: 3 x `#forge:glass_panes`, 2 x `cosmos:siliconchip`, `minecraft:daylight_detector`, 3 x `#forge:plates/steel` (**always**) | Yes |
| `cosmos:spacecompass` | Crafting: 4 x `#forge:plates/steel`, `minecraft:compass` (**always**) | Yes |
| `cosmos:steel_axe` | Crafting: 3 x `#forge:ingots/steel`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:steel_block` | Crafting: 9 x `cosmos:steel_ingot` (**always**) | Yes |
| `cosmos:steel_fueltank` | Crafting: 6 x `#forge:plates/steel`, 2 x `ad_astra:steel_rod`, `ad_astra:steel_tank` (**always**)<br>Crafting: 6 x `#forge:plates/steel`, 2 x `create:fluid_pipe`, `create:fluid_tank` (**with Create**)<br>Crafting: 6 x `#forge:plates/steel`, 2 x `mekanism:basic_mechanical_pipe`, `mekanism:basic_fluid_tank` (**with Mekanism**) | Yes |
| `cosmos:steel_hoe` | Crafting: 2 x `#forge:ingots/steel`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:steel_ingot` | Crafting: 9 x `cosmos:steel_nugget` (**always**)<br>Crafting: `#forge:ingots/steel` (**always**)<br>Crafting: `cosmos:steel_block` (**always**) | Yes |
| `cosmos:steel_landing_pad_off` | Crafting: 5 x `#forge:plates/steel`, `minecraft:redstone_lamp` (**always**) | Yes |
| `cosmos:steel_nugget` | Crafting: `cosmos:steel_ingot` (**always**) | Yes |
| `cosmos:steel_pickaxe` | Crafting: 3 x `#forge:ingots/steel`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:steel_plate` | Create pressing: `cosmos:steel_ingot` (**with Create**)<br>Stonecutting: `#forge:plates/steel` (**always**) | Yes |
| `cosmos:steel_rover_spawn_egg` | Crafting: 2 x `#forge:plates/steel`, `ad_astra:engine_frame`, 2 x `ad_astra:wheel`, `cosmos:steelengine` (**always**)<br>Crafting: 2 x `#forge:plates/steel`, `mekanism:steel_casing`, 2 x `mekanism:hdpe_sheet`, `cosmos:steelengine` (**with Mekanism**)<br>Crafting: 2 x `#forge:plates/steel`, `create:brass_casing`, 2 x `create:large_cogwheel`, `cosmos:steelengine` (**with Create**) | Yes |
| `cosmos:steel_shovel` | Crafting: `#forge:ingots/steel`, 2 x `minecraft:stick` (**always**) | Yes |
| `cosmos:steel_space_nodule` | Crafting: 4 x `#forge:plates/steel`, `#forge:glass_panes`, `cosmos:siliconchip`, 2 x `cosmos:steel_fueltank`, `cosmos:t_2_thruster` (**always**) | Yes |
| `cosmos:steel_suit_boots` | Crafting: 4 x `cosmos:steel_plate` (**always**) | Yes |
| `cosmos:steel_suit_chestplate` | Crafting: 7 x `#forge:plates/steel`, `cosmos:steel_fueltank` (**always**) | Yes |
| `cosmos:steel_suit_helmet` | Crafting: 5 x `cosmos:steel_plate`, `#forge:glass_panes` (**always**) | Yes |
| `cosmos:steel_suit_leggings` | Crafting: 7 x `cosmos:steel_plate` (**always**) | Yes |
| `cosmos:steel_sword` | Crafting: 2 x `#forge:ingots/steel`, `minecraft:stick` (**always**) | Yes |
| `cosmos:steelarmour_boots` | Crafting: 4 x `#forge:ingots/steel` (**always**) | Yes |
| `cosmos:steelarmour_chestplate` | Crafting: 8 x `#forge:ingots/steel` (**always**) | Yes |
| `cosmos:steelarmour_helmet` | Crafting: 5 x `#forge:ingots/steel` (**always**) | Yes |
| `cosmos:steelarmour_leggings` | Crafting: 7 x `#forge:ingots/steel` (**always**) | Yes |
| `cosmos:steelengine` | Crafting: 6 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, `ad_astra:steel_engine`, `cosmos:steel_fueltank` (**always**)<br>Crafting: 4 x `#forge:plates/steel`, `create:electron_tube`, 2 x `create:precision_mechanism`, `create:blaze_burner`, `cosmos:steel_fueltank` (**with Create**)<br>Crafting: 4 x `#forge:plates/steel`, `#forge:circuits/basic`, 2 x `#forge:circuits/advanced`, `mekanism:fuelwood_heater`, `cosmos:steel_fueltank` (**with Mekanism**) | Yes |
| `cosmos:sulpher_dust` | Create crushing: Sulphur Crystal (**with Create**)<br>Create milling: Sulphur Crystal (**with Create**)<br>Mekanism crushing: Sulphur Crystal (**with Mekanism**)<br>Stonecutting: Sulphur Crystal (**always**) | Yes |
| `cosmos:t_2_thruster` | Crafting: 6 x `#forge:plates/steel`, `cosmos:steelengine` (**always**) | Yes |
| `cosmos:t_3_thruster` | Crafting: 6 x `#forge:plates/titanium`, `cosmos:t_2_thruster` (**always**) | Yes |
| `cosmos:t_4_thruster` | Crafting: 6 x `#forge:plates/nickel`, `cosmos:t_3_thruster` (**always**) | Yes |
| `cosmos:titanium_plate` | Ad Astra compressing: `cosmos:titanium_ingot` (**always**)<br>Create pressing: `cosmos:titanium_ingot` (**with Create**) | Yes |
| `cosmos:titanium_rover_spawn_egg` | Crafting: 2 x `#forge:plates/titanium`, `ad_astra:engine_frame`, 2 x `ad_astra:wheel`, `cosmos:steelengine` (**always**)<br>Crafting: 2 x `#forge:plates/titanium`, `mekanism:steel_casing`, 2 x `mekanism:hdpe_sheet`, `cosmos:steelengine` (**with Mekanism**)<br>Crafting: 2 x `#forge:plates/titanium`, `create:brass_casing`, 2 x `create:large_cogwheel`, `cosmos:steelengine` (**with Create**) | Yes |
| `cosmos:titanium_space_nodule` | Crafting: 6 x `#forge:plates/titanium`, `#forge:glass_panes`, `cosmos:steel_space_nodule`, `cosmos:t_3_thruster` (**always**) | Yes |
| `cosmos:titanium_suit_boots` | Crafting: 4 x `#forge:plates/titanium`, `cosmos:steel_suit_boots` (**always**) | Yes |
| `cosmos:titanium_suit_chestplate` | Crafting: 7 x `#forge:plates/titanium`, `cosmos:steel_suit_chestplate` (**always**) | Yes |
| `cosmos:titanium_suit_helmet` | Crafting: 5 x `#forge:plates/titanium`, `cosmos:steel_suit_helmet` (**always**) | Yes |
| `cosmos:titanium_suit_leggings` | Crafting: 7 x `#forge:plates/titanium`, `cosmos:steel_suit_leggings` (**always**) | Yes |
| `cosmos:titaniumarmour_boots` | Crafting: 4 x `cosmos:titanium_ingot` (**always**) | Yes |
| `cosmos:titaniumarmour_helmet` | Crafting: 5 x `cosmos:titanium_ingot` (**always**) | Yes |
| `cosmos:titaniumarmour_leggings` | Crafting: 7 x `cosmos:titanium_ingot` (**always**) | Yes |
| Drag inducer (`bons_space_program:drag_inducer_block`) | Crafting: 4 x `#forge:plates/steel`, 4 x `ad_astra:rocket_fin`, `ad_astra:engine_frame` (**always**)<br>Crafting: 4 x `#forge:plates/steel`, 4 x `create:white_sail`, `create:brass_casing` (**with Create**)<br>Crafting: 4 x `#forge:plates/steel`, 4 x `mekanism:hdpe_sheet`, `mekanism:steel_casing` (**with Mekanism**) | Yes |
| Flight Card (`bons_space_program:flight_card`) | Crafting: `minecraft:paper`, `minecraft:redstone`, `minecraft:compass` (**always**) | Yes |
| fluid `ad_astra:cryo_fuel` | Ad Astra cryo freezing: `minecraft:blue_ice` (**always**)<br>Ad Astra cryo freezing: `ad_astra:ice_shard` (**always**)<br>Ad Astra cryo freezing: `minecraft:packed_ice` (**always**)<br>Ad Astra cryo freezing: `cosmos:compressed_frozen_moon_claydust` (**always**)<br>Ad Astra cryo freezing: `cosmos:highly_compressed_ice` (**always**)<br>Ad Astra cryo freezing: Rime Jelly (**always**)<br>Create mixing: 250 mB `#forge:helium`, `ad_astra:ice_shard` (**with Create**) | Yes |
| fluid `ad_astra:fuel` | Create mixing: 500 mB `#forge:methane`, 250 mB `#forge:oxygen` (**with Create**)<br>Create mixing: 250 mB `#forge:fluorine`, 250 mB `#forge:hydrogen` (**with Create**)<br>Create mixing: 500 mB `#forge:methane` (**with Create**) | No |
| fluid `mekanism:hydrogen` | Create mixing: 250 mB `#forge:methane`, 250 mB `minecraft:water` (**with Create, with Mekanism**) | No |
| fluid `minecraft:water` | Create mixing: 500 mB `#forge:hydrogen`, 250 mB `#forge:oxygen` (**with Create**) | No |
| fluid `sliceanddice:fertilizer` | Create mixing: 250 mB `#forge:ammonia`, 750 mB `minecraft:water` (**with Create, with Slice and Dice**) | No |
| Gas Scoop (`bons_space_program:gas_scoop`) | Crafting: 4 x `#ad_astra:steel_plates`, `ad_astra:fan`, 2 x `ad_astra:gas_tank`, `ad_astra:steel_tank`, `ad_astra:etrionic_capacitor` (**always**) | Yes |
| Glimmer Lantern (`bons_space_program:glimmer_lantern`) | Crafting: `minecraft:iron_nugget`, 3 x Glimmer Scale, `minecraft:glass_pane` (**always**) | Yes |
| Gravity inducer (`bons_space_program:gravity_inducer_block`) | Crafting: 5 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:steel_cable`, `ad_astra:engine_frame` (**always**)<br>Crafting: 5 x `#forge:plates/steel`, `create:precision_mechanism`, 2 x `create:electron_tube`, `create:brass_casing` (**with Create**)<br>Crafting: 5 x `#forge:plates/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing` (**with Mekanism**) | Yes |
| Gyroscope (`bons_space_program:gyro`) | Crafting: 4 x `#forge:ingots/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:engine_frame`, `ad_astra:fan`, `ad_astra:steel_rod` (**always**)<br>Crafting: 4 x `#forge:ingots/brass`, `create:electron_tube`, 2 x `create:gearbox`, `create:brass_casing`, `create:precision_mechanism` (**with Create**)<br>Crafting: 4 x `#forge:ingots/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`, `#forge:ingots/osmium` (**with Mekanism**) | Yes |
| Heavy Nuclear Thruster (`bons_space_program:heavy_nuclear_thruster_block`) | Crafting: 8 x Nuclear Thruster, `#forge:storage_blocks/steel` (**with Mekanism**) | No |
| `immersiveengineering:fertilizer` | Create compacting: 250 mB `#forge:ammonia`, `minecraft:bone_meal` (**with Create, with Immersive Engineering**) | No |
| Luminous Lamp (`bons_space_program:luminous_lamp`) | Crafting: 8 x `minecraft:glass`, Luminous Organ (**always**) | Yes |
| Lurker Fang Dagger (`bons_space_program:lurker_fang_dagger`) | Crafting: 2 x Lurker Fang, `minecraft:stick` (**always**) | Yes |
| Magnet block (`bons_space_program:magnet_block`) | Crafting: 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `ad_astra:steel_cable`, `ad_astra:etrionic_capacitor` (**always**)<br>Crafting: 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `create:electron_tube`, `create:brass_casing` (**with Create**)<br>Crafting: 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing` (**with Mekanism**) | Yes |
| Magnet Boots (`bons_space_program:magnet_boot`) | Crafting: 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `ad_astra:steel_cable` (**always**)<br>Crafting: 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `create:electron_tube` (**with Create**)<br>Crafting: 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `#forge:circuits/basic` (**with Mekanism**) | Yes |
| Marbled Roast (`bons_space_program:marbled_roast`) | Biomancy bio forging: Marbled Culture Cut, Aetheric Aroma Culture, `minecraft:carrot` (**with Biomancy**)<br>Create mixing: Marbled Culture Cut, Aetheric Aroma Culture, `minecraft:carrot` (**with Create**) | No |
| `mekanism:bio_fuel` | Mekanism crushing: `bloblings:rawblobcut` (**with Bloblings, with Mekanism**)<br>Mekanism crushing: `bloblings_genesis:rawblobcut` (**with Bloblings Genesis, with Mekanism**)<br>Mekanism crushing: `biomancy:flesh_bits` (**with Mekanism, with Biomancy**)<br>Mekanism crushing: `biomancy:flesh_bits` (**with Mekanism, with Biomancy**) | No |
| `mekanism:dust_sulfur` | Mekanism crushing: Sulphur Crystal (**with Mekanism**) | No |
| `mekanism:fluorite_gem` | Create compacting: 250 mB `#forge:fluorine`, `minecraft:calcite` (**with Create, with Mekanism**) | No |
| `minecraft:blue_ice` | Create compacting: 250 mB `#forge:nitrogen`, 1000 mB `minecraft:water` (**with Create**) | No |
| `minecraft:bone_meal` | Create compacting: 250 mB `#forge:ammonia`, `minecraft:bone_meal` (**with Create, without Immersive Engineering**) | No |
| `minecraft:candle` | Crafting: `minecraft:string`, Censer Resin (**always**) | Yes |
| `minecraft:glass` | Smelting: Shed Glass (**always**)<br>Smelting: Impact Glass (**always**)<br>Smelting: Slag Glass (**always**) | Yes |
| `minecraft:glowstone_dust` | Create mixing: 250 mB `#forge:argon`, `minecraft:redstone` (**with Create**) | No |
| `minecraft:gunpowder` | Crafting: 2 x Sulphur Crust, `#minecraft:coals` (**always**) | Yes |
| `minecraft:leather` | Crafting: `minecraft:rotten_flesh`, Brine Salt (**always**) | Yes |
| `minecraft:slime_ball` | Crafting: Haze Jelly (**always**)<br>Crafting: Rime Jelly (**always**) | Yes |
| `minecraft:string` | Crafting: Silk Skein (**always**) | Yes |
| Nuclear Thruster (`bons_space_program:nuclear_thruster_block`) | Crafting: 5 x `#forge:ingots/lead`, 2 x `mekanism:pressure_disperser`, `minecraft:iron_block`, `mekanismgenerators:turbine_vent` (**with Mekanism, with Mekanism Generators**) | No |
| Osmotic Stabilizer (`bons_space_program:stabilizer`) | Biomancy bio brewing: reactant `biomancy:mineral_fragment`, `biomancy:regenerative_fluid`, 2 x `biomancy:exotic_dust` (**with Biomancy**)<br>Create mixing: `mekanism:alloy_reinforced`, `biomancy:mineral_fragment`, `biomancy:mineral_fragment` (**with Create, with Mekanism, with Biomancy**)<br>Mekanism combining: `mekanism:alloy_reinforced`, 2 x `biomancy:mineral_fragment` (**with Mekanism, with Biomancy**) | No |
| `patchouli:guide_book` | Crafting: `minecraft:book`, `minecraft:copper_ingot` (**with Patchouli**) | No |
| Pearl Caviar (`bons_space_program:pearl_caviar`) | Biomancy bio forging: Pelagic Pearl Roe, Ancestral Medium, `minecraft:dried_kelp` (**with Biomancy**)<br>Create mixing: Pelagic Pearl Roe, Ancestral Medium, `minecraft:dried_kelp` (**with Create**) | No |
| Pelagic Culture (`bons_space_program:pelagic_culture`) | Biomancy bio brewing: reactant Pelagic Culture, `biomancy:genetic_compound`, Sterile Culture Carrier, `biomancy:organic_compound` (**with Biomancy**)<br>Biomancy decomposing: Pelagic Meteor Sample (**with Biomancy**)<br>Create mixing: Pelagic Meteor Sample, `minecraft:bone_meal`, 250 mB `minecraft:water` (**without Biomancy, with Create**)<br>Mekanism reaction: Pelagic Meteor Sample, 250 mB `#minecraft:water`, 100 mB gas `mekanism:oxygen` (**with Mekanism, without Biomancy**)<br>Crafting: Pelagic Meteor Sample, `minecraft:bone_meal`, `minecraft:water_bucket` (**without Biomancy**) | Yes |
| Pelagic Terrine (`bons_space_program:pelagic_terrine`) | Biomancy bio forging: Cultured Protein, Pelagic Pearl Roe, `minecraft:cooked_cod`, `biomancy:gelling_agent` (**with Biomancy**)<br>Biomancy bio forging: Cultured Protein, Pelagic Pearl Roe, `bloblings_genesis:cookedfullfin`, `biomancy:gelling_agent` (**with Bloblings Genesis, with Biomancy**)<br>Create mixing: Cultured Protein, Pelagic Pearl Roe, `bloblings_genesis:cookedfullfin`, `biomancy:gelling_agent` (**with Bloblings Genesis, with Create, with Biomancy**)<br>Create mixing: Cultured Protein, Pelagic Pearl Roe, `minecraft:cooked_cod`, `biomancy:gelling_agent` (**with Create, with Biomancy**) | No |
| Powerful thruster (`bons_space_program:powerful_thruster_block`) | Crafting: 4 x `#forge:plates/titanium`, `ad_astra:steel_engine`, 2 x `ad_astra:gas_tank`, `minecraft:iron_block`, `ad_astra:etrionic_capacitor` (**always**)<br>Crafting: 4 x `#forge:plates/titanium`, `#forge:circuits/advanced`, 2 x `mekanism:basic_chemical_tank`, `minecraft:iron_block`, `#forge:circuits/basic` (**with Mekanism**)<br>Crafting: 4 x `#forge:plates/titanium`, `create:precision_mechanism`, 2 x `create:fluid_tank`, `minecraft:iron_block`, `create:electron_tube` (**with Create**) | Yes |
| Precision Growth Lattice (`bons_space_program:precision_lattice`) | Biomancy bio forging: 8 x `biomancy:tough_fibers`, 8 x `biomancy:elastic_fibers`, 2 x `minecraft:iron_ingot` (**with Biomancy**)<br>Create pressing: `create:precision_mechanism` (**with Create**)<br>Mekanism combining: `mekanism:advanced_control_circuit`, 2 x `biomancy:tough_fibers` (**with Mekanism, with Biomancy**) | No |
| Rocket Assembler (`bons_space_program:rocket_assembler`) | Crafting: 4 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:steel_cable`, `ad_astra:launch_pad`, `ad_astra:engine_frame` (**always**)<br>Crafting: 4 x `#forge:plates/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`, `#mekanism:alloys/reinforced` (**with Mekanism**)<br>Crafting: 4 x `#forge:plates/steel`, `create:precision_mechanism`, 2 x `create:electron_tube`, `create:brass_casing`, `create:mechanical_bearing` (**with Create**) | Yes |
| Smithing Template (`bons_space_program:vent_chitin_armor_trim_smithing_template`) | Crafting: 7 x `minecraft:diamond`, Smithing Template, Block of Vent Chitin (**always**)<br>Smithing: Smithing Template, `#minecraft:trimmable_armor`, `#minecraft:trim_materials` (**always**) | Yes |
| a space station in `cosmos:alpha_system` | Ad Astra space station recipe: 32 x `#ad_astra:steel_plates`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:ostrum_plates`, 32 x `#ad_astra:calorite_plates` (**always**) | Yes |
| a space station in `cosmos:b_1400_centauri` | Ad Astra space station recipe: 32 x `#ad_astra:steel_plates`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:ostrum_plates`, 32 x `#ad_astra:calorite_plates` (**always**) | Yes |
| a space station in `cosmos:solar_system` | Ad Astra space station recipe: 64 x `#ad_astra:iron_plates`, 32 x `#ad_astra:steel_ingots`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:desh_plates` (**always**) | Yes |
| Sterile Culture Carrier (`bons_space_program:sterile_carrier`) | Biomancy bio brewing: reactant `biomancy:organic_matter`, `biomancy:bile`, 2 x `biomancy:mineral_fragment` (**with Biomancy**)<br>Create splashing: `biomancy:organic_matter` (**with Create, with Biomancy**)<br>Mekanism enriching: `biomancy:organic_matter` (**with Mekanism, with Biomancy**) | No |
| Thruster Fuel Injector (`bons_space_program:fuel_injector`) | Crafting: 4 x `#forge:plates/iron`, `ad_astra:steel_cable`, 2 x `ad_astra:gas_tank`, `ad_astra:coal_generator`, `ad_astra:fan` (**always**)<br>Crafting: 4 x `create:iron_sheet`, `create:fluid_pipe`, 2 x `create:fluid_tank`, `create:blaze_burner`, `#bons_space_program:injector_duct` (`vs_clockwork:duct`) (**with Create, with Create: Clockwork**)<br>Crafting: 4 x `create:iron_sheet`, `create:fluid_pipe`, 2 x `create:fluid_tank`, `create:blaze_burner`, `create:mechanical_pump` (**with Create, without Create: Clockwork**)<br>Crafting: 4 x `#forge:ingots/steel`, `mekanism:basic_mechanical_pipe`, 2 x `mekanism:basic_fluid_tank`, `#forge:circuits/basic`, `mekanism:electric_pump` (**with Mekanism**) | Yes |
| Thruster vent (`bons_space_program:vent_block`) | Crafting: 4 x `#forge:plates/steel`, 4 x `ad_astra:vent` (**always**)<br>Crafting: 4 x `#forge:plates/steel`, 4 x `#forge:ingots/osmium` (**with Mekanism**)<br>Crafting: 4 x `#forge:plates/steel`, 4 x `create:iron_sheet` (**with Create**) | Yes |
| Vent Chitin (`bons_space_program:vent_chitin`) | Crafting: Block of Vent Chitin (**always**) | Yes |
| Wrench (`bons_space_program:wrench`) | Crafting: 2 x `#forge:ingots/steel`, 2 x `minecraft:stick` (**always**)<br>Crafting: 2 x `#forge:ingots/osmium`, 2 x `minecraft:stick` (**with Mekanism**)<br>Crafting: 2 x `#forge:ingots/brass`, 2 x `minecraft:stick` (**with Create**) | Yes |

The same recipes follow, one table per recipe type.

## Blasting

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| `cosmos:nickle_ingot` | `cosmos:raw_nickel_stone` | 100 ticks |   |

## Campfire

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Cooked Glimmerfin (`bons_space_program:cooked_glimmerfin`) | Glimmerfin | 600 ticks |   |

## Crafting

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 2 x Magnet block (`bons_space_program:magnet_block`) | 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing` |   | with Mekanism |
| 2 x Magnet block (`bons_space_program:magnet_block`) | 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `ad_astra:steel_cable`, `ad_astra:etrionic_capacitor` |   |   |
| 2 x Magnet block (`bons_space_program:magnet_block`) | 4 x `#forge:plates/titanium`, 2 x `minecraft:redstone`, 2 x `create:electron_tube`, `create:brass_casing` |   | with Create |
| 2 x Smithing Template (`bons_space_program:vent_chitin_armor_trim_smithing_template`) | 7 x `minecraft:diamond`, Smithing Template, Block of Vent Chitin |   |   |
| 2 x `cosmos:steel_landing_pad_off` | 5 x `#forge:plates/steel`, `minecraft:redstone_lamp` |   |   |
| 2 x `minecraft:gunpowder` | 2 x Sulphur Crust, `#minecraft:coals` |   |   |
| 4 x Flight Card (`bons_space_program:flight_card`) | `minecraft:paper`, `minecraft:redstone`, `minecraft:compass` |   |   |
| 4 x Luminous Lamp (`bons_space_program:luminous_lamp`) | 8 x `minecraft:glass`, Luminous Organ |   |   |
| 4 x Thruster vent (`bons_space_program:vent_block`) | 4 x `#forge:plates/steel`, 4 x `#forge:ingots/osmium` |   | with Mekanism |
| 4 x Thruster vent (`bons_space_program:vent_block`) | 4 x `#forge:plates/steel`, 4 x `ad_astra:vent` |   |   |
| 4 x Thruster vent (`bons_space_program:vent_block`) | 4 x `#forge:plates/steel`, 4 x `create:iron_sheet` |   | with Create |
| 4 x `minecraft:string` | Silk Skein |   |   |
| 9 x Vent Chitin (`bons_space_program:vent_chitin`) | Block of Vent Chitin |   |   |
| 9 x `cosmos:nickle_ingot` | `cosmos:nickle_block` |   |   |
| 9 x `cosmos:steel_ingot` | `cosmos:steel_block` |   |   |
| 9 x `cosmos:steel_nugget` | `cosmos:steel_ingot` |   |   |
| Aetheric Culture (`bons_space_program:aetheric_culture`) | Aetheric Meteor Sample, `minecraft:bone_meal`, `minecraft:water_bucket` |   | without Biomancy |
| Air thruster (`bons_space_program:air_thruster_block`) | `#forge:circuits/basic`, 2 x `#mekanism:alloys/infused`, 2 x `#forge:ingots/osmium` |   | with Mekanism |
| Air thruster (`bons_space_program:air_thruster_block`) | `ad_astra:fan`, 3 x `#forge:plates/iron`, `ad_astra:steel_rod` |   |   |
| Air thruster (`bons_space_program:air_thruster_block`) | `create:propeller`, 2 x `create:andesite_alloy`, `create:andesite_casing`, `create:shaft` |   | with Create |
| Block of Vent Chitin (`bons_space_program:vent_chitin_block`) | 9 x Vent Chitin |   |   |
| Bridge Console (`bons_space_program:bridge_console`) | `minecraft:glass`, 2 x `minecraft:iron_ingot`, `minecraft:compass`, `minecraft:redstone` |   |   |
| Bulb Lantern (`bons_space_program:bulb_lantern`) | 8 x `minecraft:iron_nugget`, `#bons_space_program:lantern_cores` |   | if the item `bons_space_program:bulb_lantern` exists |
| Cargo Pad (`bons_space_program:cargo_pad`) | 7 x `#ad_astra:steel_plates`, `minecraft:chest`, `ad_astra:launch_pad` |   |   |
| Cinder Culture (`bons_space_program:cinder_culture`) | Cinder Meteor Sample, `minecraft:bone_meal`, `minecraft:water_bucket` |   | without Biomancy |
| Drag inducer (`bons_space_program:drag_inducer_block`) | 4 x `#forge:plates/steel`, 4 x `ad_astra:rocket_fin`, `ad_astra:engine_frame` |   |   |
| Drag inducer (`bons_space_program:drag_inducer_block`) | 4 x `#forge:plates/steel`, 4 x `create:white_sail`, `create:brass_casing` |   | with Create |
| Drag inducer (`bons_space_program:drag_inducer_block`) | 4 x `#forge:plates/steel`, 4 x `mekanism:hdpe_sheet`, `mekanism:steel_casing` |   | with Mekanism |
| Gas Scoop (`bons_space_program:gas_scoop`) | 4 x `#ad_astra:steel_plates`, `ad_astra:fan`, 2 x `ad_astra:gas_tank`, `ad_astra:steel_tank`, `ad_astra:etrionic_capacitor` |   |   |
| Glimmer Lantern (`bons_space_program:glimmer_lantern`) | `minecraft:iron_nugget`, 3 x Glimmer Scale, `minecraft:glass_pane` |   |   |
| Gravity inducer (`bons_space_program:gravity_inducer_block`) | 5 x `#forge:plates/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing` |   | with Mekanism |
| Gravity inducer (`bons_space_program:gravity_inducer_block`) | 5 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:steel_cable`, `ad_astra:engine_frame` |   |   |
| Gravity inducer (`bons_space_program:gravity_inducer_block`) | 5 x `#forge:plates/steel`, `create:precision_mechanism`, 2 x `create:electron_tube`, `create:brass_casing` |   | with Create |
| Gyroscope (`bons_space_program:gyro`) | 4 x `#forge:ingots/brass`, `create:electron_tube`, 2 x `create:gearbox`, `create:brass_casing`, `create:precision_mechanism` |   | with Create |
| Gyroscope (`bons_space_program:gyro`) | 4 x `#forge:ingots/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`, `#forge:ingots/osmium` |   | with Mekanism |
| Gyroscope (`bons_space_program:gyro`) | 4 x `#forge:ingots/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:engine_frame`, `ad_astra:fan`, `ad_astra:steel_rod` |   |   |
| Heavy Nuclear Thruster (`bons_space_program:heavy_nuclear_thruster_block`) | 8 x Nuclear Thruster, `#forge:storage_blocks/steel` |   | with Mekanism |
| Lurker Fang Dagger (`bons_space_program:lurker_fang_dagger`) | 2 x Lurker Fang, `minecraft:stick` |   |   |
| Magnet Boots (`bons_space_program:magnet_boot`) | 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `#forge:circuits/basic` |   | with Mekanism |
| Magnet Boots (`bons_space_program:magnet_boot`) | 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `ad_astra:steel_cable` |   |   |
| Magnet Boots (`bons_space_program:magnet_boot`) | 2 x `#forge:plates/titanium`, `minecraft:iron_boots`, 2 x `create:electron_tube` |   | with Create |
| Nuclear Thruster (`bons_space_program:nuclear_thruster_block`) | 5 x `#forge:ingots/lead`, 2 x `mekanism:pressure_disperser`, `minecraft:iron_block`, `mekanismgenerators:turbine_vent` |   | with Mekanism, with Mekanism Generators |
| Pelagic Culture (`bons_space_program:pelagic_culture`) | Pelagic Meteor Sample, `minecraft:bone_meal`, `minecraft:water_bucket` |   | without Biomancy |
| Powerful thruster (`bons_space_program:powerful_thruster_block`) | 4 x `#forge:plates/titanium`, `#forge:circuits/advanced`, 2 x `mekanism:basic_chemical_tank`, `minecraft:iron_block`, `#forge:circuits/basic` |   | with Mekanism |
| Powerful thruster (`bons_space_program:powerful_thruster_block`) | 4 x `#forge:plates/titanium`, `ad_astra:steel_engine`, 2 x `ad_astra:gas_tank`, `minecraft:iron_block`, `ad_astra:etrionic_capacitor` |   |   |
| Powerful thruster (`bons_space_program:powerful_thruster_block`) | 4 x `#forge:plates/titanium`, `create:precision_mechanism`, 2 x `create:fluid_tank`, `minecraft:iron_block`, `create:electron_tube` |   | with Create |
| Rocket Assembler (`bons_space_program:rocket_assembler`) | 4 x `#forge:plates/steel`, `#forge:circuits/advanced`, 2 x `#forge:circuits/basic`, `mekanism:steel_casing`, `#mekanism:alloys/reinforced` |   | with Mekanism |
| Rocket Assembler (`bons_space_program:rocket_assembler`) | 4 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, 2 x `ad_astra:steel_cable`, `ad_astra:launch_pad`, `ad_astra:engine_frame` |   |   |
| Rocket Assembler (`bons_space_program:rocket_assembler`) | 4 x `#forge:plates/steel`, `create:precision_mechanism`, 2 x `create:electron_tube`, `create:brass_casing`, `create:mechanical_bearing` |   | with Create |
| Thruster Fuel Injector (`bons_space_program:fuel_injector`) | 4 x `#forge:ingots/steel`, `mekanism:basic_mechanical_pipe`, 2 x `mekanism:basic_fluid_tank`, `#forge:circuits/basic`, `mekanism:electric_pump` |   | with Mekanism |
| Thruster Fuel Injector (`bons_space_program:fuel_injector`) | 4 x `#forge:plates/iron`, `ad_astra:steel_cable`, 2 x `ad_astra:gas_tank`, `ad_astra:coal_generator`, `ad_astra:fan` |   |   |
| Thruster Fuel Injector (`bons_space_program:fuel_injector`) | 4 x `create:iron_sheet`, `create:fluid_pipe`, 2 x `create:fluid_tank`, `create:blaze_burner`, `#bons_space_program:injector_duct` (`vs_clockwork:duct`) | version 1 of 2 of this recipe | with Create, with Create: Clockwork |
| Thruster Fuel Injector (`bons_space_program:fuel_injector`) | 4 x `create:iron_sheet`, `create:fluid_pipe`, 2 x `create:fluid_tank`, `create:blaze_burner`, `create:mechanical_pump` | version 2 of 2 of this recipe | with Create, without Create: Clockwork |
| Wrench (`bons_space_program:wrench`) | 2 x `#forge:ingots/brass`, 2 x `minecraft:stick` |   | with Create |
| Wrench (`bons_space_program:wrench`) | 2 x `#forge:ingots/osmium`, 2 x `minecraft:stick` |   | with Mekanism |
| Wrench (`bons_space_program:wrench`) | 2 x `#forge:ingots/steel`, 2 x `minecraft:stick` |   |   |
| `cosmos:largesolarpanel` | 4 x `cosmos:smallsolarpanel` |   |   |
| `cosmos:nickel_axe` | 3 x `cosmos:nickle_ingot`, 2 x `minecraft:stick` |   |   |
| `cosmos:nickel_hoe` | 2 x `cosmos:nickle_ingot`, 2 x `minecraft:stick` |   |   |
| `cosmos:nickel_pickaxe` | 3 x `cosmos:nickle_ingot`, 2 x `minecraft:stick` |   |   |
| `cosmos:nickel_rover_spawn_egg` | 2 x `#forge:plates/nickel`, `ad_astra:engine_frame`, 2 x `ad_astra:wheel`, `cosmos:steelengine` |   |   |
| `cosmos:nickel_rover_spawn_egg` | 2 x `#forge:plates/nickel`, `create:brass_casing`, 2 x `create:large_cogwheel`, `cosmos:steelengine` |   | with Create |
| `cosmos:nickel_rover_spawn_egg` | 2 x `#forge:plates/nickel`, `mekanism:steel_casing`, 2 x `mekanism:hdpe_sheet`, `cosmos:steelengine` |   | with Mekanism |
| `cosmos:nickel_shovel` | `cosmos:nickle_ingot`, 2 x `minecraft:stick` |   |   |
| `cosmos:nickel_space_nodule` | 6 x `#forge:plates/nickel`, `#forge:glass_panes`, `cosmos:titanium_space_nodule`, `cosmos:t_4_thruster` |   |   |
| `cosmos:nickel_suit_boots` | 4 x `#forge:plates/nickel`, `cosmos:titanium_suit_boots` |   |   |
| `cosmos:nickel_suit_chestplate` | 7 x `#forge:plates/nickel`, `cosmos:titanium_suit_chestplate` |   |   |
| `cosmos:nickel_suit_helmet` | 5 x `#forge:plates/nickel`, `cosmos:titanium_suit_helmet` |   |   |
| `cosmos:nickel_suit_leggings` | 7 x `#forge:plates/nickel`, `cosmos:titanium_suit_leggings` |   |   |
| `cosmos:nickel_sword` | 2 x `cosmos:nickle_ingot`, `minecraft:stick` |   |   |
| `cosmos:nickelarmour_boots` | 4 x `cosmos:nickle_ingot` |   |   |
| `cosmos:nickelarmour_chestplate` | 8 x `cosmos:nickle_ingot` |   |   |
| `cosmos:nickelarmour_helmet` | 5 x `cosmos:nickle_ingot` |   |   |
| `cosmos:nickelarmour_leggings` | 7 x `cosmos:nickle_ingot` |   |   |
| `cosmos:nickle_block` | 9 x `cosmos:nickle_ingot` |   |   |
| `cosmos:nickle_ingot` | `#forge:ingots/nickel` |   |   |
| `cosmos:projector_table` | 3 x `#forge:glass_panes`, 4 x `#forge:plates/steel`, `cosmos:siliconchip`, `#forge:dusts/redstone` |   |   |
| `cosmos:siliconcrystal` | `#forge:silicon` |   |   |
| `cosmos:smallsolarpanel` | 3 x `#forge:glass_panes`, 2 x `cosmos:siliconchip`, `minecraft:daylight_detector`, 3 x `#forge:plates/steel` |   |   |
| `cosmos:spacecompass` | 4 x `#forge:plates/steel`, `minecraft:compass` |   |   |
| `cosmos:steel_axe` | 3 x `#forge:ingots/steel`, 2 x `minecraft:stick` |   |   |
| `cosmos:steel_block` | 9 x `cosmos:steel_ingot` |   |   |
| `cosmos:steel_fueltank` | 6 x `#forge:plates/steel`, 2 x `ad_astra:steel_rod`, `ad_astra:steel_tank` |   |   |
| `cosmos:steel_fueltank` | 6 x `#forge:plates/steel`, 2 x `create:fluid_pipe`, `create:fluid_tank` |   | with Create |
| `cosmos:steel_fueltank` | 6 x `#forge:plates/steel`, 2 x `mekanism:basic_mechanical_pipe`, `mekanism:basic_fluid_tank` |   | with Mekanism |
| `cosmos:steel_hoe` | 2 x `#forge:ingots/steel`, 2 x `minecraft:stick` |   |   |
| `cosmos:steel_ingot` | 9 x `cosmos:steel_nugget` |   |   |
| `cosmos:steel_ingot` | `#forge:ingots/steel` |   |   |
| `cosmos:steel_pickaxe` | 3 x `#forge:ingots/steel`, 2 x `minecraft:stick` |   |   |
| `cosmos:steel_rover_spawn_egg` | 2 x `#forge:plates/steel`, `ad_astra:engine_frame`, 2 x `ad_astra:wheel`, `cosmos:steelengine` |   |   |
| `cosmos:steel_rover_spawn_egg` | 2 x `#forge:plates/steel`, `create:brass_casing`, 2 x `create:large_cogwheel`, `cosmos:steelengine` |   | with Create |
| `cosmos:steel_rover_spawn_egg` | 2 x `#forge:plates/steel`, `mekanism:steel_casing`, 2 x `mekanism:hdpe_sheet`, `cosmos:steelengine` |   | with Mekanism |
| `cosmos:steel_shovel` | `#forge:ingots/steel`, 2 x `minecraft:stick` |   |   |
| `cosmos:steel_space_nodule` | 4 x `#forge:plates/steel`, `#forge:glass_panes`, `cosmos:siliconchip`, 2 x `cosmos:steel_fueltank`, `cosmos:t_2_thruster` |   |   |
| `cosmos:steel_suit_boots` | 4 x `cosmos:steel_plate` |   |   |
| `cosmos:steel_suit_chestplate` | 7 x `#forge:plates/steel`, `cosmos:steel_fueltank` |   |   |
| `cosmos:steel_suit_helmet` | 5 x `cosmos:steel_plate`, `#forge:glass_panes` |   |   |
| `cosmos:steel_suit_leggings` | 7 x `cosmos:steel_plate` |   |   |
| `cosmos:steel_sword` | 2 x `#forge:ingots/steel`, `minecraft:stick` |   |   |
| `cosmos:steelarmour_boots` | 4 x `#forge:ingots/steel` |   |   |
| `cosmos:steelarmour_chestplate` | 8 x `#forge:ingots/steel` |   |   |
| `cosmos:steelarmour_helmet` | 5 x `#forge:ingots/steel` |   |   |
| `cosmos:steelarmour_leggings` | 7 x `#forge:ingots/steel` |   |   |
| `cosmos:steelengine` | 4 x `#forge:plates/steel`, `#forge:circuits/basic`, 2 x `#forge:circuits/advanced`, `mekanism:fuelwood_heater`, `cosmos:steel_fueltank` |   | with Mekanism |
| `cosmos:steelengine` | 4 x `#forge:plates/steel`, `create:electron_tube`, 2 x `create:precision_mechanism`, `create:blaze_burner`, `cosmos:steel_fueltank` |   | with Create |
| `cosmos:steelengine` | 6 x `#forge:plates/steel`, `ad_astra:etrionic_capacitor`, `ad_astra:steel_engine`, `cosmos:steel_fueltank` |   |   |
| `cosmos:t_2_thruster` | 6 x `#forge:plates/steel`, `cosmos:steelengine` |   |   |
| `cosmos:t_3_thruster` | 6 x `#forge:plates/titanium`, `cosmos:t_2_thruster` |   |   |
| `cosmos:t_4_thruster` | 6 x `#forge:plates/nickel`, `cosmos:t_3_thruster` |   |   |
| `cosmos:titanium_rover_spawn_egg` | 2 x `#forge:plates/titanium`, `ad_astra:engine_frame`, 2 x `ad_astra:wheel`, `cosmos:steelengine` |   |   |
| `cosmos:titanium_rover_spawn_egg` | 2 x `#forge:plates/titanium`, `create:brass_casing`, 2 x `create:large_cogwheel`, `cosmos:steelengine` |   | with Create |
| `cosmos:titanium_rover_spawn_egg` | 2 x `#forge:plates/titanium`, `mekanism:steel_casing`, 2 x `mekanism:hdpe_sheet`, `cosmos:steelengine` |   | with Mekanism |
| `cosmos:titanium_space_nodule` | 6 x `#forge:plates/titanium`, `#forge:glass_panes`, `cosmos:steel_space_nodule`, `cosmos:t_3_thruster` |   |   |
| `cosmos:titanium_suit_boots` | 4 x `#forge:plates/titanium`, `cosmos:steel_suit_boots` |   |   |
| `cosmos:titanium_suit_chestplate` | 7 x `#forge:plates/titanium`, `cosmos:steel_suit_chestplate` |   |   |
| `cosmos:titanium_suit_helmet` | 5 x `#forge:plates/titanium`, `cosmos:steel_suit_helmet` |   |   |
| `cosmos:titanium_suit_leggings` | 7 x `#forge:plates/titanium`, `cosmos:steel_suit_leggings` |   |   |
| `cosmos:titaniumarmour_boots` | 4 x `cosmos:titanium_ingot` |   |   |
| `cosmos:titaniumarmour_helmet` | 5 x `cosmos:titanium_ingot` |   |   |
| `cosmos:titaniumarmour_leggings` | 7 x `cosmos:titanium_ingot` |   |   |
| `minecraft:candle` | `minecraft:string`, Censer Resin |   |   |
| `minecraft:leather` | `minecraft:rotten_flesh`, Brine Salt |   |   |
| `minecraft:slime_ball` | Haze Jelly |   |   |
| `minecraft:slime_ball` | Rime Jelly |   |   |
| `patchouli:guide_book` | `minecraft:book`, `minecraft:copper_ingot` |   | with Patchouli |

## Smelting

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Cooked Glimmerfin (`bons_space_program:cooked_glimmerfin`) | Glimmerfin | 200 ticks |   |
| `cosmos:nickle_ingot` | `cosmos:raw_nickel_stone` | 200 ticks |   |
| `minecraft:glass` | Impact Glass | 200 ticks |   |
| `minecraft:glass` | Shed Glass | 200 ticks |   |
| `minecraft:glass` | Slag Glass | 200 ticks |   |

## Smithing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Smithing Template (`bons_space_program:vent_chitin_armor_trim_smithing_template`) | Smithing Template, `#minecraft:trimmable_armor`, `#minecraft:trim_materials` | applies the armour trim |   |

## Smoking

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Cooked Glimmerfin (`bons_space_program:cooked_glimmerfin`) | Glimmerfin | 100 ticks |   |

## Stonecutting

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| `cosmos:ashed_sulpher_dust` | `cosmos:ashed_sulpher_stone` |   |   |
| `cosmos:steel_plate` | `#forge:plates/steel` |   |   |
| `cosmos:sulpher_dust` | Sulphur Crystal |   |   |

## Ad Astra compressing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| `cosmos:nickle_plate` | `cosmos:nickle_ingot` | 100 ticks, 20 energy per tick |   |
| `cosmos:titanium_plate` | `cosmos:titanium_ingot` | 100 ticks, 20 energy per tick |   |

## Ad Astra cryo freezing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 100 mB of fluid `ad_astra:cryo_fuel` | Rime Jelly | 100 ticks, 40 energy per tick |   |
| 120 mB of fluid `ad_astra:cryo_fuel` | `cosmos:highly_compressed_ice` | 200 ticks, 40 energy per tick |   |
| 20 mB of fluid `ad_astra:cryo_fuel` | `cosmos:compressed_frozen_moon_claydust` | 120 ticks, 40 energy per tick |   |
| 50 mB of fluid `ad_astra:cryo_fuel` | `ad_astra:ice_shard` | 60 ticks, 40 energy per tick |   |
| 81 mB of fluid `ad_astra:cryo_fuel` | `minecraft:blue_ice` | 160 ticks, 40 energy per tick |   |
| 9 mB of fluid `ad_astra:cryo_fuel` | `minecraft:packed_ice` | 120 ticks, 40 energy per tick |   |

## Ad Astra space station recipe

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| a space station in `cosmos:alpha_system` | 32 x `#ad_astra:steel_plates`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:ostrum_plates`, 32 x `#ad_astra:calorite_plates` | structure `ad_astra:space_station` |   |
| a space station in `cosmos:b_1400_centauri` | 32 x `#ad_astra:steel_plates`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:ostrum_plates`, 32 x `#ad_astra:calorite_plates` | structure `ad_astra:space_station` |   |
| a space station in `cosmos:solar_system` | 64 x `#ad_astra:iron_plates`, 32 x `#ad_astra:steel_ingots`, 32 x `#ad_astra:desh_ingots`, 32 x `#ad_astra:desh_plates` | structure `ad_astra:space_station` |   |

## Create compacting

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 2 x `mekanism:fluorite_gem` | 250 mB `#forge:fluorine`, `minecraft:calcite` |   | with Create, with Mekanism |
| 3 x `minecraft:bone_meal` | 250 mB `#forge:ammonia`, `minecraft:bone_meal` |   | with Create, without Immersive Engineering |
| 4 x `immersiveengineering:fertilizer` | 250 mB `#forge:ammonia`, `minecraft:bone_meal` |   | with Create, with Immersive Engineering |
| `minecraft:blue_ice` | 250 mB `#forge:nitrogen`, 1000 mB `minecraft:water` |   | with Create |

## Create crushing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 2 x `cosmos:ashed_sulpher_dust` | `cosmos:ashed_sulpher_stone` | 150 ticks | with Create |
| 2 x `cosmos:sulpher_dust`, `cosmos:sulpher_dust` (50% chance) | Sulphur Crystal | 100 ticks | with Create |

## Create milling

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 2 x `cosmos:sulpher_dust`, `cosmos:sulpher_dust` (25% chance) | Sulphur Crystal | 100 ticks | with Create |

## Create mixing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 1000 mB of fluid `ad_astra:fuel` | 500 mB `#forge:methane`, 250 mB `#forge:oxygen` | heat: superheated | with Create |
| 1000 mB of fluid `sliceanddice:fertilizer` | 250 mB `#forge:ammonia`, 750 mB `minecraft:water` |   | with Create, with Slice and Dice |
| 2 x Aetheric Parfait (`bons_space_program:aetheric_parfait`) | Aetheric Aroma Culture, Pelagic Pearl Roe, `minecraft:sugar`, `bloblings_genesis:caviaryogurt` |   | with Bloblings Genesis, with Create |
| 2 x Aetheric Parfait (`bons_space_program:aetheric_parfait`) | Aetheric Aroma Culture, Pelagic Pearl Roe, `minecraft:sugar`, `minecraft:honey_bottle` |   | with Create |
| 2 x Astral Bento (`bons_space_program:astral_bento`) | Ancestral Medium, Marbled Culture Cut, Pelagic Pearl Roe, Aetheric Aroma Culture |   | with Create |
| 2 x Cinder Broth (`bons_space_program:cinder_broth`) | Cultured Protein, Cinder Culture, `minecraft:bowl`, `biomancy:gelling_agent` | heat: heated | with Create, with Biomancy |
| 2 x Marbled Roast (`bons_space_program:marbled_roast`) | Marbled Culture Cut, Aetheric Aroma Culture, `minecraft:carrot` | heat: heated | with Create |
| 2 x Pearl Caviar (`bons_space_program:pearl_caviar`) | Pelagic Pearl Roe, Ancestral Medium, `minecraft:dried_kelp` |   | with Create |
| 2 x Pelagic Terrine (`bons_space_program:pelagic_terrine`) | Cultured Protein, Pelagic Pearl Roe, `bloblings_genesis:cookedfullfin`, `biomancy:gelling_agent` | heat: heated | with Bloblings Genesis, with Create, with Biomancy |
| 2 x Pelagic Terrine (`bons_space_program:pelagic_terrine`) | Cultured Protein, Pelagic Pearl Roe, `minecraft:cooked_cod`, `biomancy:gelling_agent` | heat: heated | with Create, with Biomancy |
| 2 x `minecraft:glowstone_dust` | 250 mB `#forge:argon`, `minecraft:redstone` |   | with Create |
| 250 mB of fluid `ad_astra:cryo_fuel` | 250 mB `#forge:helium`, `ad_astra:ice_shard` |   | with Create |
| 4 x Osmotic Stabilizer (`bons_space_program:stabilizer`) | `mekanism:alloy_reinforced`, `biomancy:mineral_fragment`, `biomancy:mineral_fragment` |   | with Create, with Mekanism, with Biomancy |
| 500 mB of fluid `ad_astra:fuel` | 250 mB `#forge:fluorine`, 250 mB `#forge:hydrogen` | heat: heated | with Create |
| 500 mB of fluid `ad_astra:fuel` | 500 mB `#forge:methane` | heat: heated | with Create |
| 500 mB of fluid `mekanism:hydrogen` | 250 mB `#forge:methane`, 250 mB `minecraft:water` | heat: heated | with Create, with Mekanism |
| 500 mB of fluid `minecraft:water` | 500 mB `#forge:hydrogen`, 250 mB `#forge:oxygen` |   | with Create |
| Aetheric Culture (`bons_space_program:aetheric_culture`) | Aetheric Meteor Sample, `minecraft:bone_meal`, 250 mB `minecraft:water` |   | without Biomancy, with Create |
| Cinder Culture (`bons_space_program:cinder_culture`) | Cinder Meteor Sample, `minecraft:bone_meal`, 250 mB `minecraft:water` |   | without Biomancy, with Create |
| Pelagic Culture (`bons_space_program:pelagic_culture`) | Pelagic Meteor Sample, `minecraft:bone_meal`, 250 mB `minecraft:water` |   | without Biomancy, with Create |
| `ad_astra:steel_ingot` | `minecraft:iron_ingot`, 25 mB `#forge:boron` | heat: heated | with Create, if the item `bons_space_program:boron_bucket` exists |

## Create pressing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 4 x Precision Growth Lattice (`bons_space_program:precision_lattice`) | `create:precision_mechanism` |   | with Create |
| `cosmos:nickle_plate` | `cosmos:nickle_ingot` |   | with Create |
| `cosmos:steel_plate` | `cosmos:steel_ingot` |   | with Create |
| `cosmos:titanium_plate` | `cosmos:titanium_ingot` |   | with Create |

## Create splashing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Sterile Culture Carrier (`bons_space_program:sterile_carrier`) | `biomancy:organic_matter` |   | with Create, with Biomancy |

## Mekanism combining

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 4 x Osmotic Stabilizer (`bons_space_program:stabilizer`) | `mekanism:alloy_reinforced`, 2 x `biomancy:mineral_fragment` |   | with Mekanism, with Biomancy |
| 4 x Precision Growth Lattice (`bons_space_program:precision_lattice`) | `mekanism:advanced_control_circuit`, 2 x `biomancy:tough_fibers` |   | with Mekanism, with Biomancy |

## Mekanism crushing

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| 2 x `cosmos:ashed_sulpher_dust` | `cosmos:ashed_sulpher_stone` |   | with Mekanism |
| 2 x `cosmos:sulpher_dust` | Sulphur Crystal |   | with Mekanism |
| 2 x `mekanism:dust_sulfur` | Sulphur Crystal |   | with Mekanism |
| 4 x `mekanism:bio_fuel` | `biomancy:flesh_bits` |   | with Mekanism, with Biomancy |
| 4 x `mekanism:bio_fuel` | `biomancy:flesh_bits` |   | with Mekanism, with Biomancy |
| 4 x `mekanism:bio_fuel` | `bloblings:rawblobcut` |   | with Bloblings, with Mekanism |
| 4 x `mekanism:bio_fuel` | `bloblings_genesis:rawblobcut` |   | with Bloblings Genesis, with Mekanism |

## Mekanism enriching

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Sterile Culture Carrier (`bons_space_program:sterile_carrier`) | `biomancy:organic_matter` |   | with Mekanism, with Biomancy |

## Mekanism reaction

| Result | Ingredients | Notes | Condition |
| --- | --- | --- | --- |
| Aetheric Culture (`bons_space_program:aetheric_culture`) | Aetheric Meteor Sample, 250 mB `#minecraft:water`, 100 mB gas `mekanism:oxygen` | 200 ticks | with Mekanism, without Biomancy |
| Cinder Culture (`bons_space_program:cinder_culture`) | Cinder Meteor Sample, 250 mB `#minecraft:water`, 100 mB gas `mekanism:oxygen` | 200 ticks | with Mekanism, without Biomancy |
| Pelagic Culture (`bons_space_program:pelagic_culture`) | Pelagic Meteor Sample, 250 mB `#minecraft:water`, 100 mB gas `mekanism:oxygen` | 200 ticks | with Mekanism, without Biomancy |
