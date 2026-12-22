Space and most worlds are airless. This mod applies Ad Astra's oxygen and temperature rules in the Cosmic Horizons worlds and on Dark Earth.

## Which worlds have air

These are the defaults of the setting `atmospheres`. A server can change them.

| World | Air | Temperature |
| --- | --- | --- |
| [The Moon](The-Moon) | none | -173 °C |
| [Mercury](Mercury) | none | 167 °C |
| [Venus](Venus) | none | 464 °C |
| [Mars](Mars) | none | -65 °C at the surface, warmer with depth |
| [The Martian Hollows](The-Martian-Hollows) | none, except in `bons_space_program:mars_aeronos_cathedral` | -65 °C at the surface, warmer with depth |
| [Jupiter](Jupiter) | none | -145 °C |
| [Europa](Europa) | none | -160 °C |
| [Saturn](Saturn) | none | -178 °C |
| [Uranus](Uranus) | none | -195 °C |
| [Neptune](Neptune) | none | -200 °C |
| [Pluto](Pluto) | none | -230 °C |
| [Glacio](Glacio) | breathable | -20 °C |
| [J-1407b](J-1407b) | none | -110 °C |
| [J-1900](J-1900) | none | 40 °C |
| [Dark Earth](Dark-Earth) | breathable | 21 °C |
| [Space](Space) | none | -270 °C |

Temperature is separate from oxygen. Glacio has air but is cold. Dark Earth is mild.

## The rules

They are Ad Astra's rules, as this mod's settings describe them:

- Without air, living things take damage unless they wear a space suit with oxygen or stand in an oxygen distributor's bubble.
- Below -50 °C they freeze and above 70 °C they burn, unless they wear a suit made for it.
- In airless worlds water freezes below -20 °C and boils off above 70 °C. Between the two, plants, leaves, torches, lanterns and fire are destroyed, campfires and candles go out and grass turns to dirt.

Many of this mod's creatures are exempt. Each creature's section says what it stands. See [Creatures](Creatures).

## Suits

Ad Astra's suits, oxygen loaders and distributors work in the Cosmic Horizons worlds. Cosmic Horizons' own suits carry oxygen too: fill the chestplate in Ad Astra's Oxygen Loader. A full Cosmic Horizons suit counts as an Ad Astra space suit, and the nickel suit also resists heat.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `cosmic_suits_hold_oxygen` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `true` | Cosmic Horizons' suit chestplates hold oxygen like Ad Astra's suits, and a full Cosmic Horizons suit counts as an Ad Astra space suit. |
| `steel_suit_tank_mb` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `1000` | Oxygen tank of the steel suit chestplate, in mB. |
| `titanium_suit_tank_mb` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `2000` | Oxygen tank of the titanium suit chestplate, in mB. |
| `nickel_suit_tank_mb` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `4000` | Oxygen tank of the nickel suit chestplate, in mB. |
| `ad_astra_suits_fly_in_space` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `true` | Ad Astra's space suits get Cosmic Horizons' zero-gravity suit thrust in its space worlds. |

On Venus and Mercury bring a heat-proof suit.

## The readout on your screen

Under the suit's oxygen gauge the HUD shows where you stand: "vacuum", "bubble" or "air", and the temperature. Without a suit the same two lines show in airless worlds and aboard a ship.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `suit_hud_air_and_temperature` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `true` | Client. Under the suit's oxygen gauge, shows vacuum, bubble or air and the temperature. |
| `cabin_hud_air_and_temperature` | `config/bons_space_program-common.toml` | `[life_support.suits]` | `true` | Client. Without a full suit, shows the same two lines in airless worlds and on a ship. |

`/spaceprogram air` reports the same for the spot where you stand, and whether a ship's roof shelters you from acid rain.

## Warnings and grace

- **Before launch.** If you rise toward space without a full suit with oxygen, a red line on the action bar names what is missing. See [Getting started](Getting-started#3-take-air-with-you).
- **In vacuum.** "No air here and no full space suit with oxygen: get to air now!"
- **After a login or respawn** on an airless world you have a few seconds before the damage starts.
- **After arriving** in a world nothing can hurt you until your game is back in play there.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `suit_warning` | `config/bons_space_program-common.toml` | `[life_support.arrivals]` | `true` | A red warning on the action bar for a player without a full space suit with oxygen who is about to leave for space or stands in a world without air. |
| `respawn_grace_seconds` | `config/bons_space_program-common.toml` | `[life_support.atmosphere]` | `10` | Seconds without air or temperature damage after a login or respawn in one of those worlds. 0 turns it off. |
| `arrival_shield_seconds` | `config/bons_space_program-common.toml` | `[life_support.arrivals]` | `90` | After a player arrives in a world, nothing can hurt or target them until their game is back in play there, then 3 seconds more, at most this many seconds. The void and /kill still apply. 0 turns it off. |

## Air on a ship

An Ad Astra oxygen distributor on a ship keeps the people on that ship alive. The cabin air goes with the ship when it changes world, so the crew has air in the first moment after a launch or a landing.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `oxygen_bubbles_on_ships` | `config/bons_space_program-common.toml` | `[life_support.ships]` | `true` | An Ad Astra oxygen distributor on a Valkyrien Skies ship keeps the people on that ship alive. |
| `carry_cabin_air` | `config/bons_space_program-common.toml` | `[life_support.ships]` | `true` | A ship's cabin air and the gravity of its gravity normalizers go with it when it jumps to another world. |
| `distributor_rebuild_on_load` | `config/bons_space_program-common.toml` | `[compat]` | `true` | A running Ad Astra oxygen distributor rebuilds its air bubble on its first tick after it was loaded or moved, not up to 5 seconds later. |

The advancement Shirtsleeve Environment is for breathing without a suit aboard a ship in an airless world.

## Pockets of air under Mars

**Pockets of air.** Keep your suit on. The Aeronos Cathedral has air, while most of Mars does not. Use **/spaceprogram air** to check your exact position. See [Reaching Space](Getting-started) for suit advice.

Mars also gets warmer with depth:

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `breathable_biomes` | `config/bons_space_program-common.toml` | `[life_support.underground]` | `["bons_space_program:mars_aeronos_cathedral"]` | Biomes with breathable air inside airless dimensions. The default is Mars' Aeronos cathedral. |
| `depth_warmth_dimensions` | `config/bons_space_program-common.toml` | `[life_support.underground]` | `["cosmos:marslands"]` | Dimensions whose temperature rises with depth below the surface. The default is Mars. |
| `depth_warmth_curve` | `config/bons_space_program-common.toml` | `[life_support.underground]` | `["8=-65", "24=-10", "60=8", "120=15"]` | Points of that rise, as "depth=temperature": blocks below the surface and degrees Celsius. |
| `depth_warmth_cap` | `config/bons_space_program-common.toml` | `[life_support.underground]` | `45` | Highest temperature that depth warmth gives, in degrees Celsius. |

## Europa's ocean

Europa has no air and is very cold, but its ocean does not freeze when you build in it.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `liquid_ocean_dimensions` | `config/bons_space_program-common.toml` | `[life_support.atmosphere]` | `["cosmos:europa_lands"]` | Airless dimensions whose water never freezes from the cold. The default is Europa, for its ocean. |
