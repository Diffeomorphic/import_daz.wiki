## Set UDIM Tile ##

The Merge Geograft tool now automatically selects the right tile for geograft UVs, so this tool is somewhat obsolete.

Before we make UDIM materials we must ensure that the geograft UV coordinates are located on the right UV tile. The nipple and genitals UVs are located on tile 1001, but the torso is on tile 1002.

![wrong tile.png](images/2136567036-wrong_tile.png)

Press Set UDIM Tile to fix this problem. In the dialog we specify which materials should be moved (the nipple and genitals materials), and to which tile to move them (1002).

![set tile.png](images/3197527568-set_tile.png)

All geograft UVs are now located on tile 1002, just as the torso is.

![right tile.png](images/2961148793-right_tile.png)

If you don't intend to combine the body materials into a single UDIM material, there is no need to move the geograft UVs to a specific tile, since textures are set to repeat by default. On the other hand, moving the UVs to the right tile never hurts.