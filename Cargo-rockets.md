An unmanned Ad Astra rocket can carry cargo to a cargo pad on another world, or on a ship. You bind a Flight Card to the pad, load the rocket and launch it with redstone.

## Flight Card

Tells an unmanned Ad Astra rocket where its cargo goes. Right-click a [Cargo Pad](Cargo-rockets) with it: that pad is the destination. Sneak and right-click a pad to make it the recovery home. Right-click in the air to see the settings; sneak and right-click in the air to clear them.

Put the card in the rocket with the goods and launch the rocket with redstone. At the top of its flight (y 600) a lander comes down onto the pad. A pad on a Valkyrien Skies ship belongs to that ship and is found wherever the ship is.

What cannot be delivered comes back: to the recovery home pad if the card has one, else down at the launch site. The player who last used the card is told where the cargo went, at the next login if offline. /spaceprogram cargo lists your shipments.

- Crafting: `minecraft:paper`, `minecraft:redstone`, `minecraft:compass`. Gives 4 x Flight Card.

## Cargo Pad

A landing pad for cargo. A cargo lander sent to this pad comes down onto it and empties into its 27 slots; the pad pushes the goods into inventories beside and below it. Right-click to open it like a chest.

Under a roof the lander starts just below the roof. With fewer than 4 free blocks above the pad, or on a ship, the cargo goes straight into the pad. A lander that comes down on water sinks and unloads on the bottom, or onto a pad under the water.

To send cargo here, right-click the pad with a [Flight Card](Cargo-rockets) and put the card in an unmanned Ad Astra rocket with the goods.

**Names and routes.** Give a pad a name: rename the pad item in an anvil before placing it, or look at the pad and type `/spaceprogram cargo name Borehole station`. Cards, notices and the shipment list then say "Europa · Borehole station" instead of coordinates.

`/spaceprogram cargo` lists your shipments, those that need you first; click an id to see where it is and what to do.

- Crafting: 7 x `#ad_astra:steel_plates`, `minecraft:chest`, `ad_astra:launch_pad`. Gives Cargo Pad.

## What a shipment can be doing

`/spaceprogram cargo` lists your shipments. These are the states it shows:

- Launched
- In flight
- Returning for recovery
- Unloading blocked
- Delivered
- Recovered
- Items dropped: recover promptly
- Paused until loaded
- Lost
- Boarded

When a shipment cannot be delivered, the notice gives the reason. These are the reasons:

- no flight card
- the flight card names no cargo pad
- the destination world is not loaded
- a tier ... rocket cannot reach a tier ... planet
- that planet is switched off in Ad Astra's config
- the cargo pad at ... ... ... is gone
- ship ... is gone
- the cargo pad on ship ... is gone
- the cargo pad is full
- there is no room for a chest
- the lander could not be sent

What cannot be delivered comes back. A rocket's tier still counts: a rocket cannot reach a planet of a higher tier than its own. The tiers are on [Worlds](Worlds#rocket-tiers-and-solar-panels).

## Commands

| Command | What it does |
| --- | --- |
| `/spaceprogram survey` | Lists the steps of the two expeditions, The Last Dive on Europa and The Other Side of the Disc: your note for a step you have found, and a hint for one you have not. |
| `/spaceprogram cargo` | Lists your shipments in pages, those that need attention first. Click an id for its details. Operators see every shipment. |
| `/spaceprogram cargo <shipment id>` | Shows one shipment: its route, state, where it was last seen and what to do next. |
| `/spaceprogram cargo unread` | Shows the cargo notices you have not read yet. |
| `/spaceprogram cargo page <number>` | Opens another page of the shipment list. |
| `/spaceprogram cargo attention [page], active [page], done [page]` | Lists only the shipments that need attention, that are under way, or that are finished. |
| `/spaceprogram cargo name <name>` | Names the cargo pad you are looking at, within 6 blocks. Cards, notices and the shipment list then use the name. |
| `/spaceprogram cargo unname` | Removes the name of the cargo pad you are looking at. |
| `/spaceprogram air` | Reports the air and temperature where you stand, whether you are in an oxygen bubble, and whether a ship's roof shelters you from acid rain. |
| `/companion <order> nearby` | Gives an order to all your companions within 32 blocks. The orders are follow, stay, guard, sethome, home, close, comfortable, loose, usual, source, destination, work, ability and status. |
| `/companion <order> <uuid>` | Gives the order to one companion of yours. The order screen and the status lines send this form for you. |

Only the cargo rows of that table concern shipments. Operators see every player's shipments.

## Settings

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `enabled` | `config/bons_space_program-common.toml` | `[cargo]` | `true` | An unmanned Ad Astra rocket that reaches the top of its flight delivers its cargo to the cargo pad its flight card names. |
| `return_without_card` | `config/bons_space_program-common.toml` | `[cargo]` | `true` | A shipment that cannot be delivered comes back to the card's recovery home pad or the launch site. Off brings back Ad Astra's explosion. |
| `drop_height` | `config/bons_space_program-common.toml` | `[cargo]` | `96` | A cargo lander appears this many blocks above its pad or landing ground. |
| `forced_chunk_ticks` | `config/bons_space_program-common.toml` | `[cargo]` | `2400` | How long the landing chunk and an unmanned rocket's launch chunk stay loaded at most. Never less than 1200 in use. |
| `pad_push` | `config/bons_space_program-common.toml` | `[cargo]` | `true` | A cargo pad pushes what it holds into inventories on its sides and below it. |
| `soft_landing` | `config/bons_space_program-common.toml` | `[cargo]` | `true` | Cargo landers brake on their own and never explode. |
| `force_launch_chunk` | `config/bons_space_program-common.toml` | `[cargo]` | `true` | Keeps an unmanned rocket's chunk loaded from countdown to delivery. |
| `lander_crash_keeps_cargo` | `config/bons_space_program-common.toml` | `[compat]` | `true` | A crashing Ad Astra lander still explodes, but its rocket item and cargo are left in a chest in the crater and the passenger is told where. |
