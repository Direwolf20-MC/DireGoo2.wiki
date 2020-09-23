The following commands are available, most of which require Op on a server to execute. All commands are executed with /diregoo <command> and some require further options. Example: /diregoo cleararea 100

AnimateSpread: Enable or Disable spread animation. Rather than goo spreading with an animation effect, it'll just immediately turn the adjacent block into goo. 

CanSpread: Enable or disable the ability for all goo to spread. Setting to false stops all goo spreading immediately. 

ClearGoo: Resets goo in a radius around the player. Example: /diregoo cleargoo 25 will reset all gooblocks to their original block in a 25 block radius. Don't recommend going much higher than 100-150 at a time.

CountSpreadEntities: If you are curious how many goospreading entities are currently existing at the moment in a radius around the player. Example /diregoo countspreadentities 25.

GooDeathEvent: Similiar to the Goolimination Field Generator, this command forces goo to stop spreading and instead melt itself randomly. This is an admin command version of the block. 

PlayerSpreadRange: Adjusts the player spread range config option, which prevents goo from spreading when its too far away from any active player. 

ShowGrowthCounts: Goo spreading is queue'd and executes every second. This command will show how many blocks are queue'd, and how many chunks are currently being affected. Config options limit how many goo block and chunk changes can occur at a time. 

SpreadDelay: Adjusts the goo spread delay config option, which forces goo to spread faster than it normally would. By default this is disabled, with an option of -1. 

