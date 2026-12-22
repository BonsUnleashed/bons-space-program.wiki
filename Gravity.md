Every world has its own gravity. The values are Cosmic Horizons' own, in percent of Earth's. They were read from Cosmic Horizons 0.0.7.3. This mod does not change them.

| World | Gravity |
| --- | --- |
| [The Moon](The-Moon) | 16.6 % of Earth's |
| [Mercury](Mercury) | 39 % of Earth's |
| [Venus](Venus) | 90.4 % of Earth's |
| [Mars](Mars) | 38 % of Earth's |
| [The Martian Hollows](The-Martian-Hollows) | 38 % of Earth's |
| [Jupiter](Jupiter) | 238 % of Earth's |
| [Europa](Europa) | 13 % of Earth's |
| [Saturn](Saturn) | 106.4 % of Earth's |
| [Uranus](Uranus) | 88.6 % of Earth's |
| [Neptune](Neptune) | 113.7 % of Earth's |
| [Pluto](Pluto) | 6.32 % of Earth's |
| [Glacio](Glacio) | 23 % of Earth's |
| [J-1407b](J-1407b) | 298 % of Earth's |
| [J-1900](J-1900) | 18.76 % of Earth's |
| [Dark Earth](Dark-Earth) | as on Earth |
| [Space](Space) | none |

Dark Earth is this mod's own world. The manual says you weigh there what you weigh at home.

In the star systems there is no gravity. On a ship in space, wear magnetic boots to stay on the deck, and place a gravity inducer to keep loose items and mobs down. See [Steering and docking](Steering-and-docking).

## What this mod changes about gravity

- **Flying creatures fly.** Cosmic Horizons' planet gravity leaves flying mobs alone, so they do not rise without end on low-gravity worlds.
- **Gravity normalizers set real gravity.** Inside the bubble of an Ad Astra gravity normalizer, the normalizer's setting is the gravity you feel.
- **Normalizers work on ships.** A gravity normalizer in a sealed ship cabin covers the people inside it, and its bubble travels with the ship.
- **Ad Astra landers brake by themselves** near the ground.

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `planet_gravity_spares_flyers` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Cosmic Horizons' planet gravity leaves flying mobs alone, so they do not rise without end on low-gravity planets. |
| `planet_gravity_spared_entities` | `config/bons_space_program-common.toml` | `[compat]` | `[]` | More entity ids, as "namespace:path", that planet gravity leaves alone. Needs `planet_gravity_spares_flyers`. |
| `gravity_bubbles_absolute` | `serverconfig/bons_space_program-server.toml` | `[compat]` | `true` | Inside an Ad Astra gravity normalizer's bubble the normalizer's setting is the real gravity. False adds it to Cosmic Horizons' gravity. |
| `ship_gravity_bubbles` | `serverconfig/bons_space_program-server.toml` | `[compat]` | `true` | A gravity normalizer in a sealed ship cabin covers the people inside it. |
| `lander_auto_brake` | `serverconfig/bons_space_program-server.toml` | `[compat]` | `true` | Ad Astra landers brake by themselves near the ground, and a lander only crashes when it really hit the ground fast. |
| `ad_astra_join_gravity_fix` | `config/bons_space_program-common.toml` | `[compat]` | `true` | Client. Uses normal gravity and air until Ad Astra's first planet data arrives after joining a world. |

## Commands for operators

`/spaceprogram gravity at`, `/spaceprogram gravity entity` and `/spaceprogram ships reloadgravity`. See [Commands](Commands).
