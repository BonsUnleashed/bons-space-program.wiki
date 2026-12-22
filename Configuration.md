The mod writes its settings files the first time the game starts with it.

| File | Where | Applies to |
| --- | --- | --- |
| `bons_space_program-common.toml` | `config` | server and clients, each reads its own copy |
| `bons_space_program-server.toml` | the world's `serverconfig` folder | one world. Forge sends it to the clients at login |
| `bons_space_program-client.toml` | `config` | one client |
| `bons_space_program-species7-common.toml` | `config` | wildlife on the horizon and Sky Leviathans |
| `bons_space_program-species7-client.toml` | `config` | wildlife on the horizon, client side |

A copy of the server file in `defaultconfigs` becomes the starting point for new worlds, as with any Forge mod.

How this page was made: the key names are checked against this build's code each time the wiki is generated. The defaults and ranges were checked against the mod's source when the page was written. The descriptions are written for this wiki. A key marked "Client" only matters on a client, and "Server" only on a server.

Every key on this page was found in this build, and the build has no key that this page leaves out.

## Settings worth knowing

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `removed_dimension_namespaces` | `config/bons_space_program-common.toml` | `[compat]` | `[]` | Dimensions of the listed namespaces are not loaded, in new and existing worlds. `["ad_astra"]` removes Ad Astra's own planets and orbits, with everything built there, and space travel then uses Cosmic Horizons only. Ad Astra's machines and items stay. Emptying the list brings the dimensions back. Takes effect at world load. |
| `ship_landing_mode` | `serverconfig/bons_space_program-server.toml` | `[ships.Landing]` | `HISTORY` | How a ship lands on a planet. `HISTORY`: where it last launched from that planet, and the first time a spot at `ship_first_landing_spawn_range` from 0, 0. `PLAYER_MENU`: the nearest player aboard picks the spot in Cosmic Horizons' landing menu. `AUTO_HISTORY`: the menu when a player is aboard, otherwise history. |
| `return_without_card` | `config/bons_space_program-common.toml` | `[cargo]` | `true` | A shipment that cannot be delivered comes back to the card's recovery home pad or the launch site. Off brings back Ad Astra's explosion. |
| `acid_rain_ship_shelter` | `config/bons_space_program-common.toml` | `[compat]` | `true` | A Valkyrien Skies ship's roof shelters from Ad Astra's acid rain on Venus. |
| `suit_hud_air_and_temperature` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `true` | Client. Under the suit's oxygen gauge, shows vacuum, bubble or air and the temperature. |
| `respawn_grace_seconds` | `config/bons_space_program-common.toml` | `[life_support.atmosphere]` | `10` | Seconds without air or temperature damage after a login or respawn in one of those worlds. 0 turns it off. |
| `liquid_ocean_dimensions` | `config/bons_space_program-common.toml` | `[life_support.atmosphere]` | `["cosmos:europa_lands"]` | Airless dimensions whose water never freezes from the cold. The default is Europa, for its ocean. |
| `atmospheres` | `config/bons_space_program-common.toml` | `[life_support.atmosphere]` | `cosmos:solar_system=none,-270`, ... (18 entries, see the lists at the end) | One row per dimension, as "dimension=air,temperature". Air is `none` or `breathable`, the temperature is in degrees Celsius. |

## The common file

### Common `[ships]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `show_entering_planet_hint` | `true` |   | Tells a player near a planet how far away the point of entry is. |
| `disable_lod_warning` | `false` |   | Turns off the chat warning that appears when Valkyrien Skies' `lodDetail` is below 4096. |
| `supressess_press_y_hint` | `false` |   | Hides Cosmic Horizons' "Press Y to open GUI" hint. |
| `supressess_unlock_hint` | `true` |   | Hides Cosmic Horizons' "/unlock" hint after a change of dimension. |
| `vs_real_height_range` | `true` |   | Gives Valkyrien Skies the real build height of the Cosmic Horizons worlds, so ships collide with terrain and builds at every height there. False limits ship collision to y -64 to 319 in those worlds. Read once at game start. Use the same value on the server and every client. |

