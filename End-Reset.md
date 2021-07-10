End resets can be done while the server is running. However, it's a good idea to restart the server when convenient, sometime after completing all of the steps below. Note that these instructions are for the Worldborder plugin, not vanilla Minecraft's built-in world border feature.

### Procedure

Before starting, check who is currently in the End using `/mvwho` and then warn everyone not to enter the End for about 15 minutes.

<br>**Set the worldborder corners to the corners of the preserved area (the 4k square centered on 0,0):**

`/wb world_the_end setcorners 2000 2000 -2000 -2000`

<br>**Run and then confirm the trim command:**

`/wb world_the_end trim 5000 0`

`/wb trim confirm`

<br>**Set the corners back to their original value to make a 40k squared area:**

`/wb world_the_end setcorners 20000 20000 -20000 -20000`

<br>**Pre-generate the terrain to the worldborder:**

`/wb world_the_end fill 10 200`