This page is for version 2.8.7.5. It is a beta: back up your world first, and report problems at https://github.com/BonsUnleashed/bons-space-program/issues.

## Requirements

Minecraft 1.20.1 with Forge 47.4 or newer, on the server and on every client.

| Required | Version | Also needs |
| --- | --- | --- |
| Minecraft | 1.20.1 |   |
| Forge | 47.4 or newer |   |
| Cosmic Horizons | 0.0.7.3 or newer, below 0.0.8 |   |
| Ad Astra | 1.15.20 or newer, below 1.15.22 | Resourceful Lib, Resourceful Config, Botarium |
| Valkyrien Skies | 2.4.11 or newer, below 2.5 | Kotlin for Forge |
| GeckoLib | 4.7 or newer, below 5 |   |

Install what these need as well: Resourceful Lib, Resourceful Config and Botarium (for Ad Astra); Kotlin for Forge (for Valkyrien Skies). That makes 8 jars next to this one.

Where a version has an upper limit, that limit is the newest version that was tested. Forge then names a mismatch at start-up instead of crashing later.

Do not install Starlance or vtil next to this mod: the ships part replaces them.

Optional mods are listed on [Compatibility](Compatibility). Each optional part loads only when that mod is installed.

## Installing

1. Put the jar and its requirements in `mods` on the server and on every client.
2. Start once to write the settings files.
3. Start a new world if you can. See the next section for existing worlds.

New players get the Explorers' Manual when Patchouli is installed.

## Existing worlds

- This mod adds one dimension, Dark Earth, and Cosmic Horizons adds its own. A world saved with them needs both mods to load. Back up before you add this mod to an existing world.
- In a world that already has Cosmic Horizons planet chunks, the new terrain meets the old at chunk borders.

## Servers

The mod has to be on the server and on every client, in the same version. The settings that belong to a world are in that world's `serverconfig` folder, and Forge sends them to the clients at login. See [Configuration](Configuration).

Operators have a set of `/spaceprogram` commands. See [Commands](Commands).

## Updating

1. Back up the world.
2. Replace the jar on the server and on every client with the same new version.
3. Check the requirements table of the new version. Version ranges can change between versions.

Settings files keep your values. This wiki does not list what changes between two versions beyond [Version history](Version-history).

## Removing

A world that was saved with this mod needs it to load, as it needs Cosmic Horizons. Taking the mod out of such a world is not supported.

## Ad Astra's own planets

Ad Astra's own planets, orbits and stations stay by default, next to the Cosmic Horizons worlds. The setting `removed_dimension_namespaces` can take them out:

| Key | File | Section | Default | What it does |
| --- | --- | --- | --- | --- |
| `removed_dimension_namespaces` | `config/bons_space_program-common.toml` | `[compat]` | `[]` | Dimensions of the listed namespaces are not loaded, in new and existing worlds. `["ad_astra"]` removes Ad Astra's own planets and orbits, with everything built there, and space travel then uses Cosmic Horizons only. Ad Astra's machines and items stay. Emptying the list brings the dimensions back. Takes effect at world load. |
