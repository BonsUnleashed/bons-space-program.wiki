## The game does not start

**Forge shows a screen about a missing or wrong mod version.** Compare the versions it names with the table on [Installation](Installation#requirements). Some requirements have an upper limit as well as a lower one. A few optional mods are accepted in one version only: see [Compatibility](Compatibility#optional-mods-tied-to-a-version).

**A required library is missing.** The required mods need jars of their own. The list is under the requirements table on [Installation](Installation#requirements).

**Starlance or vtil is installed.** Take them out. The ships part of this mod replaces them.

**The game does not start on macOS.** Cosmic Horizons 0.0.7.3 does not start on macOS, because of its black hole shader. This mod cannot change that.

## Worlds

**My old world shows straight edges on a planet.** In a world that already had Cosmic Horizons planet chunks, the new terrain meets the old at chunk borders. New chunks use the new terrain.

**The world does not load after I removed the mod.** A world saved with this mod needs it to load. Put the mod back.

**Ad Astra's own planets are still there, or gone.** That is the setting `removed_dimension_namespaces`. See [Installation](Installation#ad-astras-own-planets).

## Ships

**The Rocket Assembler does nothing.** Look at its side lamp, or at its Jade tooltip. Green is done, yellow is try again, red is fix the build. The messages are on [Building a ship](Building-a-ship#what-the-assembler-reports).

**A thruster does not push.** It needs a redstone signal and its fuel. With Jade it says what is missing. See [Thrusters](Thrusters#when-a-thruster-does-nothing).

**The ship does not change world.** A jump that would cut blocks off the ship is refused with a message. See [Travel between worlds](Travel-between-worlds#when-a-ship-does-not-fit). A server can also turn ship travel off.

**The ship hangs at the edge of the atmosphere.** It waits while the landing site loads, and after a jump it waits for its crew. Both waits have a time limit in the server settings.

**A chat warning about lodDetail.** Valkyrien Skies' `lodDetail` is below 4096. Raise it in the world's `serverconfig/valkyrienskies/vs-core-server.toml` and restart, or turn the warning off with `disable_lod_warning`.

**CC:Tweaked computers restart on a ship.** They restart when the ship changes world. This is a known issue.

## Air

**I suffocate or freeze.** Check the readout under the oxygen gauge, or run `/spaceprogram air`. A full suit is four pieces, with oxygen in the chestplate. See [Air and temperature](Air-and-temperature).

**Torches go out and plants break.** That is Ad Astra's rule for airless worlds between -20 °C and 70 °C.

## Cargo

**A shipment did not arrive.** Run `/spaceprogram cargo` and click its id. The details say where it was last seen and what to do. See [Cargo rockets](Cargo-rockets).

## Where the logs are

- Client: `logs/latest.log` in the game folder. Crash reports are in `crash-reports`.
- Server: `logs/latest.log` in the server folder.

## Reporting a problem

Open an issue at https://github.com/BonsUnleashed/bons-space-program/issues. Say which version of the mod you use (2.8.7.5 is the one this wiki describes), attach `latest.log` and the crash report if there is one, and list your other mods.

## Is this mod finished?

No. Version 2.8.7.5 is a beta, the first public release.