### Common `[compat]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `quiet_cosmic_debug_log` | `true` |   | Silences a leftover Cosmic Horizons debug line that is logged many times a second while a player holds a titanium sword. |
| `scope_far_plane` | `true` |   | Client. Keeps Cosmic Horizons' very far camera plane inside its own dimensions, so clouds and water reflections in other dimensions are drawn as usual. |
| `gate_cosmic_block_scans` | `true` |   | Client. Skips Cosmic Horizons' projector, detonator ray and power line render scans while none of those blocks is loaded nearby. |
| `removed_dimension_namespaces` | `[]` |   | Dimensions of the listed namespaces are not loaded, in new and existing worlds. `["ad_astra"]` removes Ad Astra's own planets and orbits, with everything built there, and space travel then uses Cosmic Horizons only. Ad Astra's machines and items stay. Emptying the list brings the dimensions back. Takes effect at world load. |
| `acid_only_on_venus` | `true` |   | Cosmic Horizons' sulphuric acid deletes neighbouring blocks only on Venus. Acid carried elsewhere in a bucket does not eat blocks. |
| `guard_empty_coordinate_warp` | `true` |   | Cosmic Horizons' rocket coordinate warp does nothing, with a chat hint, when the typed coordinates did not reach the server. Without this it sends the rocket to 0, 0, 0. |
| `rocket_drops_item` | `true` |   | A Cosmic Horizons rocket that is destroyed drops its rocket item with its engine tier. |
| `skip_render_copies` | `true` |   | Client. The sky and planet renderer reads Cosmic Horizons' planet data directly instead of copying it every frame. Same picture, less work. |
| `dh_no_distant_generation_in` | `cosmos:solar_system`, ... (4 entries, see the lists at the end) |   | Dimensions in which Distant Horizons does no distant terrain generation. The default is the four star systems, which are empty. What players build there is still shown from loaded chunks. Takes effect at world load. |
| `skip_entity_save_in_gravity_hook` | `true` |   | Performance fix for Cosmic Horizons' zero-gravity check on dropped items, minecarts and lit TNT. Same behaviour. |
| `ad_astra_rockets_to_cosmic_planets` | `true` |   | Ad Astra rockets fly to the Cosmic Horizons planets: the planet menu at y 600 lists the 13 planets and the rocket lands there by lander. False lists Earth only. Takes effect at the next data reload. |
| `ad_astra_dry_landing` | `true` |   | An Ad Astra lander that arrives on a Cosmic Horizons planet away from the player's own launch spot comes down on the nearest dry ground. |
| `dry_landing_search_radius` | `512` | 32 to 2048 | How far, in blocks, the dry landing search may move the lander. |
| `dh_no_rendering_in` | `[]` |   | No longer applied. A dimension listed here is only reported in the log. |
| `lander_crash_keeps_cargo` | `true` |   | A crashing Ad Astra lander still explodes, but its rocket item and cargo are left in a chest in the crater and the passenger is told where. |
| `sulfur_creeper_drain_by_distance` | `true` |   | An exploding Ad Astra sulfur creeper drains a suited player's oxygen by distance and line of sight, not a fixed amount through walls. |
| `ad_astra_mobs_despawn` | `true` |   | Ad Astra's moglers, zombified moglers, pygros and pygro brutes despawn like other monsters when no player is near, unless they are named, bred or placed by a structure. |
| `distributor_rebuild_on_load` | `true` |   | A running Ad Astra oxygen distributor rebuilds its air bubble on its first tick after it was loaded or moved, not up to 5 seconds later. |
| `distributor_fixed_oxygen_use` | `true` |   | For Ad Astra before 1.15.21: the oxygen distributor uses the amount of oxygen its screen shows. Ad Astra 1.15.21 does this itself and the switch then does nothing. |
| `star_crawler_pounce` | `true` |   | Ad Astra's star crawlers leap at a target 2 to 4 blocks away. |
| `planet_mob_variants` | `true` |   | Planet variants of Ad Astra mobs: glacian rams on Pluto have more health and some armour, moglers on Venus set what they hit on fire for 3 seconds. |
| `structure_boss_bars` | `true` |   | The five bosses of Ad Astra: More Structures show a boss bar to players within 48 blocks who can see them. No stat changes. |
| `ad_astra_fast_paths` | `true` |   | Skips Ad Astra's per-entity air, temperature and gravity checks where the answer is already known for the whole dimension. Same results. |
| `ad_astra_sync_on_change` | `true` |   | Ad Astra's oxygen, temperature and gravity values are sent to a player when they change, and at least every 5 seconds, not four times a second. |
| `ad_astra_join_gravity_fix` | `true` |   | Client. Uses normal gravity and air until Ad Astra's first planet data arrives after joining a world. |
| `solar_power_overrides` | `cosmos:solar_system=32`, ... (4 entries, see the lists at the end) |   | Energy per tick that Ad Astra solar panels make in the listed dimensions, as "dimension=FE". The default gives the four star systems 32. |
| `planet_gravity_spares_flyers` | `true` |   | Cosmic Horizons' planet gravity leaves flying mobs alone, so they do not rise without end on low-gravity planets. |
| `planet_gravity_spared_entities` | `[]` |   | More entity ids, as "namespace:path", that planet gravity leaves alone. Needs `planet_gravity_spares_flyers`. |
| `gate_cosmic_gravity_hooks` | `true` |   | Skips Cosmic Horizons' planet gravity code in dimensions that have no planet gravity. Same behaviour. |
| `cosmic_arrow_ground_flag` | `true` |   | Performance fix for Cosmic Horizons' arrow gravity check. Same behaviour. |
| `cosmic_ticker_sync_skip` | `true` |   | Stops Cosmic Horizons from resending a player's whole variable set every tick while the planet menu is closed. |
| `planet_weather` | `true` |   | Server. Every Cosmic Horizons world gets its own weather instead of sharing the Overworld's rain. Worlds in `planet_weather_cycles` run their own storm cycle, saved with the world. A storm is announced 10 seconds ahead on the action bar. Storms count as rain or snow for the game. `/weather` run inside such a world sets its storm. |
| `planet_weather_cycles` | `cosmos:venuslands=storm,12000-36000,2400-7200`, ... (5 entries, see the lists at the end) |   | Storm cycles, as "dimension=kind,clearMin-clearMax,stormMin-stormMax" in ticks. Kind `storm` is precipitation, `dust` is a dust storm with no precipitation, `clear` is never. |
| `planet_weather_namespaces` | `["cosmos"]` |   | Dimension namespaces whose worlds stop sharing the Overworld's weather. Worlds not listed in `planet_weather_cycles` stay clear. |
| `planet_weather_visuals` | `true` |   | Client. Draws each world's storm with Cosmic Horizons' own weather textures and sounds, and Mars dust storms as fog and dust particles. |
| `mekanism_gas_into_ad_astra` | `true` |   | Ad Astra's oxygen loader and oxygen distributor accept Mekanism oxygen gas straight from pressurized tubes. |
| `space_fauna` | `false` |   | Creatures appear around each player in the star systems, at the player's own altitude. Off by default. |
| `space_fauna_dimensions` | `cosmos:solar_system`, ... (4 entries, see the lists at the end) |   | Dimensions of the star system creature spawner. |
| `space_fauna_species` | `bons_space_program:orbit_shoal,12,3,6,50`, ... (3 entries, see the lists at the end) |   | Species of that spawner, as "entity,cap,groupMin,groupMax,chancePercent". |
| `space_fauna_interval_ticks` | `200` | 20 to 24000 | Ticks between two spawn rounds of that spawner. |
| `space_fauna_despawn_distance` | `128` | 64 to 512 | Distance from every player beyond which the spawner's own creatures are removed. |
| `lunarian_cartographer_map` | `true` |   | Lunarian cartographers sell a map to the nearest Moon dungeon at level 2. Only Lunarians that reach level 2 afterwards get the trade. Read at start-up. |
| `wildfire_spawn_rules` | `true` |   | With Friends and Foes: its Wildfire spawns on the ground, and a natural Wildfire is rare and limited by the three keys below. |
| `wildfire_natural_dimensions` | `["cosmos:venuslands"]` |   | Worlds where a Wildfire may spawn naturally. |
| `wildfire_natural_cooldown_ticks` | `6000` | 0 to 240000 | Ticks after a natural Wildfire before the next one may spawn in the same world. |
| `wildfire_natural_spacing_blocks` | `96` | 0 to 512 | No natural Wildfire spawns within this many blocks of a living one. |
| `space_suit_counts_as_gold` | `true` |   | Armour in the item tag `bons_space_program:piglin_neutral_armor` counts as gold armour for piglins and pygros. Pygro brutes ignore it. |
| `lunarian_cure` | `true` |   | A corrupted Lunarian under Weakness can be cured with a golden apple, like a zombie villager. |
| `lunarian_trader_at_launch_pads` | `true` |   | Ad Astra's Lunarian wandering trader visits more often when a player stands within 48 blocks of an Ad Astra launch pad. |
| `lunarian_new_trades` | `true` |   | Adds Lunarian trades for suit parts and oxygen gear, and buys planet stones and nickel. Only Lunarians that reach a level afterwards get them. Read at start-up. |
| `phantom_day_rule` | `true` |   | Phantoms never spawn naturally by day in the Cosmic Horizons worlds. |
| `spawn_light_prefilter` | `true` |   | The natural spawner tests a mob's own light rule before building it, for the mobs in the list below. Same spawns, less wasted work. |
| `spawn_light_prefilter_entities` | `["ad_astra:glacian_ram=animal", "minecraft:blaze=monster", "fowlplay:penguin=animal"]` |   | Mobs for that test, as "entity=animal" or "entity=monster". |
| `acid_rain_ship_shelter` | `true` |   | A Valkyrien Skies ship's roof shelters from Ad Astra's acid rain on Venus. |
| `gas_giant_lightning` | `cosmos:jupiterlands=100-400`, ... (5 entries, see the lists at the end) |   | Server. Lightning in the gas giants' clouds, as "dimension=min-max" ticks between two bolts a player sees. Visual only: a flash and thunder, no fire and no damage, seen only by that player. Empty turns it off. |
| `gas_giant_layered_fog` | `true` |   | Client. In the gas giants the fog closes in and darkens below each cloud deck. |
| `moon_surface_lifeless` | `true` |   | On the Moon no mob spawns naturally where it can see the sky. Caves and dungeons keep their monsters. Spawners, eggs and commands work as before. |
| `dh_lod_glow_min_light` | `2` | 0 to 15 | Client, with Distant Horizons. Blocks that give off less light than this are drawn as plain ground in the far terrain. 0 or 1 leaves Distant Horizons' own rule. Takes effect at the next game start. |
| `oculus_shader_patch_cache` | `true` |   | Client. A fix for Oculus 1.8.0 that shortens the wait at a world change when a shader pack is on. |
| `stall_sampler_ms` | `2000` | 0 to 600000 | Server. A tick that runs longer than this many milliseconds is sampled and logged once, so a freeze names its cause. 0 turns it off. |
| `dh_lod_hidden_blocks` | `cosmos:ammonia`, ... (24 entries, see the lists at the end) |   | Client, with Distant Horizons. Blocks left out of its far terrain. The default is everything the gas giants are made of. |
| `dh_lod_plant_glow` | `false` |   | Client, with Distant Horizons. Whether this mod's small glowing plants glow in the far terrain. They always glow near you. |
| `storm_lightning` | `["cosmos:venuslands=60-200", "cosmos:marslands=40-160,sheet"]` |   | Server. Lightning inside a world's own storm, as "dimension=min-max[,sheet]". Visual only. `sheet` is a silent flash inside the haze. The default gives Venus forked lightning and Mars sheet lightning. |
| `venus_violet_lightning` | `true` |   | Client. Lightning bolts on Venus are violet. |
| `sheet_lightning_flashes` | `true` |   | Client. The sheet flashes of `storm_lightning` light up the haze. |
| `gas_giant_sky_veil` | `true` |   | Client. Inside the gas giants a veil in the fog's colour covers the starry sky, thicker as you sink. |
| `gas_giant_sky_veil_strength` | `1.0` | 0.0 to 4.0 | How thick that veil is above the horizon. 0 is no veil. |
| `gas_giant_sky_veil_below` | `1.0` | 0.0 to 1.0 | How opaque that veil is below the horizon. 1 hides every star there. |
| `air_motes` | `true` |   | Client. Small drifting particles that belong to each biome, such as dust on the Moon, ice crystals on Uranus and Neptune and marine snow in Europa's ocean. Follows the Particles setting. |
| `lightning_blooms` | `true` |   | Client. When a bolt lands in a gas giant, spore colony blocks within 32 blocks flare and shed sparks for a second. |
| `small_life` | `true` |   | Client. Small life drawn as particles, never entities: gnats, mites, midges and fleas on some worlds. |
| `planet_squall_cycles` | `cosmos:jupiterlands=squall,18000-48000,1600-3600`, ... (3 entries, see the lists at the end) |   | Server. Dry storms on gas giants, as "dimension=squall,clearMin-clearMax,squallMin-squallMax" in ticks. A squall has no precipitation and touches nothing. The fog thickens and lightning is more frequent while it blows. |
| `planet_sky_events` | `cosmos:earth_moon=shower,72000-144000,2400-6000,0.35`, ... (6 entries, see the lists at the end) |   | Server. Meteor showers and quakes, as "dimension=shower,gapMin-gapMax,lengthMin-lengthMax[,impactChance]" or "dimension=quake,gapMin-gapMax,lengthMin-lengthMax" in ticks. Sight and sound only, nothing reaches the ground. An entry for Pluto is refused. |
| `storm_biome_lightning` | `true` |   | Server. In the gas giants' belts and great storms lightning strikes three times as often. |
| `storm_fronts` | `true` |   | Client. A storm arrives as a wall of haze from upwind over the last minute before it starts. |
| `storm_voices` | `true` |   | Client. Storm sounds: howling dust, hissing ice grains, ringing diamond rain, hissing acid. |
| `storm_aftermath` | `true` |   | Client. Haze and settling dust after a dust storm, steaming rocks after an acid storm. |
| `squall_visuals` | `true` |   | Client. The look and sound of a squall on Jupiter, Saturn or J-1407b. |
| `height_wind` | `true` |   | Client. On the gas giants the wind rises in pitch as you climb. Mars' canyons funnel it into a howl. |
| `dust_devils` | `true` |   | Client. Dust devils wander Mars' surface, more of them before a dust storm. Never in the Hollows. |
| `meteor_showers` | `true` |   | Client. The streaks and rare low impacts of the meteor showers in `planet_sky_events`. |
| `quake_effects` | `true` |   | Client. A quake's thump and the dust and pebbles that fall from nearby slopes. |
| `planet_camera_shake` | `true` |   | Client. Quakes and near impacts shake the view. This needs two other mods and does nothing without them. |
| `charged_dust` | `true` |   | Client. On the Moon near sunrise and sunset the regolith glitters and a low glow hugs the horizon. |
| `lava_sea_breath` | `true` |   | Client. Mercury's lava spatters and booms. |
| `fumaroles` | `true` |   | Client. Steam vents on Mercury's terraces and on the chimneys of Mars' vent gardens. |
| `dawn_vapour` | `true` |   | Client. Thin vapour over sunlit ground on Mars, the Moon and Europa's ice shortly after sunrise. |
| `spore_fall` | `true` |   | Client. Once a day at dusk, spores fall for two minutes in Mars' Aeronos cathedral. Nothing grows from it. |
| `europa_plume_fountain` | `true` |   | Client. Particles at the foot of Europa's plumes. |
| `glacio_spring_steam` | `true` |   | Client. Steam over Glacio's warm springs. |
| `mars_basin_haze` | `true` |   | Client. A deeper haze on the floor of Mars' great basin. |

