The gas scoop turns the gas of a gas world into liquid.

Place it while looking toward the gas: the intake faces the way you look. On a gas world it turns the gas up to 3 blocks ahead into liquid, with a base rate of 10 mB per tick for 32 FE per tick. Yield varies by gas. It also works on a ship flying through the clouds.

Pipe the liquid out of any other side; feed energy into any side. An empty-hand right-click or Jade shows its status and the gas ahead.

Jupiter: hydrogen, helium, ammonia. Saturn: hydrogen, fluorine, boron. Uranus: methane, nitrogen, icy vapour (water). Neptune: methane, ammonia, icy vapour. J-1407b: argon, fluorine, boron.

**Steel from the clouds**

On Saturn or J-1407b collect boron. At standard settings it gives 13 mB every five ticks. Two full cycles supply the 25 mB needed with one iron ingot in a heated Create basin for one Ad Astra steel ingot. Drain the old fluid before changing gas.

With Create, in a basin (JEI shows each recipe): methane makes rocket fuel, more with oxygen; hydrogen and fluorine make rocket fuel; helium and an ice shard make cryo fuel; nitrogen and water make blue ice; argon and redstone make glowstone; ammonia pressed into bone meal makes more.

## Recipe

- Crafting: 4 x `#ad_astra:steel_plates`, `ad_astra:fan`, 2 x `ad_astra:gas_tank`, `ad_astra:steel_tank`, `ad_astra:etrionic_capacitor`. Gives Gas Scoop.

## What each gas becomes

The default list of the setting `yields`:

| Gas block | Fluid it becomes | Yield factor |
| --- | --- | --- |
| `cosmos:hydrogen` | `#forge:hydrogen` | 1 |
| `cosmos:methane` | `bons_space_program:methane` | 1 |
| `cosmos:helium` | `bons_space_program:helium` | 1 |
| `cosmos:ammonia` | `bons_space_program:ammonia` | 1 |
| `cosmos:flourine` | `bons_space_program:fluorine` | 1 |
| `cosmos:nitrogen` | `bons_space_program:nitrogen` | 1 |
| `cosmos:argon` | `bons_space_program:argon` | 1 |
| `cosmos:vapour` | `minecraft:water` | 1 |
| `cosmos:boron` | `bons_space_program:boron` | 0.25 |

The liquids of this mod are Liquid Ammonia, Liquid Argon, Liquid Boron, Liquid Fluorine, Liquid Helium, Liquid Methane and Liquid Nitrogen. Each has a bucket.

## Recipes that use the gases

- Create compacting: 250 mB `#forge:ammonia`, `minecraft:bone_meal`. Gives 3 x `minecraft:bone_meal`. Only with Create, without Immersive Engineering.
- Create compacting: 250 mB `#forge:ammonia`, `minecraft:bone_meal`. Gives 4 x `immersiveengineering:fertilizer`. Only with Create, with Immersive Engineering.
- Create compacting: 250 mB `#forge:fluorine`, `minecraft:calcite`. Gives 2 x `mekanism:fluorite_gem`. Only with Create, with Mekanism.
- Create compacting: 250 mB `#forge:nitrogen`, 1000 mB `minecraft:water`. Gives `minecraft:blue_ice`. Only with Create.
- Create mixing: 250 mB `#forge:ammonia`, 750 mB `minecraft:water`. Gives 1000 mB of fluid `sliceanddice:fertilizer`. Only with Create, with Slice and Dice.
- Create mixing: 250 mB `#forge:argon`, `minecraft:redstone`. Gives 2 x `minecraft:glowstone_dust`. Only with Create.
- Create mixing: 250 mB `#forge:fluorine`, 250 mB `#forge:hydrogen`. Gives 500 mB of fluid `ad_astra:fuel`. (heat: heated) Only with Create.
- Create mixing: 250 mB `#forge:helium`, `ad_astra:ice_shard`. Gives 250 mB of fluid `ad_astra:cryo_fuel`. Only with Create.
- Create mixing: 250 mB `#forge:methane`, 250 mB `minecraft:water`. Gives 500 mB of fluid `mekanism:hydrogen`. (heat: heated) Only with Create, with Mekanism.
- Create mixing: 500 mB `#forge:hydrogen`, 250 mB `#forge:oxygen`. Gives 500 mB of fluid `minecraft:water`. Only with Create.
- Create mixing: 500 mB `#forge:methane`, 250 mB `#forge:oxygen`. Gives 1000 mB of fluid `ad_astra:fuel`. (heat: superheated) Only with Create.
- Create mixing: 500 mB `#forge:methane`. Gives 500 mB of fluid `ad_astra:fuel`. (heat: heated) Only with Create.
- Create mixing: `minecraft:iron_ingot`, 25 mB `#forge:boron`. Gives `ad_astra:steel_ingot`. (heat: heated) Only with Create, if the item `bons_space_program:boron_bucket` exists.

All 13 of these recipes need Create. Without it, no recipe of this mod uses the liquids of the scoop.

## Uses that need no recipe

Hydrogen and water are useful with the required mods alone. Hydrogen is the fuel of the Powerful thruster, which burns it with oxygen, and of the Thruster Fuel Injector. A scoop beside either one fills it. Water from icy vapour fills an Air thruster for thin air and for space, and Ad Astra's Oxygen Loader makes oxygen from it. The other seven gases are only used by the recipes above.

## Status messages

An empty-hand right-click, or Jade, shows one of these:

- idle
- scooping
- no gas ahead
- nothing to scoop from this block
- needs energy
- tank full (or holds another fluid)
- the intake faces the hull
- switched off in the config
- empty
- Scoop: ...
- Gas: ...

## Where to scoop

Every gas giant has fuel decks, and a site in its cloud band holds a chart to the nearest one. See [Structures and sites](Structures-and-sites). The advancement Gas Giant Harvest is for scooping gas from a gas world.

## Settings

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `enabled` | `config/bons_space_program-common.toml` | `[scoop]` | `true` | Turns the gas scoop on or off. |
| `mb_per_tick` | `config/bons_space_program-common.toml` | `[scoop]` | `10` | Fluid made per tick at full rate, in mB. |
| `fe_per_tick` | `config/bons_space_program-common.toml` | `[scoop]` | `32` | Energy used per tick while scooping. 0 is free. |
| `energy_capacity` | `config/bons_space_program-common.toml` | `[scoop]` | `32000` | Energy buffer of the scoop. |
| `tank_mb` | `config/bons_space_program-common.toml` | `[scoop]` | `8000` | Tank size in mB. |
| `reach` | `config/bons_space_program-common.toml` | `[scoop]` | `3` | How far ahead, in blocks, the scoop looks for gas. |
| `push_mb_per_tick` | `config/bons_space_program-common.toml` | `[scoop]` | `200` | Most fluid pushed into neighbouring tanks per tick, in mB. |
| `yields` | `config/bons_space_program-common.toml` | `[scoop]` | `cosmos:hydrogen=#forge:hydrogen`, ... (9 entries, see the lists at the end) | What each gas block yields, as "block=fluid" or "block=#fluid_tag", with an optional "*multiplier". |
| `preferred_fluid_namespaces` | `config/bons_space_program-common.toml` | `[scoop]` | `["mekanism", "ad_astra"]` | For a "#tag" yield: which mod's fluid is preferred, first match first. |
