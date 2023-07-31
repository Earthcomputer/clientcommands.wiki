# `/cenchant`

The `/cenchant` command lets you manipulate what enchantments you get from enchanting in the enchantment table.  
One can choose whatever enchantment(s) they want as long as they are possible to get from the enchantment table.  

## Requirements

* Item to enchant
* Dummy item (that can be enchanted)
* Stacks of any item (for dropping)
* Enchantment table with fifteen (15) bookcases
* Lapis Lazuli
* XP levels (plus dummy item XP level)
* The [`tempRule`](https://github.com/Earthcomputer/clientcommands/wiki/ctemprule) `enchantingPrediction` is set to `true`
* A cracked player rng
* Server RNG-Manipulation works on ([more information](https://github.com/Earthcomputer/clientcommands/wiki/RNG#servers-and-rng))

## Usage

```sh
/cenchant [<--simulate>] <item> (with|without|exactly) <enchantment> <level> ...
```

## Example

_With all requirements_  
1. Crack the player rng using `/ccrackrng`  
&nbsp;&nbsp;&nbsp;&nbsp;With player rng cracked you must not sprint, drop items, etc.
1. Typing `/cenchant <item you wish to enchant> with <enchantment you wish> ...` will automatically drop items for you  
&nbsp;&nbsp;&nbsp;&nbsp;Example enchantment: `/cenchant minecraft:bow with minecraft:flame * with minecraft:infinity *`
1. You must now enchant a dummy item
1. If successful chat will read "Your enchantment seed is ready". This will also tell you the bookshelf number and the enchantment level (or slot) for your item.
1. Now enchant!