### Common `[life_support.atmosphere]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | Ad Astra's oxygen and temperature rules apply in the dimensions listed in `atmospheres`. |
| `atmospheres` | `cosmos:solar_system=none,-270`, ... (18 entries, see the lists at the end) |   | One row per dimension, as "dimension=air,temperature". Air is `none` or `breathable`, the temperature is in degrees Celsius. |
| `respawn_grace_seconds` | `10` | 0 to 600 | Seconds without air or temperature damage after a login or respawn in one of those worlds. 0 turns it off. |
| `liquid_ocean_dimensions` | `["cosmos:europa_lands"]` |   | Airless dimensions whose water never freezes from the cold. The default is Europa, for its ocean. |

### Common `[life_support.suits]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `cosmic_suits_hold_oxygen` | `true` |   | Cosmic Horizons' suit chestplates hold oxygen like Ad Astra's suits, and a full Cosmic Horizons suit counts as an Ad Astra space suit. |
| `steel_suit_tank_mb` | `1000` | 1 to 1000000 | Oxygen tank of the steel suit chestplate, in mB. |
| `titanium_suit_tank_mb` | `2000` | 1 to 1000000 | Oxygen tank of the titanium suit chestplate, in mB. |
| `nickel_suit_tank_mb` | `4000` | 1 to 1000000 | Oxygen tank of the nickel suit chestplate, in mB. |
| `ad_astra_suits_fly_in_space` | `true` |   | Ad Astra's space suits get Cosmic Horizons' zero-gravity suit thrust in its space worlds. |
| `suit_hud_air_and_temperature` | `true` |   | Client. Under the suit's oxygen gauge, shows vacuum, bubble or air and the temperature. |
| `cabin_hud_air_and_temperature` | `true` |   | Client. Without a full suit, shows the same two lines in airless worlds and on a ship. |

