# How to:

## Set up:
### General:
* Fishing rod (doesn't need enchantments)
* Fishing area 2 blocks horizontally in each direction from the bobber and 2 blocks vertically up or down. (5x5x2)
* Lilly Pad
* Ping under 90ms?
* Non-paper server

### Commands:
Set fishingManipulation true: `/ctemprule set fishingManipulation true`

## Steps:
1. Add goal to `cfish`<br>
`/cfish <add-goal> with wanted_enchantment_A <level> with wanted_enchantment_B <level> without unwanted_enchantment_A <level>`<br>
For Example: `/cfish add-enchanted-goal minecraft:enchanted_book with minecraft:feather_falling 2 without minecraft:depth_strider *`<br>
2. Place Lilly Pad in fishing area
3. Cast rod making sure the bobber is fully submerged in the water (under lilly pad or block)
4. `/cfish` will auto reel for you. To recast, use the afk argument for /cfish.

[**Proper tutorial video by Earthcomputer**](https://www.youtube.com/watch?v=-kJoNBWDBn0)