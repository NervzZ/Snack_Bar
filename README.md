# Snack Bar

Clickable slots that always show the best food and water in your bags, and your best health and mana potions if you want them. Made for WoW Forever.

## What it does

- **Always the best item.** Each slot shows the item in your bags that restores the most and that you can use at your level. Between equal items the cheapest goes first, so conjured food and water are used before bought ones.
- **Saves your special food.** Food that gives a buff, combined potions and potions with side effects are only used when nothing else is left.
- **Optional potions.** The health and mana potion slots are off by default. When you carry fewer than five of your best potion, the same button also holds the next best ones, so it keeps working during a fight.
- **Knows where items work.** Battleground food and potions only show up where they can be used.
- **Stays out of the way.** Empty slots are hidden, and the bars can be set to show only on mouse hover.

The game does not allow addons to change buttons in combat. If you loot better food during a fight, the slot switches to it when the fight ends.

## Options

Type `/snack` to choose:

- which slots are shown
- a key for each slot
- healthstones as health potions
- use stealth first (Stealth when you eat or drink)
- potions on their own bar, or attached to the food and water bar in a line or a square
- horizontal or vertical
- size, gap and position, with numbers you can type
- show only on mouse hover
- lock the bars

To move a bar, bring the mouse close to it and drag the small tab that appears.

To give a slot a key, click the box under it and press a key, or mouse button 3, 4 or 5, with Shift, Ctrl or Alt if you like. Escape cancels and right-click clears it. While Snack Bar is loaded, the key is used for the slot instead of anything else the game has on that key.

Settings are saved per character. Items are recognized in every client language; the options window is in English.

Healthstones can count as health potions (an option), ranked by how much they heal. They have their own cooldown, so a click never uses a healthstone and a potion together. Mana gems and bandages are not included.

With **Use stealth first**, a click on food or water also casts Stealth when you know it and it is ready. The food or drink is used first and Stealth right after, because using an item ends Stealth, while Stealth can be cast during a meal.

## Development

`addon/Snack_Bar` is the addon folder. The item data in `Data.lua` is generated from the game client's tables, which the script downloads:

    python tools/build_data.py 1.60.1.71037

The offline tests need `pip install lupa`:

    python tools/test_snackbar.py

Changes go to `main` by pull request. A pull request that changes the addon raises the version in `Snack_Bar.toc` and adds it to `CHANGELOG.md`. Merging it publishes that version.

## License

MIT, see [LICENSE](LICENSE).
