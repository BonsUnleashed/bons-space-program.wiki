The Nuclear Thruster and the Heavy Nuclear Thruster need Mekanism. They run on steam from a reactor loop and send the water back.

## Nuclear Thruster

Runs on Mekanism steam instead of energy: 300 kN at full signal on 200 mB of steam per tick. Feed it from a fission reactor port set to output coolant, or through a pressurized tube.

Every mB of steam leaves it as 1 mB of water, pushed into pipes or tanks beside it: pipe it back into the reactor and the loop is closed. Water nothing takes is vented as exhaust. Nuclear thrusters side by side share signal and steam, like other thrusters.

Mind the reactor: with the thrusters quiet, its steam has nowhere to go and the core heats up. Keep a turbine on the same steam line, or let a logic adapter stop the reactor.

- Crafting: 5 x `#forge:ingots/lead`, 2 x `mekanism:pressure_disperser`, `minecraft:iron_block`, `mekanismgenerators:turbine_vent`. Gives Nuclear Thruster. Only with Mekanism, with Mekanism Generators.

## Heavy Nuclear Thruster

A 3×3×3 engine on steam: 30,000 kN at full signal on 20,000 mB of steam per tick, which is what one fission fuel assembly makes at full burn. Give it its own reactor loop. In POSITION mode it pushes at its middle; GLOBAL mode is kinder to big ships.

Place it against a hull: its push face sits on the block you click. Steam goes into any of its 27 blocks; water comes back out of every side except the exhaust. Any block takes the redstone signal and a computer. Breaking any block of it breaks the whole engine.

- Crafting: 8 x Nuclear Thruster, `#forge:storage_blocks/steel`. Gives Heavy Nuclear Thruster. Only with Mekanism.

A big thruster needs a clear space to be placed. If there is none, the game says how much room it needs.

## Default numbers

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `nuclear_thruster_strength` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `300000.0` | Nuclear thruster force at full signal, in newtons. |
| `nuclear_thruster_steam_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `200` | Nuclear thruster steam use at full signal, in mB per tick. The same amount leaves as water. |
| `heavy_nuclear_thruster_strength` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `30000000.0` | Heavy nuclear thruster force at full signal, in newtons. |
| `heavy_nuclear_thruster_steam_consume_rate` | `serverconfig/bons_space_program-server.toml` | `[ships.Thrusters]` | `20000` | Heavy nuclear thruster steam use at full signal, in mB per tick. |

1 kN is 1,000 newtons.

## Related

- [Thrusters](Thrusters) for the other kinds, the wrench and thruster modes.
- [Compatibility](Compatibility) for what else Mekanism adds.
