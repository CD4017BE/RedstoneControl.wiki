The **controlled Item Placer** ![](item/placer.png) is a very versatile machine that can not only place blocks but essentially automate almost any possible player right-click interaction with blocks and items.

Any items that should be used during operation, such as placing blocks for example, must be put into the machine's inventory. This can be done manually if you open the machine's GUI by right-click on the block or they can be piped in through the different block sides by automation. When you hover over a slot, a little animation in the top right of the GUI will show you which sides you would have to connect with item pipes to access that part of the inventory.

You will notice that the machine inventory is organized exactly like a player inventory with slots for armor, off-hand, main inventory and hot bar with the currently equipped slot being marked with a red frame. Items placed into these slots have mostly the same effect as they would in your inventory when right-clicking something in the world.

### Operation
Like the [controlled Block Breaker](Block-Breaker#operation) it interacts with blocks via [Block Reference](Block-References).
Again changing the clock input signal triggers the right-click interaction (performed during following Entity tick phase) and the status output signal then tells the result:
- `-1`: "pass", neither the block nor the item consumed the interaction event which usually means nothing happened. (for example if you right-click a stone block with empty hand)
- `0`: "success", either the block or the item consumed the interaction event successfully and ... did something.
- `1`: "failure", the item signaled that the interaction failed. (this happens for example if you try to place a block somewhere it can't be placed)
- `2`: operation couldn't be performed due to insufficient energy supply.

### Configuration
There is an additional `Configuration input` to fine tune the machine's behavior since there is a bit more to right-clicking items than just "do it". There are quite a lot of different options and parameters so to avoid a big mess of ports and wires, these are all binary packed together into a single signal (in most cases you would just use constant plugs or read them of a [RAM lookup table](Memory) anyways). 

The top row of the GUI displays the current state of all settings and tell you what bits in the signal they are controlled with when you hover over them. This bit arrangement is listed on the item tool-tip as well:
- **0x1f (bit 0...5)**: The currently equipped slot for main hand. This number can go from 0 up to 35 because the machine has super powers and can use its entire 36 slot main inventory as "hot bar".
*You can use this number directly as the signal itself if you're not interested in any of the other configurations.*
- **0x300 (bit 8...9)**: Horizontal look orientation in clockwise (viewed from above) 90° steps starting with looking from the Block Reference's block side (or north if it's up/down) towards the block's center.
- **0xC00 (bit 10...11)**: Vertical look orientation in 90° steps: 0 = looking forward, 1 = looking up from below, 2 = looking from behind (upside down), 3 = looking down from above.
- **0x1000 (bit 12)**: Set bit if player should be sneaking.
- **0x4000 (bit 14)**: Set bit to force fail operation if a non replaceable block already exists at the location, unset bit to allow item usage against existing block (would potentially cause blocks to be placed to its sides).
- **0x8000 (bit 15)**: Set bit to use item in air (needed for buckets to work), unset bit to use item against block (even if there is no block it will still pretend its a usage on block so block items can be placed in mid air).
- **0x0F0000 (bit 16...19)**: Ray-trace hit target from left to right in units of 1/16 block (relative to look orientation).
- **0xF00000 (bit 20...23)**: Ray-trace hit target from bottom to top in units of 1/16 block (relative to look orientation).

The equipment slot is probably the most useful configuration and thanks to the extended hot bar feature it could serve directly as **block palette index** for building constructions if you have a supply mechanism that keeps the slots filled.