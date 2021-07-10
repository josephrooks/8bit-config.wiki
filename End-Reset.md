End resets can be done while the server is running. However, it's a good idea to restart the server after completing all of the steps below.

## Procedure

### 1. Set the worldborder (plugin, not vanilla) corners to the corners of the preserved area (the 4k square centered on 0,0):

`/wb world_the_end setcorners 2000 2000 -2000 -2000`


### 2. Run and then confirm the trim command:

`/wb world_the_end trim 5000 0`

`/wb trim confirm`


### 3. Set the corners back to their original value to make a 40k squared area:

`/wb world_the_end setcorners 20000 20000 -20000 -20000`


### 4. Pre-generate the terrain to the worldborder:

`/wb world_the_end fill 10 200`