### Common `[life_support.ships]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `oxygen_bubbles_on_ships` | `true` |   | An Ad Astra oxygen distributor on a Valkyrien Skies ship keeps the people on that ship alive. |
| `carry_cabin_air` | `true` |   | A ship's cabin air and the gravity of its gravity normalizers go with it when it jumps to another world. |

### Common `[life_support.underground]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `depth_warmth_dimensions` | `["cosmos:marslands"]` |   | Dimensions whose temperature rises with depth below the surface. The default is Mars. |
| `depth_warmth_curve` | `["8=-65", "24=-10", "60=8", "120=15"]` |   | Points of that rise, as "depth=temperature": blocks below the surface and degrees Celsius. |
| `depth_warmth_fallback_surface_y` | `70` | -2048 to 2048 | Surface height used where the chunk is not loaded. |
| `depth_warmth_vent_below_y` | `-160` | -2048 to 2048 | Below this y, vent heat is added per block of depth. |
| `depth_warmth_vent_per_block` | `2.0` | 0.0 to 100.0 | Vent heat in degrees Celsius per block below `depth_warmth_vent_below_y`. |
| `depth_warmth_cap` | `45` | -300 to 1000 | Highest temperature that depth warmth gives, in degrees Celsius. |
| `breathable_biomes` | `["bons_space_program:mars_aeronos_cathedral"]` |   | Biomes with breathable air inside airless dimensions. The default is Mars' Aeronos cathedral. |

### Common `[life_support.arrivals]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `arrival_shield_seconds` | `90` | 0 to 600 | After a player arrives in a world, nothing can hurt or target them until their game is back in play there, then 3 seconds more, at most this many seconds. The void and /kill still apply. 0 turns it off. |
| `suit_warning` | `true` |   | A red warning on the action bar for a player without a full space suit with oxygen who is about to leave for space or stands in a world without air. |

### Common `[planets]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `sphere_collision` | `true` |   | You enter a planet when you touch the round planet, not a cube around it. Use the same value on the server and every client. |

### Common `[feed.fluids]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `fuels` | `#forge:lpg=1843`, ... (14 entries, see the lists at the end) |   | Liquid fuels the Thruster Fuel Injector burns, as "#fluid_tag=FE per mB" or "namespace:fluid=FE per mB". The first match wins. |
| `max_fluid_mb_per_tick` | `20` | 1 to 1000 | Most fuel burned per tick, in mB. |

### Common `[feed.energy]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `buffer_fe` | `32000` | 1000 to 10000000 | Energy the injector holds before it stops burning. |
| `max_output_fe_per_tick` | `8192` | 1 to 10000000 | Most energy pushed into adjacent blocks per tick, all faces together. |
| `power_any_neighbour` | `true` |   | Also powers every other adjacent block that accepts Forge Energy, after the thrusters and gyros have taken what they need. |
| `neighbour_denylist` | `[]` |   | Blocks never powered by that second pass: block ids or whole mod ids. |

