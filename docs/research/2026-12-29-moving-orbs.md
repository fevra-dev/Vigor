# Can the game's own orbs be moved?

**Yes, in resizable mode.** Plugins on the Plugin Hub already do it, so no test plugin was written. Not yet tried by us in the client.

Tags: `[source]` read in code or published rules, `[assumed]` not checked.

## How

An interface part is clipped to its parent's box, and cannot be clicked outside it. The orbs sit in a small box beside the minimap. So:

1. grow every parent of the orb to the whole canvas, outermost first, and put each child back on its own spot;
2. give the orb a forced position anywhere;
3. undo it all when the plugin stops, and before the game lays the interface out again.

`[source]` All-in-One Orbs, `com/superorbs/nativeorbs/WidgetBoundsExpander.java`, at the commit the Hub approved:
`4e3629117a9f83d6c26807dd9fa99272acf4b805` (github.com/LokiRushin/all-in-one-orbs). BSD 2-Clause, like Vigor, so the code can be reused if its copyright notice stays.
Interface Layout (`52ddd503`) is where that code came from.

The parts are `InterfaceID.Orbs.ORB_PRAYER` with `PRAYERBUTTON`, and `ORB_RUNENERGY` with `RUNBUTTON` (RuneLite API 1.13.10).

## Limits

- `[source]` **Fixed mode:** that plugin treats an orb outside the minimap's box as unreachable and gives it back to the game.
- `[source]` **It is the hard part.** Its `nativeorbs` package has 1,886 lines in `NativeOrbs.java` alone, for layout changes, a hidden minimap,
  overlapping orbs and other plugins. Vigor needs two orbs and one layout, so far less, but not nothing.
- `[assumed]` It works in First Peasant View's eye view, and beside that plugin.

## Rules

- `[source]` [Jagex's guidelines](https://secure.runescape.com/m=news/third-party-client-guidelines?oldschool=1) do not mention the orbs. They ban unhiding interface
  parts, resizing click zones in the prayer book, and new menu entries that send actions. Moving is banned for 3D things, and for combat options.
  There is also a catch-all for anything similar.
- `[source]` RuneLite's [rejected features](https://github.com/runelite/runelite/wiki/Rejected-or-Rolled-Back-Features) do not list it. They do say that an existing plugin
  doing something is no guarantee.
- **So:** move the game's own buttons, keep them the size the game made them, and never send a click.

## What already exists

Installs on 2026-12-29, from RuneLite's public count.

| Plugin | Installs | What it does |
|---|---|---|
| Compact Orbs | 21,218 | Rearranges the game's orbs |
| Custom Vital Bars | 11,152 | Movable bars |
| Interface Layout | 3,780 | Moves menus, minimap and orbs |
| Orb Mover | 2,089 | Moves the game's orbs |
| Movable Orbs | 1,279 | Moves the game's orbs around the minimap |
| Wow HUD | 334 | Portrait and bars |
| Combat & Skilling Vitals | 270 | Opponent health and skilling badges |
| HeroHud | 177 | Wheels, bars and liquid orbs on your character |
| All-in-One Orbs | 112 | Movable orbs or bars with timers |
| Arc Vitals | 62 | Curved bars |

**What none of their descriptions offer:** a set of drawn looks (Vials, Enso, Eyelids, Carved orbs, Diablo). That is Vigor's reason to exist. Moving orbs, timers and
prayer helpers are covered, and are not.
