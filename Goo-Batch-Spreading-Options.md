The config file is pretty extensive, as this mod is designed to be used by pack authors. If you'd like to see a config option added that isn't listed below, please submit a feature request via github. 

Most of the features are well documented in the config files, but some further detail on complex ones is contained below. As a note, under normal circumstances, goo shouldn't easily hit these limits, however if you're doing testing or trying to speed up the goo spread you may run into these limits and want to adjust them.

Spread Queuing Options:
When a goo block attempts to spread to an adjacent block, instead of happening immediately, it adds this change to a list which is processed every so often on a server. This significantly helps with FPS and TPS issues that large amounts of goo spread might normally cause. 

The changes are grouped by chunk, and the server only processes a few chunks at a time using a FIFO queue. By default, 10 chunks are updated at once every 20 ticks (or 1 second). If 100 chunks need to be updated, it takes at most 10 seconds to process the entire queue. 

The following config options affect this setting:

maxBlockChanges: The maximum number of goo blocks that can cause a blockchange per chunk in a single tick. Once this limit is reached, that chunk's goo won't spread any more until that chunk is processed. 

maxChunkQueue: How many chunks can exist in the queue at once. Once this limit is reached, no further chunks can be affected by goo until the server processes a batch. 

batchSpread: Whether or not we use the spread system described above. If set to false, goo will immediately turn the adjacent block into goo. This will severely affect performance. 

gooSpreadFrequency: How often (in ticks) the server processes a batch of chunks. If left at the default 20, this means a batch of chunks will be processed every 1 second. Lowering this value will make goo spread faster in certain conditions. 

maxChunkChanges: How many chunks to process in a batch. By default, this means that 10 chunks are changed every 20 seconds. Increasing this value will allow goo to spread faster, as more chunks will be processed every <gooSpreadFrequency> ticks.