### Common `[feed.kelvin]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | With Create: Clockwork installed: takes heat from its gas network when a duct connects to the injector. |
| `max_heat_joules_per_tick` | `20000.0` | 0.0 to 1.0E9 | Most heat taken from the gas per tick at full efficiency, in joules. |
| `fe_per_joule` | `0.15` | 0.0 to 100.0 | Forge Energy made per joule of heat taken. |
| `min_temperature` | `370.0` | 0.0 to 100000.0 | Gas colder than this many kelvin gives nothing. |
| `full_temperature` | `1820.0` | 1.0 to 100000.0 | Gas at or above this many kelvin is used at full efficiency. |

### Common `[stations]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | Space stations in the Cosmic Horizons star systems: the planet menu's "+" builds Ad Astra's station on a ring around the chosen planet. |
| `station_y` | `500` | -400 to 1400 | Height of the lowest layer of a station in the star system. |
| `clearance_blocks` | `300` | 160 to 4000 | Least distance between any station corner and any planet of the system. |
| `slot_spacing` | `64` | 40 to 512 | Distance between neighbouring station slots on a planet's ring. |
| `launch_pad` | `true` |   | Puts an Ad Astra launch pad on a new station. |
| `low_drop_over_stations` | `true` |   | A lander sent to one of these stations starts 14 blocks above it, not at y 600. |
| `orbit_rewrites` | `["minecraft:overworld=cosmos:solar_system"]` |   | Gives Ad Astra planet records a new orbit dimension, as "planet=orbit". The default sends Earth's stations to Sol's star system. |
| `star_systems_not_planets` | `true` |   | A star system with a station record still does not count as an Ad Astra planet for mob spawning and night skipping. |
| `keep_cosmic_floor` | `true` |   | Ad Astra never sends what falls out of a star system to one of its planets. |
| `no_space_muffler_in_star_systems` | `true` |   | Client. Ad Astra's space sound muffler stays off in the star systems. |
| `hide_unbuildable_station_button` | `true` |   | Client. The planet menu hides the station "+" where no station can be built. |

### Common `[cargo]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | An unmanned Ad Astra rocket that reaches the top of its flight delivers its cargo to the cargo pad its flight card names. |
| `return_without_card` | `true` |   | A shipment that cannot be delivered comes back to the card's recovery home pad or the launch site. Off brings back Ad Astra's explosion. |
| `drop_height` | `96` | 16 to 400 | A cargo lander appears this many blocks above its pad or landing ground. |
| `forced_chunk_ticks` | `2400` | 200 to 72000 | How long the landing chunk and an unmanned rocket's launch chunk stay loaded at most. Never less than 1200 in use. |
| `pad_push` | `true` |   | A cargo pad pushes what it holds into inventories on its sides and below it. |
| `soft_landing` | `true` |   | Cargo landers brake on their own and never explode. |
| `force_launch_chunk` | `true` |   | Keeps an unmanned rocket's chunk loaded from countdown to delivery. |

### Common `[scoop]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | Turns the gas scoop on or off. |
| `mb_per_tick` | `10` | 1 to 1000 | Fluid made per tick at full rate, in mB. |
| `fe_per_tick` | `32` | 0 to 100000 | Energy used per tick while scooping. 0 is free. |
| `energy_capacity` | `32000` | 100 to 10000000 | Energy buffer of the scoop. |
| `tank_mb` | `8000` | 1000 to 1000000 | Tank size in mB. |
| `reach` | `3` | 1 to 16 | How far ahead, in blocks, the scoop looks for gas. |
| `push_mb_per_tick` | `200` | 0 to 100000 | Most fluid pushed into neighbouring tanks per tick, in mB. |
| `yields` | `cosmos:hydrogen=#forge:hydrogen`, ... (9 entries, see the lists at the end) |   | What each gas block yields, as "block=fluid" or "block=#fluid_tag", with an optional "*multiplier". |
| `preferred_fluid_namespaces` | `["mekanism", "ad_astra"]` |   | For a "#tag" yield: which mod's fluid is preferred, first match first. |

### Common `[advancements]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `triggers` | `true` |   | Fires the Space Program tab's own advancement triggers. |
| `cabin_check_ticks` | `40` | 10 to 1200 | How often players are checked for the oxygenated cabin advancement, in ticks. |
| `warp_window_ticks` | `60` | 10 to 600 | Ticks after a Cosmic Horizons warp button in which the jump must happen to count. |
| `warp_min_distance` | `256` | 16 to 100000 | Blocks a warp must move the player, unless the dimension changes. |

### Common `[europa.spawning]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `glimmerfinWeight` | `12` | 0 to 1000 | Spawn weight of Glimmerfin schools under the ice ceiling. 0 is never. Weights apply at the next server start. |
| `rimeDrifterWeight` | `6` | 0 to 1000 | Spawn weight of Rime Drifter groups in open water. |
| `tidewingWeight` | `12` | 0 to 1000 | Spawn weight of single Tidewings in open water. |
| `ventcrawlerVentWeight` | `10` | 0 to 1000 | Spawn weight of Ventcrawlers on the sea floor of the vent biome. |
| `ventcrawlerFloorWeight` | `3` | 0 to 1000 | Spawn weight of Ventcrawlers on the plain sea floor. |
| `hollowLurkerWeight` | `4` | 0 to 1000 | Spawn weight of the Hollow Lurker. |
| `hollowLurkerCooldownSeconds` | `300` | 0 to 86400 | After a natural Hollow Lurker spawn, the next one waits this many seconds plus a random extra of up to as many. 0 is no time gate. |
| `hollowLurkerChance` | `8` | 1 to 100000 | Once the time gate is open, a valid Hollow Lurker placement succeeds 1 time in this number. |
| `hollowLurkerSpacing` | `128` | 0 to 512 | No natural Hollow Lurker spawns within this many blocks of another one. |
| `maxSkyLight` | `7` | 0 to 15 | Natural spawns of Europa's ocean life need sky light at or below this value. |

