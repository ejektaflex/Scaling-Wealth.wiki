Editing mob drops is quite easy. All you need to do is edit `config/scalingwealth/drops.json`.

**Note**: The `drops.json` file can be reloaded by running `/scw reload`. If there are errors, it will tell you to check the console to see where you've tripped up. Loading a game with a faulty `drops.json` will cause a crash, giving a detailed error message about what went wrong whereas reloading the config in-game will just tell you what went wrong without crashing. For this reason, you should be editing the config files and reloading them in-game if you want to be efficient.

This file will allow you to edit the items that drop for each mob, and at what difficulty range they each drop.

### A Typical Entry
Here is an example of a typical entry in the config file:
```json
"minecraft:zombie": {
  "[0, 100]": [
    {
      "amount": "[1, 1]",
      "chance": 0.5,
      "item": "minecraft:cobblestone"
    }
  ],
  "[50, 150]": [
    {
      "amount": "[1, 1]",
      "chance": 0.25,
      "item": "minecraft:stone"
    }
  ]
}
```
Here is a description of each key:
* `minecraft:zombie` - A string describing the entity in question. You can get an entity's name via CraftTweaker.
  * `[0, 100]` - The interval of difficulty within which the nested items will drop. 
    * an itemstack entry
      * `amount` - (Optional, default: `[1, 1]`) The amount of this item that will drop. Could be anything, e.g. `[0, 4]`. This should be an open interval to avoid confusion.
      * `chance` - (Optional, default: `1.0`) The chance, out of 1.0 (100%), that this item will drop. Keep in mind that you can drop multiple items.
      * `item` - A string describing the item that drops.
      * `nbt` - (Optional, default: `null`) A JSON object containing the item's NBT data (experimental)



## Intervals
As you can see, the config makes use of intervals. Square brackets mean a that the range of numbers includes the given end number, but round parenthesis brackets mean that the range of brackets does *not* include the given end number. So:
 * `(0, 10)` == `0 < x < 10`.
 * `[0, 10]` == `0 <= x <= 10`.
 * `[0, 10)` == `0 <= x < 10`.
 * `(0, 10]` == `0 < x <= 10`.

### Reverse Intervals
I also added reverse intervals, so if you wanted to make it so that certain loot only drops when under difficulty level 50 and over difficulty level 100, you'd use `]50, 100[` (If including levels 50 and 100), or `)50, 100(` if not including those levels. So:
* `]0, 10[` == `x <= 0` or `x >= 10`
* `)0, 10(` == `x < 0` or `x > 10`
* `]0, 10(` == `x <= 0` or `x > 10`
* `)0, 10[` == `x < 10` or `x >= 10`




