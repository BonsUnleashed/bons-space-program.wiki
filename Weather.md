Every Cosmic Horizons world has its own weather. It does not share the Overworld's rain.

## What happens where

Dust storms, dust devils and sheet lightning on Mars, acid rain on Venus, ice storms on Glacio, diamond rain on Uranus and Neptune, squalls and lightning on the gas giants. A storm is announced a few seconds ahead on the action bar.

The timings below are the defaults of the settings. A server can change every row.

| World | Event | Default timing |
| --- | --- | --- |
| [The Moon](The-Moon) | Meteor shower | every 60 min to 120 min, lasting 2 min to 5 min |
| [The Moon](The-Moon) | Quake | every 30 min to 90 min, lasting 2 s to 4 s |
| [Mercury](Mercury) | Meteor shower | every 60 min to 120 min, lasting 2 min to 5 min |
| [Mercury](Mercury) | Quake | every 30 min to 90 min, lasting 2 s to 4 s |
| [Venus](Venus) | Storm | clear for 10 min to 30 min, then a storm of 2 min to 6 min |
| [Venus](Venus) | Lightning in a storm | a bolt every 3 s to 10 s, seen only by you, no damage |
| [Mars](Mars) | Dust storm | clear for 20 min to 60 min, then a dust storm of 4 min to 10 min |
| [Mars](Mars) | Lightning in a storm | a bolt every 2 s to 8 s, seen only by you, no damage (sheet lightning, silent) |
| [Jupiter](Jupiter) | Squall | clear for 15 min to 40 min, then a squall of 80 s to 3 min |
| [Jupiter](Jupiter) | Lightning in the clouds | a bolt every 5 s to 20 s, seen only by you, no damage |
| [Europa](Europa) | Meteor shower | every 60 min to 120 min, lasting 2 min to 5 min |
| [Saturn](Saturn) | Squall | clear for 20 min to 50 min, then a squall of 80 s to 3 min |
| [Saturn](Saturn) | Lightning in the clouds | a bolt every 15 s to 45 s, seen only by you, no damage |
| [Uranus](Uranus) | Storm | clear for 8 min to 25 min, then a storm of 3 min to 8 min |
| [Uranus](Uranus) | Lightning in the clouds | a bolt every 30 s to 1.5 min, seen only by you, no damage |
| [Neptune](Neptune) | Storm | clear for 8 min to 25 min, then a storm of 3 min to 8 min |
| [Neptune](Neptune) | Lightning in the clouds | a bolt every 10 s to 30 s, seen only by you, no damage |
| [Glacio](Glacio) | Storm | clear for 7 min to 20 min, then a storm of 3 min to 8 min |
| [J-1407b](J-1407b) | Squall | clear for 15 min to 40 min, then a squall of 80 s to 3 min |
| [J-1407b](J-1407b) | Lightning in the clouds | a bolt every 7.5 s to 25 s, seen only by you, no damage |
| [J-1900](J-1900) | Meteor shower | every 60 min to 120 min, lasting 2 min to 5 min |

## What a storm does

- A storm counts as rain or snow for the game. Snow settles on Glacio and fires go out.
- On Venus the rain is Ad Astra's acid rain, in these biomes: `cosmos:ashed_lands`, `cosmos:scorching_lands`. It hurts. A ship's roof keeps it off the crew.
- A dust storm on Mars has no precipitation: fog and dust.
- A squall on a gas giant has no precipitation and touches nothing. The fog thickens and lightning is more frequent.
- Lightning on the gas giants and inside storms is a flash and thunder only. It starts no fire, does no damage and only you see your bolts.
- Meteor showers and quakes are sight and sound only. Nothing reaches the ground.

`/weather`, run inside one of these worlds, sets that world's storm.

## Commands for operators

`/spaceprogram weather` shows and sets the weather of each world. See [Commands](Commands).

## Settings

