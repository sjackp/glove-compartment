# Changelog

## v2.1.2

- Fixed the mod not starting on larp-more-better 0.9. The change in 2.1.1 didn't fix it.

**To update from 2.0 or newer:** Close the game and replace `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage, update it to 2.1.2 too. Coming from 1.2.5 or older? Follow the steps under v2.0.

## v2.1.1

- The mod should now start on versions of larp-more-better where `Gloves.log` said the game build wasn't found.
- Gloves should now show on your character in more stores.
- If they don't show in a store, `Gloves.log` now has more details to help find out why.

**To update from 2.0 or newer:** Close the game and replace `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage, update it to 2.1.1 too. Coming from 1.2.5 or older? Follow the steps under v2.0.

## v2.1

- Glove tiles now show each pair's real colors.
- Removed the Hand Wraps type, because they looked scuffed. Outfits saved with hand wraps go back to their own gloves.

**To update from any 2.0 version:** Close the game and replace `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage, update it to 2.1 too. Coming from 1.2.5 or older? Follow the steps under v2.0.

## v2.0.3

- Fixed **Gloves** missing from the wardrobe when Leonida Outfitters is installed.
- If **Gloves** still can't be added, `Gloves.log` now says why.

**To update from 2.0, 2.0.1 or 2.0.2:** Close the game and replace `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage with Leonida Outfitters, update it to 2.0.3 too. Coming from 1.2.5 or older? Follow the steps under v2.0.

**Tested on:** I tested 2.0.3 with Leonida Outfitters 2.1.0: its Wardrobe Studio version on Vodka 0.9.0 and its Immersive version on larp-more-better 0.8.1. LarpCity v1.4-rc.2 was last tested with 2.0.2. The Immersive + Pause Menu version of Leonida Outfitters hasn't been tested.

## v2.0.2

- Compatibility fixes. **Gloves** no longer goes missing from the wardrobe when other mods are installed, including Too Much Baggage and Brian's Boatworks & Marina.
- `Gloves.log` now shows when another mod gets in the way.

**To update from 2.0 or 2.0.1:** Close the game and replace `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage or Brian's Boatworks & Marina, update them too: Too Much Baggage 2.0.2 and Marina 1.2.4. Coming from 1.2.5 or older? Follow the steps under v2.0.

**Tested on:** Vodka 0.9.0, larp-more-better 0.8.1 and LarpCity v1.4-rc.2, with all three mods together, ViceHook 0.31.0 and VISE 0.9.8.

## v2.0.1

- Your saved gloves now stay on when you wear a helmet.
- Fixed **Gloves** missing from the wardrobe on larp-more-better.

**To update from 2.0:** Close the game and replace `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage, update it to 2.0.1 too. Coming from 1.2.5 or older? Follow the steps under v2.0.

**Tested on:** I tested 2.0.1 on Vodka 0.9.0, larp-more-better 0.8.1 and LarpCity v1.4-rc.2, together with my other mods.

## v2.0

**Gloves** is now part of the game’s own wardrobe menu. Pick from nine types, then browse the tiles while your character tries each pair on.

**To update:** Close the game and delete `Gloves.asi` and the `GlovesUI` folder from your mods folder, then copy in `Gloves.dll`. Keep `Gloves.ini`, which holds your saved choices. If you use Too Much Baggage, update it to 2.0 at the same time.

- **Wear** saves your choice for the outfit and **Remove** clears it. A check and the “Wearing” label show what you saved.
- Fixed the row being skipped or impossible to highlight, and Watches opening in its place.
- The row now uses the game’s own controls. Older versions read your controller separately, which only worked on some launchers.
- You no longer need ViceHook. The mod is one file, `Gloves.dll`.
- The **No gloves** and **Default** entries are gone. An outfit you already saved with no gloves stays that way until you wear a pair on it.
- The mod now writes `Gloves.log` in your mods folder. Attach it when you report a problem. It lists your launcher, graphics card and other loaded mods, and leaves out your Windows username and full folder paths.

**Known issues:** Tile colors are matched by name and can be wrong. Go by the gloves on your character. The title above the list of glove types is blank. Text is in English only.

**Tested on:** I tested the 2.0 release candidate on Vodka 0.8.1 with both wardrobe mods, on their own and alongside ViceHook 0.28.1, VISE 0.9.5 and TrueKeys 0.6.2. I then ran each final file separately. Other launchers and other Vodka versions haven’t been tested with 2.0.

## v1.2.5

Fixes wardrobe outfit lookup when the full character pool cannot be read, including on newer Vodka builds. Restores the ViceHook keyboard and SDL controller fallback when GameInput is unavailable. The tested build includes diagnostic logging of the runner and loaded module paths in ViceHook.log.

## v1.2.4

- Gloves no longer disappear when you leave the wardrobe in an outfit whose preview wears shades.
- Putting on a hat, glasses, mask, headgear or body armor keeps your gloves. This includes Lucia losing her jacket to body armor.
- Fixes "outfit not ready" at the Chapter 3 safehouse, where the wardrobe character stands a little further from you.
- LARP City: adds keyboard and controller support for the row. The controller no longer jumps to the top or gets stuck. This needs LARP to read the controller through SDL (see the guide).

Your saved choices in `Gloves.ini` carry over.

## v1.2.3

Fixes a wardrobe compatibility issue where Gloves could refuse to open and Stash Bags could fail to preview or save. The mods now retry with smaller reads if the full wardrobe character pool cannot be read. Thanks to Patu and Wango for testing.

## v1.2.2

Fixes controller navigation after the Vodka update of 18 Dec 2026. Older versions recognised the controller reader in only three exact Vodka builds, so on the new build the controller could not reach the added rows. When the build is not in its list, the mod now finds the reader by its shape, so new Vodka builds work as long as the reader keeps the same layout. It logs `GameInput ready (reader found by scan)` when it does. Keyboard behaviour is unchanged. The same fix ships in Too Much Baggage 1.9.4; use both updated together.

## v1.2.1

Fixes keyboard navigation in the wardrobe rows. A key held for about a tenth of a second counted as a second press, so Down from Watches skipped the Stash Bags row, Up skipped back to Watches, and gloves were skipped while cycling. One press now moves one step. The same fix ships in Too Much Baggage 1.9.3; use both updated together. Controller behaviour is unchanged.

## v1.2

Adds keyboard navigation to the wardrobe row and lets the row load without a controller or a recognized GameInput build. Supported controller controls remain available.

## v1.0.0

Adds a Gloves row under Accessories, on-demand streaming, live previews and outfit-specific selections for Jason and Lucia.
