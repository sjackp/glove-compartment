# Glove Compartment guide

[Back to the README](README.md)

## Tested setups

You need GTA VI Xbox 1.0.2.1 (build `1794606036`). On any other game build the mod turns itself off.

| Runner | Status | Last checked |
|---|---|---|
| Vodka 0.8.1 (`6B261629`), both wardrobe mods, no other loader | Tested by author | 2026-12-22 |
| Vodka 0.8.1 (`6B261629`), both wardrobe mods, with ViceHook 0.28.1, VISE 0.9.5 and TrueKeys 0.6.2 together | Tested by author | 2026-12-22 |
| Vodka 0.9.0, 2.0.3 with Too Much Baggage 2.0.3, Leonida Outfitters 2.1.0 (Wardrobe Studio version) and ViceHook 0.29.2 | Tested by author | 2026-12-23 |
| larp-more-better 0.8.1, 2.0.3 with Too Much Baggage 2.0.3, Leonida Outfitters 2.1.0 (Immersive version), ViceHook 0.31.0 and VISE 0.9.8 | Tested by author | 2026-12-24 |
| Vodka 0.9.0, 2.0.2 with Too Much Baggage, Marina, ViceHook 0.31.0 and VISE 0.9.8 | Tested by author | 2026-12-23 |
| larp-more-better 0.8.1, 2.0.2 with Too Much Baggage, Marina, ViceHook 0.31.0 and VISE 0.9.8 | Tested by author | 2026-12-23 |
| LarpCity v1.4-rc.2, 2.0.2 with Too Much Baggage, Marina, ViceHook 0.31.0 and VISE 0.9.8 | Tested by author | 2026-12-23 |
| Vodka 0.9.0, 2.0.1 with my other mods | Tested by author | 2026-12-22 |
| larp-more-better 0.8.1, 2.0.1 with my other mods | Tested by author | 2026-12-22 |
| LarpCity v1.4-rc.2, 2.0.1 with my other mods | Tested by author | 2026-12-22 |
| Other Vodka builds, other LARP versions, VIctory | Untested | – |

2.0 doesn’t read your controller or keyboard and doesn’t use any runner code, so it depends on much less than older versions did. If you use a runner that isn’t tested, please tell us how it goes.

## Install

1. Close the game.
2. If you have an older version, delete `Gloves.asi` and the `GlovesUI` folder. Two versions at once will clash.
3. Copy `Gloves.dll` into the runner’s native mods folder and start the game.

Keep `Gloves.ini` in the same folder to keep your choices. You can remove ViceHook if none of your other mods need it.

## How to use it

Open **Accessories** at a wardrobe, choose **Gloves**, then pick a type such as Sports, Work or Tactical. Move across the tiles to see each pair on your character, then press **Wear** to keep one.

A check marks the pair you saved for this outfit. To go back to the outfit’s own gloves, highlight that tile and press **Remove**.

There are 127 pairs for Jason and 112 for Lucia, in nine types. Highlighting a tile only previews it. Nothing is saved until you press Wear.

### How choices are matched

The mod saves a separate choice for each recognized combination of clothing and accessories. Identical combinations share a choice, even when saved as different outfits. Changing a recognized item can select a different choice.

Putting on a hat, glasses, mask, headgear or body armor keeps your gloves. Pairs the game hasn’t loaded are fetched when you stop on them.

## Known issues

| Symptom | What to do |
|---|---|
| A tile’s color doesn’t match the pair | Known. Colors are matched by name for now. Go by the preview on your character |
| The first pair doesn’t show when the tiles first open | Known. Move to another tile and back |
| The title above the glove types is blank | Known. It doesn’t affect anything else |
| Fit looks off with long sleeves | Fit with long sleeves can vary |
| A different choice appears after changing clothes | Choices belong to an outfit, so changing clothes can bring up a different saved choice |

Text is in English only.

## Compatibility with other mods

- **Too Much Baggage 2.0.2 or newer and Brian’s Boatworks & Marina 1.2.4:** work together. Update all of them. With older versions, one of the mods can fail to start.
- **ViceHook, VISE and TrueKeys:** not needed. 2.0.2 works with ViceHook 0.31.0 and VISE 0.9.8 installed. TrueKeys 0.6.2 was last tested with 2.0.
- **Home Sweet Home 0.4.1, Leonida Motels and Checking Out:** 2.0.2 works alongside all three.
- **Leonida Outfitters 2.1.0 (formerly Wardrobe Studio):** works with 2.0.3. With older versions, **Gloves** is missing from the wardrobe. The Wardrobe Studio and Immersive versions are tested, Immersive + Pause Menu isn’t.
- **Homestead, ExtendedShops:** not tested. Another mod that changes the wardrobe menu may conflict.

## Saves and uninstalling

- Choices are stored in `Gloves.ini` beside the DLL. `[Gloves]` holds the choice per character and outfit. `[Stock]` holds each outfit’s own gloves, so Remove still works after a restart. `[Restore]` is a crash guard: if the game stops twice in a row while putting on one pair, that pair is skipped for a session. Saved choices are never deleted.
- Your choices are not written into your game save.
- To uninstall, close the game and remove `Gloves.dll`. Delete `Gloves.ini` and `Gloves.log` too if you want to remove your choices.

## Getting help

See [Report a problem](README.md#report-a-problem) for community links and what to include.

## Credits

Includes adapted [ViceHook](https://github.com/0x000NULL/vicehook) code by Ethan Aldrich, [MinHook](https://github.com/TsudaKageyu/minhook) by Tsuda Kageyu, and native declarations based on the GTA VI NativeDB. Clothing category information is based on Kerosene. Their license texts are included. See [LICENSE](LICENSE) and [ViceHook-NOTICE.md](ViceHook-NOTICE.md).
