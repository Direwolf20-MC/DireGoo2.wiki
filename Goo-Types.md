Goo Types:

There are two types of goo. Normal Goo and Terrain goo. 

![](https://github.com/Direwolf20-MC/DireGoo2/blob/master/src/main/resources/assets/diregoo/textures/block/gooblock.png?raw=true)
Normal goo: Goo will randomly turn any adjacent block into goo. The original blockstate and tile entity data are remembered, and can be restored by melting the goo using an item or block that melts goo. If the goo block is broken, this remembered data is lost. 

![](https://github.com/Direwolf20-MC/DireGoo2/blob/master/src/main/resources/assets/diregoo/textures/block/gooblockterrain.png?raw=true)
Terrain goo: Works the same as Normal Goo but will ignore air blocks. 

![](https://github.com/Direwolf20-MC/DireGoo2/blob/master/src/main/resources/assets/diregoo/textures/block/gooblockfrozen.png?raw=true)
Frozen goo: Frozen goo will not spread, but eventually defrosts after a random amount of time. Both types of goo can be frozen using certain items or blocks.

Some notes about Goo:

Goo can only spread in a range around players. This range is set in the config file and defaults to 100. 
Goo can be added to worldgen via a config option, but for obvious safety reasons this is disabled by default. Enable it if you want worldgen. Each type of goo has its own worldgen options.  
Goo is not craftable and cannot be silk touched. 
Breaking goo with a pickaxe will destroy the original block that was consumed, but will drop an item which is used to craft all the other items in this mod.