The server side:

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `planet_weather` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Server. Every Cosmic Horizons world gets its own weather instead of sharing the Overworld's rain. Worlds in `planet_weather_cycles` run their own storm cycle, saved with the world. A storm is announced 10 seconds ahead on the action bar. Storms count as rain or snow for the game. `/weather` run inside such a world sets its storm. |
| `planet_weather_cycles` | `config/bons_space_program-common.toml` | `[compat]` | `cosmos:venuslands=storm,12000-36000,2400-7200`, ... (5 entries, see the lists at the end) | Storm cycles, as "dimension=kind,clearMin-clearMax,stormMin-stormMax" in ticks. Kind `storm` is precipitation, `dust` is a dust storm with no precipitation, `clear` is never. |
| `planet_weather_namespaces` | `config/bons_space_program-common.toml` | `[compat]` | `["cosmos"]` | Dimension namespaces whose worlds stop sharing the Overworld's weather. Worlds not listed in `planet_weather_cycles` stay clear. |
| `planet_squall_cycles` | `config/bons_space_program-common.toml` | `[compat]` | `cosmos:jupiterlands=squall,18000-48000,1600-3600`, ... (3 entries, see the lists at the end) | Server. Dry storms on gas giants, as "dimension=squall,clearMin-clearMax,squallMin-squallMax" in ticks. A squall has no precipitation and touches nothing. The fog thickens and lightning is more frequent while it blows. |
| `planet_sky_events` | `config/bons_space_program-common.toml` | `[compat]` | `cosmos:earth_moon=shower,72000-144000,2400-6000,0.35`, ... (6 entries, see the lists at the end) | Server. Meteor showers and quakes, as "dimension=shower,gapMin-gapMax,lengthMin-lengthMax[,impactChance]" or "dimension=quake,gapMin-gapMax,lengthMin-lengthMax" in ticks. Sight and sound only, nothing reaches the ground. An entry for Pluto is refused. |
| `gas_giant_lightning` | `config/bons_space_program-common.toml` | `[compat]` | `cosmos:jupiterlands=100-400`, ... (5 entries, see the lists at the end) | Server. Lightning in the gas giants' clouds, as "dimension=min-max" ticks between two bolts a player sees. Visual only: a flash and thunder, no fire and no damage, seen only by that player. Empty turns it off. |
| `storm_lightning` | `config/bons_space_program-common.toml` | `[compat]` | `["cosmos:venuslands=60-200", "cosmos:marslands=40-160,sheet"]` | Server. Lightning inside a world's own storm, as "dimension=min-max[,sheet]". Visual only. `sheet` is a silent flash inside the haze. The default gives Venus forked lightning and Mars sheet lightning. |
| `storm_biome_lightning` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Server. In the gas giants' belts and great storms lightning strikes three times as often. |
| `acid_rain_ship_shelter` | `config/bons_space_program-common.toml` | `[compat]` | `true` | A Valkyrien Skies ship's roof shelters from Ad Astra's acid rain on Venus. |

Each effect you see or hear has its own client switch:

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `planet_weather_visuals` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Draws each world's storm with Cosmic Horizons' own weather textures and sounds, and Mars dust storms as fog and dust particles. |
| `storm_fronts` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. A storm arrives as a wall of haze from upwind over the last minute before it starts. |
| `storm_voices` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Storm sounds: howling dust, hissing ice grains, ringing diamond rain, hissing acid. |
| `storm_aftermath` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Haze and settling dust after a dust storm, steaming rocks after an acid storm. |
| `squall_visuals` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. The look and sound of a squall on Jupiter, Saturn or J-1407b. |
| `sheet_lightning_flashes` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. The sheet flashes of `storm_lightning` light up the haze. |
| `venus_violet_lightning` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Lightning bolts on Venus are violet. |
| `dust_devils` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Dust devils wander Mars' surface, more of them before a dust storm. Never in the Hollows. |
| `meteor_showers` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. The streaks and rare low impacts of the meteor showers in `planet_sky_events`. |
| `quake_effects` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. A quake's thump and the dust and pebbles that fall from nearby slopes. |
| `planet_camera_shake` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Quakes and near impacts shake the view. This needs two other mods and does nothing without them. |
| `height_wind` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. On the gas giants the wind rises in pitch as you climb. Mars' canyons funnel it into a howl. |

## Not weather, but in the air

The game also announces a bloom on some worlds with these messages. This wiki does not document what starts a bloom.

| World | Message |
| --- | --- |
| Venus | Venus is in bloom: pollen in the haze, every pitcher pod ripe. |
| Jupiter | Jupiter's colonies are in bloom. |
| Europa | Europa's ocean is in bloom: the water is full of light. |
| Saturn | Saturn's colonies are in bloom. |
| Uranus | Uranus' colonies are in bloom. |
| Neptune | Neptune's colonies are in bloom. |
| Glacio | Glacio is in bloom: spores over the snow, every frost cap pod ripe. |
| J-1407b | J-1407b's colonies are in bloom. |
| J-1900 | J-1900's crusts are in bloom: sparks over the nickel. |