### Common `[europa.depth]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `glimmerfinMinY` | `20` | -64 to 320 | Lowest y for natural Glimmerfin spawns. |
| `glimmerfinMaxY` | `35` | -64 to 320 | Highest y for natural Glimmerfin spawns. |
| `rimeDrifterMinY` | `-24` | -64 to 320 | Lowest y for natural Rime Drifter spawns. |
| `rimeDrifterMaxY` | `30` | -64 to 320 | Highest y for natural Rime Drifter spawns. |
| `tidewingMinY` | `-16` | -64 to 320 | Lowest y for natural Tidewing spawns. |
| `tidewingMaxY` | `30` | -64 to 320 | Highest y for natural Tidewing spawns. |
| `ventcrawlerMinY` | `-64` | -64 to 320 | Lowest y for natural Ventcrawler spawns. |
| `ventcrawlerMaxY` | `-8` | -64 to 320 | Highest y for natural Ventcrawler spawns. |
| `hollowLurkerMinY` | `-48` | -64 to 320 | Lowest y for natural Hollow Lurker spawns. |
| `hollowLurkerMaxY` | `-6` | -64 to 320 | Highest y for natural Hollow Lurker spawns. |

### Common `[europa.behaviour]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `rimeDrifterSting` | `true` |   | Rime Drifter tendrils sting: Slowness, frost and a little freeze damage. |

### Common `[wildlife.director]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `herd_director` | `true` |   | Places a few herds around each player on the living worlds, in groups, and removes them when no player is near. Never on the Moon, Pluto, Mars' surface or in the star systems. |
| `herd_director_interval_ticks` | `200` | 20 to 72000 | Ticks between two rounds of the herd director. |
| `herd_director_cap_per_player` | `10` | 0 to 64 | Most herd animals around one player. |
| `herd_director_world_cap` | `120` | 0 to 2048 | Most herd animals loaded in one world. |
| `herd_director_despawn_distance` | `128` | 32 to 512 | A herd animal with no player within this many blocks is removed, unless it is named, tamed, leashed, saddled or ridden. |
| `herd_director_herds` | `cosmos:saturn_lands,bons_space_program:cathedral_ray,6,3,3,25`, ... (17 entries, see the lists at the end) |   | The herds, as "world,animal,cap,group min,group max,chance". An animal is only placed in a biome whose spawn list names it. |

### Common `[wildlife.herds]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `elders` | `true` |   | One animal in each herd of three or more is an elder: larger, and the herd follows it. |
| `calves` | `true` |   | One herd member in five is born young. |
| `colonies` | `true` |   | Veilkits and Thimblemaws spawn as colonies: one animal drawn as four to six. |
| `behaviour` | `true` |   | The wild behaviours of herds and flocks, such as rest at night and shelter in storms. |

### Long default lists

`dh_no_distant_generation_in`:

```
cosmos:solar_system
cosmos:alpha_system
cosmos:b_1400_centauri
cosmos:gaia_bh_1
```

`solar_power_overrides`:

```
cosmos:solar_system=32
cosmos:alpha_system=32
cosmos:b_1400_centauri=32
cosmos:gaia_bh_1=32
```

`planet_weather_cycles`:

```
cosmos:venuslands=storm,12000-36000,2400-7200
cosmos:uranus_lands=storm,9600-30000,3600-9600
cosmos:neptune_lands=storm,9600-30000,3600-9600
cosmos:glacio_lands=storm,8400-24000,3600-9600
cosmos:marslands=dust,24000-72000,4800-12000
```

`space_fauna_dimensions`:

```
cosmos:solar_system
cosmos:alpha_system
cosmos:b_1400_centauri
cosmos:gaia_bh_1
```

`space_fauna_species`:

```
bons_space_program:orbit_shoal,12,3,6,50
bons_space_program:rain_bladder,2,1,2,20
bons_space_program:crescent_gullet,1,1,1,3
```

`gas_giant_lightning`:

```
cosmos:jupiterlands=100-400
cosmos:saturn_lands=300-900
cosmos:uranus_lands=600-1800
cosmos:neptune_lands=200-600
cosmos:j_1407blands=150-500
```

`dh_lod_hidden_blocks`:

```
cosmos:ammonia
cosmos:argon
cosmos:boron
cosmos:flourine
cosmos:helium
cosmos:hydrogen
cosmos:methane
cosmos:nitrogen
cosmos:vapour
cosmos:stone_core_block
bons_space_program:jupiter_cloud
bons_space_program:jupiter_deep_cloud
bons_space_program:saturn_cloud
bons_space_program:saturn_deep_cloud
bons_space_program:uranus_cloud
bons_space_program:uranus_deep_cloud
bons_space_program:neptune_cloud
bons_space_program:neptune_deep_cloud
bons_space_program:j1407b_cloud
bons_space_program:j1407b_deep_cloud
bons_space_program:deep_glow_silver
bons_space_program:deep_glow_blue
bons_space_program:deep_glow_red
bons_space_program:diamond_dust
```

`planet_squall_cycles`:

```
cosmos:jupiterlands=squall,18000-48000,1600-3600
cosmos:saturn_lands=squall,24000-60000,1600-3600
cosmos:j_1407blands=squall,18000-48000,1600-3600
```

`planet_sky_events`:

```
cosmos:earth_moon=shower,72000-144000,2400-6000,0.35
cosmos:earth_moon=quake,36000-108000,40-80
cosmos:mercury_wasteland=shower,72000-144000,2400-6000,0.35
cosmos:mercury_wasteland=quake,36000-108000,40-80
cosmos:europa_lands=shower,72000-144000,2400-6000,0.35
cosmos:j_1900=shower,72000-144000,2400-6000,0.35
```

`atmospheres`:

```
cosmos:solar_system=none,-270
cosmos:alpha_system=none,-270
cosmos:b_1400_centauri=none,-270
cosmos:gaia_bh_1=none,-270
cosmos:earth_moon=none,-173
cosmos:marslands=none,-65
cosmos:venuslands=none,464
cosmos:mercury_wasteland=none,167
cosmos:glacio_lands=breathable,-20
cosmos:europa_lands=none,-160
cosmos:plutowastelands=none,-230
cosmos:jupiterlands=none,-145
cosmos:saturn_lands=none,-178
cosmos:uranus_lands=none,-195
cosmos:neptune_lands=none,-200
cosmos:j_1900=none,40
cosmos:j_1407blands=none,-110
bons_space_program:dark_earth=breathable,21
```

`fuels`:

```
#forge:lpg=1843
#forge:gasoline=1536
#ad_astra:efficient_fuel=2048
#forge:kerosene=1126
#forge:biodiesel=1024
#forge:diesel=1024
#ad_astra:fuel=1126
#forge:ethene=11280
#forge:ethanol=410
#forge:bioethanol=410
#forge:crude_oil=205
#forge:oil=205
#forge:hydrogen=80
#forge:creosote=82
```

