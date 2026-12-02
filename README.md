# Food Optimizer

A World of Warcraft Classic addon that decides which food, drink and potions to use for you, so your bags stay tidy.

By default it eats the food you have the **fewest** of first. That stack runs out sooner and frees up a bag slot. When two foods tie, it eats the one that restores the **least** first, and it saves your best food for later. You can also set the order yourself.

![Food Optimizer panel](screenshots/panel.png)

## Features

- **Scans all your bags** and finds every food (restores health over time), drink (restores mana over time), health potion and mana potion (restore instantly). It skips recipes and items that need a higher level than you are.
- **Smart default order:** fewest first, then lowest amount restored. It always eats from your smallest stack.
- **Your own order:** open the panel with `/fo` and move items up or down with the arrows. Your order is saved.
- **Never use an item:** untick **Use** to keep something out of rotation, such as buff food you're saving for a raid.
- **Separate food, drink, health potions and mana potions**, each with its own tab, button and macro.
- **Optional on-screen buttons:** hidden by default. Turn them on in the panel or with `/fo show`. Drag the handle above them to put them anywhere, then lock them in place from the panel.
- **Minimap icon:** left-click opens the panel (same as `/fo`), right-click shows or hides the on-screen buttons, and you can drag it around the minimap's edge.
- **Action bar macros:** one click creates a macro. The action bar button always shows the icon, tooltip and count of what it will eat next.

![Macro on the action bar](screenshots/macro-button.png)

## Installation

1. **[Download FoodOptimizer.zip](https://github.com/lucasreppewelander/FoodOptimizer/releases/latest/download/FoodOptimizer.zip)**
2. Extract it into `World of Warcraft/_classic_era_/Interface/AddOns/`. You should end up with `AddOns/FoodOptimizer/FoodOptimizer.toc`.
3. Restart the game or type `/reload`.

Don't use GitHub's green **Code → Download ZIP** button. It names the folder `FoodOptimizer-main`, and WoW won't load the addon from a folder with that name.

If the addon shows as out of date, tick **Load out of date AddOns** on the character select screen. You can also update the `## Interface:` line in `FoodOptimizer.toc` to your client's version. Run `/dump select(4, GetBuildInfo())` in game to find it.

## Usage

1. Type `/fo` to open the panel.
2. Pick the **Food**, **Drink**, **Health Pots** or **Mana Pots** tab and arrange the order if you want. The top item is used first.
3. Click **Create Food macro** (or the Drink, Health Potion or Mana Potion one). The macro lands on your cursor, so drop it on an action bar.
4. Press the action bar button whenever you want to eat, drink or use a potion.

The addon keeps the macros up to date as your bags change. Macros can't be changed during combat, so any changes made in combat apply as soon as the fight ends.

### Moving the on-screen buttons

While the buttons are unlocked, a **Drag** handle sits above them. Left-drag the handle, or right-drag any button, to move all the buttons together. Tick **Lock button position** in the panel, or type `/fo lock`, to hide the handle and keep them in place. You can't move them during combat.

Position, show/hide and lock are saved per character. Item order, unticked items and the minimap icon are shared by all your characters.

### Slash commands

| Command | Description |
| --- | --- |
| `/fo` | Open or close the order panel |
| `/fo show` / `/fo hide` | Show or hide the small on-screen buttons |
| `/fo lock` / `/fo unlock` | Lock or unlock the on-screen buttons' position |
| `/fo reset` | Move the on-screen buttons back to their default spot |
| `/fo minimap` | Show or hide the minimap icon |
| `/fo debug` | Open a window with details about how settings were loaded, which you can copy into a bug report |

### Manual macros

If you'd rather write the macros yourself:

```
/click FoodOptimizerFoodButton
```

```
/click FoodOptimizerDrinkButton
```

```
/click FoodOptimizerHealthPotionButton
```

```
/click FoodOptimizerManaPotionButton
```

For potions, prefer the **Create macro** button: those macros fall back to your next potion during combat, `/click` doesn't.

## Notes

- WoW doesn't let addons use items on their own, so eating always needs a key press or click. The addon only picks *what* gets eaten.
- Items that restore both health and mana (like Conjured Mana Biscuits or Rejuvenation Potions) show up on both tabs. Untick them on the tab you don't want them used from.
- Anything that instantly restores health or mana shows up as a potion, including mage mana gems and Demonic/Dark Runes. Untick what you don't want used. Healthstones aren't included.
- The game doesn't let addons change buttons or macros during combat. The **Health Potion** and **Mana Potion macros** work around this: if you run out of one potion type mid-fight, they use the next one in your list (up to 5 potion types). The on-screen buttons and `/click` macros switch to the next item only when combat ends.
- The potion macros use potions by item, not from a specific bag slot. So unlike food, they don't always come from your smallest stack.
- Tooltip reading only works on English game clients.
- Built for Classic clients 1.15.x and 1.60.x.
