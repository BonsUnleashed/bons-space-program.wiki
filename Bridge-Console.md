The Bridge Console tells you about the next crossing before you make it. It never starts a crossing itself.

Place a Bridge Console on an assembled ship. Use it to see the next crossing, the vertical limits for the whole group and how many nearby crew have air or suit protection. Your own suit gets a separate check.

The return point follows the landing setting. On departure the console shows the current chunk as a preview. The actual launch fixes the new return point. In space it reports the nearest planet and the remembered chunk or first landing range.

With Create, put a Display Link on the console and point it at a board with four lines. Allow room for all four readings. Air describes the crew now. It cannot guarantee the cabin will stay sealed after a crossing.

## Recipe

- Crafting: `minecraft:glass`, 2 x `minecraft:iron_ingot`, `minecraft:compass`, `minecraft:redstone`. Gives Bridge Console.

## What it answers

Use it on an assembled ship and it answers in four lines: the crossing, the fit, the crew and the landing point. Then it says "Your suit protects you in vacuum." or "Your suit cannot sustain you in vacuum." A console that is not on a ship says "Fit the console to a loaded ship." in place of the four lines.

The texts are the game's own. Numbers and names stand where the dots are.

| Line | What it can say | Which one |
| --- | --- | --- |
| 1. The crossing | "To ... / exit Y ..."<br>"Nearest ... / ... m" | The first text on a world, the second in space |
| 2. The fit | "Clear (... hulls) / Y ... to ..."<br>"Hull Y ... to ... exceeds ... to ..." | The second text when the hull does not fit the world it is going to |
| 3. The crew | "Breathing .../... / Air ... / Suits ..."<br>"No crew detected" | The second text when nobody is aboard |
| 4. The landing point | "Return by landing menu"<br>"Return near takeoff / now chunk ..., ..."<br>"First landing / ... chunk ring"<br>"Last launch ..., ... / drift ... chunks" | One of the four |
| Your own suit | "Your suit protects you in vacuum."<br>"Your suit cannot sustain you in vacuum." | Always, after the lines above |
| In place of the four lines | "Fit the console to a loaded ship."<br>"Planetary transit disabled"<br>"No known crossing here" | The first text when the console is not on a ship |

## Related

- [Travel between worlds](Travel-between-worlds) for the landing setting and the fit check.
- [Air and temperature](Air-and-temperature) for suits and cabin air.