`yields`:

```
cosmos:hydrogen=#forge:hydrogen
cosmos:methane=bons_space_program:methane
cosmos:helium=bons_space_program:helium
cosmos:ammonia=bons_space_program:ammonia
cosmos:flourine=bons_space_program:fluorine
cosmos:nitrogen=bons_space_program:nitrogen
cosmos:argon=bons_space_program:argon
cosmos:vapour=minecraft:water
cosmos:boron=bons_space_program:boron*0.25
```

`herd_director_herds`:

```
cosmos:saturn_lands,bons_space_program:cathedral_ray,6,3,3,25
cosmos:jupiterlands,bons_space_program:jovian_bell,3,3,3,25
cosmos:uranus_lands,bons_space_program:haze_comb,6,4,6,25
cosmos:uranus_lands,bons_space_program:glass_harrier,4,3,4,20
cosmos:neptune_lands,bons_space_program:haze_comb,6,4,6,25
cosmos:neptune_lands,bons_space_program:glass_harrier,4,3,4,20
cosmos:marslands,bons_space_program:suture_strider,5,5,5,25
cosmos:marslands,bons_space_program:ravel_hound,3,2,3,15
cosmos:marslands,bons_space_program:rift_hopper,5,4,5,20
cosmos:marslands,bons_space_program:cradleback,3,2,3,15
cosmos:europa_lands,bons_space_program:silt_pilgrim,8,6,8,25
cosmos:glacio_lands,bons_space_program:moraine_tusker,3,2,3,20
cosmos:glacio_lands,bons_space_program:firn_auger,6,4,6,20
cosmos:j_1900,bons_space_program:lode_grazer,6,4,6,25
cosmos:j_1407blands,bons_space_program:pavement_crawler,6,5,6,25
cosmos:venuslands,bons_space_program:thornback,5,3,5,20
cosmos:venuslands,bons_space_program:choir_spindle,2,2,2,15
```

## The server file

### Server `[ships.Landing]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `ship_landing_mode` | `HISTORY` | one of PLAYER_MENU, HISTORY, AUTO_HISTORY | How a ship lands on a planet. `HISTORY`: where it last launched from that planet, and the first time a spot at `ship_first_landing_spawn_range` from 0, 0. `PLAYER_MENU`: the nearest player aboard picks the spot in Cosmic Horizons' landing menu. `AUTO_HISTORY`: the menu when a player is aboard, otherwise history. |
| `ship_landing_accuracy` | `0` | 0 to 128 | How far from the remembered spot a ship may come down, in chunks. |
| `ship_first_landing_spawn_range` | `128` | 0 to 32768 | First landing on a planet in `HISTORY` mode: distance from 0, 0 in chunks. |
| `sphere_planet_collision` | `true` |   | Measures a ship's distance to a planet to its round surface. False uses a cube. |
| `landing_site_prep_seconds` | `30` | 0 to 600 | Before a ship comes down, the landing site is loaded or generated while the ship waits at the edge of the atmosphere, at most this many seconds. 0 turns it off. |
| `arrival_hold_seconds` | `20` | 0 to 120 | After a jump with players aboard, the ship stays where it arrived until every player aboard is playing in the new world, at most this many seconds. 0 turns it off. |
| `player_landing_prep_seconds` | `30` | 0 to 600 | The same for a player whom Cosmic Horizons lands on a planet: the landing menu stays open while the spot loads. 0 turns it off. |
| `player_landing_clearance` | `64` | 0 to 256 | A Cosmic Horizons landing starts at least this many blocks above the highest ground around the spot. 0 uses Cosmic Horizons' own fixed height. |

### Server `[ships.Thrusters]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `thruster_mode_toggle` | `true` |   | The wrench can switch a thruster between POSITION and GLOBAL mode. |
| `thruster_default_mode` | `POSITION` | one of POSITION, GLOBAL | Mode of a newly placed thruster. |
| `thruster_flame_impact` | `true` |   | The flame pushes and burns entities in its path and sets the first block it hits on fire. |
| `air_thruster_strength` | `7500.0` | 0.0 to 1.0E9 | Air thruster force at full signal, in newtons. |
| `air_thruster_energy_consume_rate` | `32` | 0 to 2147483647 | Air thruster energy use, in FE per tick. |
| `air_thruster_max_water_consume_rate` | `4` | 0 to 2147483647 | Air thruster water use at full signal in vacuum, in mB per tick. |
| `air_thruster_density` | `minecraft:overworld=1.0`, ... (5 entries, see the lists at the end) |   | Air density per dimension for the air thruster, as "dimension=density". Below 1 it uses water. The first matching entry wins. |
| `powerful_thruster_strength` | `450000.0` | 0.0 to 1.0E9 | Powerful thruster force at full signal, in newtons. |
| `powerful_thruster_energy_consume_rate` | `0` | 0 to 2147483647 | Powerful thruster energy use, in FE per tick. |
| `powerful_thruster_fuel_consume_rate` | `10` | 0 to 2147483647 | Powerful thruster oxygen use at full signal, in mB per tick. Hydrogen use is twice as much. |
| `nuclear_thruster_strength` | `300000.0` | 0.0 to 1.0E9 | Nuclear thruster force at full signal, in newtons. |
| `nuclear_thruster_steam_consume_rate` | `200` | 0 to 2147483647 | Nuclear thruster steam use at full signal, in mB per tick. The same amount leaves as water. |
| `heavy_nuclear_thruster_strength` | `30000000.0` | 0.0 to 1.0E9 | Heavy nuclear thruster force at full signal, in newtons. |
| `heavy_nuclear_thruster_steam_consume_rate` | `20000` | 0 to 2147483647 | Heavy nuclear thruster steam use at full signal, in mB per tick. |

### Server `[ships.Gyro]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `gyro_strength` | `350000.0` | 0.0 to 1.0E9 | Most torque a gyroscope applies on any axis. |
| `gyro_energy_consume_rate` | `256` | 0 to 2147483647 | Gyroscope energy use, in FE per tick. |
| `gyro_limit_speed` | `true` |   | Limits how fast a gyroscope spins the ship. |
| `gyro_max_speed` | `80.0` | 0.0 to 10000.0 | Spin in radians per second above which gyroscopes only slow the ship's turning. |

