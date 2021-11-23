# `/cenchant`

The `/cenchant` command let's you manipulate the what enchantments you gain from enchanting in the enchantment table.  
One can choose what ever enchantments he want's as long as they are possible to get from the enchantment table.  

## Requirements

* Item to enchant
* Dummy item(that can be enchanted)
* Stacks of any item (for dropping)
* Enchantment table with fifteen (15) bookcases
* Lapis Lazuli
* XP levels (plus dummy item XP level)
* The `tempRule` `enchantingPrediction` is set to `true`
* A cracked player rng
* Server RNG-Manipulation works on ([more information](https://github.com/Earthcomputer/clientcommands/wiki/RNG#servers-and-rng))

## Usage

```sh
/cenchant [<--simulate>] <item> (with|without) <enchantment> <level> ...
```

## Example

_With all requirements_  
1. Crack the player rng using `/ccrackrng`  
&nbsp;&nbsp;&nbsp;&nbsp;With player rng cracked you must not sprint, drop items, etc.
2. Open enchantment table and place item in slot
3. Press "Add Info" in top right corner
4. Exit and block off a bookshelf with torch (eg. leaving fourteen (14) bookshelves open to the enchantment table)
5. Repeat the previous three (3) steps (Step 2, 3 and 4) until "Enchantment Crack State: Uncracked" (in top left corner) reads "Enchantment Crack State: Cracked"
6. Now that the "Enchantment Crack State" is "Cracked" you can use `/cenchant` to manipulate your enchantment
7. Typing `/cenchant <item you wish to enchant> with <enchantment you wish> ...` will automatically drop items for you  
&nbsp;&nbsp;&nbsp;&nbsp;Example enchantment: `/cenchant minecraft:bow with minecraft:flame * with minecraft:infinity *`
8. You must now enchant a dummy item
9. If successful chat will read "Your enchantment seed is ready". This will also tell you the bookshelf number and the enchantment level (or slot) for your item.
10. Now enchant!
