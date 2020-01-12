There are several machines that interact with blocks but instead of being placed adjacent to their target block, they are connected via what is called **Block References**.

These are provided and used by devices via ![](port/blockRef.png) **Block Reference ports** which are connected to each other using ![](item/wire_b.png)**Block Reference Wire**. 

You can think of a **Block Reference** as basically being a signal that describes a **dimension**, a **block location** in that dimension and a **side** to access that block from. However the possibilities to create and manipulate **Block References** are quite limited compared to Redstone Signals. And they also have a limited life span of 16 ticks (default config. setting) which makes it impossible to permanently store a **Block Reference** in some kind of memory. But they are quite powerful nonetheless.

## Sources
If you don't connect anything to a **Block Reference input port**, it will point to the **void reference** which devices can't interacted with, so it's not very useful.

The simple way to create a valid **Block Reference** is using a ![](item/port_bri.png)**Block Access Socket**. It is placed on the side of a block like [Redstone Sockets](Signal-Transmission#Conversion-from/to-vanilla Redstone) are and outputs a constant Block Reference pointing to exactly that block accessed from that side.

The other highly advanced option is the ![](item/block_selector.png)**3D Block Selector**. It uses three regular numeric input signals to specify the (X, Y, Z) coordinates within a limited region relative to the device to create a **Block Reference** for. Its access side depends on the placement orientation of the device.

The region in which blocks can be selected is defined by ![](item/frame.png)**3D Block Frame** blocks that have to be placed in the 8 corners of a cuboid. The **3D Block Selector** then has to be placed either also as a corner or along an edge of the cuboid. The maximum size is 64x64x64 (default config. setting):  
*If you click "scan" while feeding non zero values into the coordinate inputs, it will attempt to find a frame of that size and show you the locations of missing Frame blocks. This may help in building the frame structure.*  
![](img/frame.png)

The coordinate value for each axis must be in range **0 <= x < size**, otherwise the block selector will output the **void reference**. By default the axes are aligned with the minecraft world coordinate system but you can mirror each axis using the **+/-** buttons on the block and combined with swapping input wires you can effectively re-orient the coordinate system to any possible configuration.