### Server `[ships.Magnetics]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `magnet_boot_distance` | `6.0` | 0.0 to 64.0 | Distance in blocks at which magnetic boots pull you down. |
| `magnet_boot_max_force` | `0.08` | 0.0 to 10.0 | Most downward acceleration magnetic boots apply. |
| `magnet_block_distance` | `6.0` | 0.0 to 64.0 | Distance in blocks at which magnet blocks act on each other. |
| `magnet_block_max_force` | `50000.0` | 0.0 to 1.0E9 | Most force one magnet block applies, at a distance of 1 block. |
| `magnet_block_consume_energy` | `0` | 0 to 2147483647 | Energy a magnet block uses at full power, in FE per tick. |
| `magnet_block_generator` | `false` |   | No effect. Kept so that Starlance config files load. |

### Server `[ships.RocketAssembler]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `energy_consumption` | `0` | 0 to 2147483647 | Energy one assembly costs, in FE. |
| `max_assemble_blocks` | `589824` | 1 to 2147483647 | Most blocks the rocket assembler assembles. |
| `assemble_blacklist` | `["minecraft:barrier", "minecraft:bedrock", "minecraft:command_block"]` |   | Assembly is cancelled if it includes any of these blocks. |

### Server `[ships.Optimize]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enable_empty_space_chunk` | `false` |   | Does not load or save chunks in the space worlds. Blocks can then only be built on ships. |

### Server `[ships.Misc]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `max_drag` | `15000.0` | 0.0 to 1.0E9 | Most force the drag inducer uses to slow a ship. |
| `limit_speed` | `true` |   | Thrusters stop pushing a ship past `max_speed`. |
| `max_speed` | `150.0` | 0.0 to 100000.0 | Speed limit for thrusters, in blocks per second. |
| `cancel_assembly` | `true` |   | No effect. Kept so that Starlance config files load. |
| `gravity_gen_distance` | `6.0` | 0.0 to 64.0 | Distance in blocks at which a gravity inducer pulls down. |
| `gravity_gen_max_force` | `0.08` | 0.0 to 10.0 | Most downward acceleration a gravity inducer applies. |
| `enable_place_ship_platform` | `true` |   | Cosmic Horizons' platform key places the held block as a new one-block ship. |
| `disable_teleport` | `false` |   | Turns off all ship travel between worlds. |
| `vs_hold_near_hull_only` | `true` |   | Valkyrien Skies holds entities still near a ship that is not loaded. True limits that hold to the ship's real hull. |
| `vs_hold_margin` | `4.0` | 0.0 to 64.0 | With `vs_hold_near_hull_only`: how close to the hull, in blocks, the hold still applies. |

### Server `[compat]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `lander_auto_brake` | `true` |   | Ad Astra landers brake by themselves near the ground, and a lander only crashes when it really hit the ground fast. |
| `gravity_bubbles_absolute` | `true` |   | Inside an Ad Astra gravity normalizer's bubble the normalizer's setting is the real gravity. False adds it to Cosmic Horizons' gravity. |
| `ship_gravity_bubbles` | `true` |   | A gravity normalizer in a sealed ship cabin covers the people inside it. |

### Server `[worlds]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `gaia_observatory` | `true` |   | Places the derelict observatory ahead of Gaia BH-1's arrival point the first time a player arrives there, once per world. |
| `meteor_fields` | `true` |   | Meteor fields in the four star systems. False makes no new fields. Rocks already generated stay. |
| `meteor_field_hint_range` | `1200` | 0 to 4000 | Within this many blocks of a meteor field a player sees its kind and distance on the action bar. 0 is no hint. |

### Long default lists

`air_thruster_density`:

```
minecraft:overworld=1.0
minecraft:the_nether=1.2
minecraft:the_end=0.0
cosmos:*=0.0
*=1.0
```

## The client file

### Client `[ships.Optimize]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `disable_detonator_render` | `true` |   | Does not draw the beam of Cosmic Horizons' detonator. |
| `disable_projector_render` | `false` |   | Does not draw Cosmic Horizons' projector holograms. |
| `air_thruster_particles` | `20` | 0 to 100 | Air-jet particles per air or creative thruster per tick. |

### Client `[planets]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `round_planets` | `true` |   | Draws Cosmic Horizons' planets, moons, suns, clouds and atmospheres as spheres. |
| `max_segments` | `96` | 8 to 128 | Most subdivisions per face edge for a planet that fills the screen. |
| `ring_segments` | `48` | 8 to 128 | Subdivisions of each side of a planet ring. |
| `menu_and_sky_segments` | `24` | 4 to 64 | Subdivisions for planets in the planet selector, in a planet's sky and in projector holograms. |
| `true_lighting` | `true` |   | Lights each point of a planet with Cosmic Horizons' own sun formula, for a clean day and night line. |
| `cache_vertices` | `4000000` | 250000 to 32000000 | Video memory budget for finished spheres, in vertices. |

### Client `[shaders]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `build_at_title_screen` | `true` |   | Only with Oculus and a shader pack on: builds the shaders of the worlds below once at the title screen, so the first visit to each world is faster. |
| `worlds` | `cosmos:solar_system`, ... (8 entries, see the lists at the end) |   | The worlds whose shaders are built at the title screen, as dimension ids. |

### Long default lists

`worlds`:

```
cosmos:solar_system
cosmos:earth_moon
cosmos:marslands
cosmos:alpha_system
cosmos:b_1400_centauri
cosmos:gaia_bh_1
minecraft:the_nether
minecraft:the_end
```

## The wildlife files

### Wildlife, common `[leviathans]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | Places Sky Leviathans on Saturn and Neptune. False places none. Those already in the world stay. |
| `cellBlocks` | `256` | 128 to 2048 | Size of the grid cell in blocks. One Sky Leviathan per cell near a player. |

### Wildlife, common `[horizon]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `roster` | `true` |   | Server. Sends each player the list of species that live in the land 200 to 800 blocks around. |

### Wildlife, client `[horizon]`

| Key | Default | Range | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` |   | Client. Draws far herds and flocks as shapes on the horizon. |
| `maxPerFrame` | `96` | 0 to 512 | Client. Most far shapes drawn per frame. |
