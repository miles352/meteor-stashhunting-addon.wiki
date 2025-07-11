# ElytraFlyPlusPlus
## Description
This module provides some additional uses of an elytra. While the module is enabled and you are wearing an elytra, you will always be "flying" which can be useful for easily bouncing around or jumping 2 blocks high.

## Settings
**Toggle Elytra** - This will switch your chest piece to an elytra on activation and back to a chestplate on deactivation.
**Bounce** - Enabling this setting will enable the other options related to elytra bounce.
- **Lock Pitch** - This will set your pitch depending on what you enable next.
    - **Auto Adjust Pitch** - If enabled, pitch will be set based on speed, otherwise it is directly set.
    - **Pitch** - When Auto Adjust Pitch is disabled, pitch will be set to whatever number you put here.
    - **Speed** - When Auto Adjust Pitch is enabled, pitch will be set automatically to try to get you to the speed you set here (in bps).
- **Lock Yaw** - If this is enabled, your yaw will be automatically set. The yaw is determined by the closest 45 degree angle when activating the module.
- **Use Custom Yaw** - This only needs to be enabled if you would like to use an angle that is not a multiple of 45, for example 32.
  - **Yaw** - The custom yaw you want to use. This needs to be set if you want the obstacle passer to work on a non 45 angle, even if you don't want to lock yaw.
 - **Y Motion Boost** - Uses a bypass for grim on 2b2t to allow you to bounce up to 105 bps.

**Highway Obstacle Passer** - Enables the highway obstacle passer and all the settings related to it.
- **Use Custom Start Position** - The default start position is (0, 0, 0), so this only needs to be set if the highway you are on does not pass through the origin. For example: ringroads, diamonds, random tunnels, etc.
  - **Start Position** - The start position. Click "Set Here" on the highway/tunnel where you want the obstacle passer to path find to. The Y value is ignored.
- **Away From Start Position** - If enabled, you will go away from the start position, if disabled you will go towards it.
- **Distance** - The distance in blocks that the obstacle passer should place the baritone goal.
- **Y Level** - The Y level of the highway/tunnel. It is important to have this correct or the obstacle passer will not work. Some clients show this value as the Y level at your head; to be sure you have the correct number open the f3 menu, look at the ground, and use the Y value from the targeted block shown on the right of the menu.
- **Avoid Portal Traps** - If this is enabled, newly loaded chunks will be scanned for portals that have another portal or a block behind them and use baritone to avoid them.
  - **Portal Avoid Distance** - This is the distance in blocks before the portal trap where bounce will be paused and baritone will go around the portal.
  - **Portal Scan Width** - This is the width in the direction of the highway, centered at the start position, which will be scanned for possible portal traps.