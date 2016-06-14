## Old System

At first the light system wasn't based on light sources. It was based on the adjacent tiles of a tile.  
Each angle of a tile was either lit or not. To determine if a certain angle was lit we checked the adjacent tiles of the current tile and event the adjacent of the adjacents.  
These checks where not done once a frame as it would be too heavy to compute so they where done upon heavy updates only (see Tile Updates wiki page).

## New System

The new lighting system uses sources to calculate the light level of a tile. This does not allow any gradient in a same tile but allows to have a more natural gradient over many tiles.  
The light level of a tile is computed using four variables :
 - distance to source
 - range of source
 - color of source
 - intensity of source

**The operation used is (pseudo-code) :**  

```
flat = 0.25 * range
distanceFade = 1
if (distance > flat)
    distanceFade = (range-distance) / (range-flat)
if (distanceFade < 0)
    distanceFade = 0

redLight = srcRed * srcIntensity * distanceFade
greenLight = srcGreen * srcIntensity * distanceFade
blueLight = srcBlue * srcIntensity * distanceFade
```

Here is a graphical view of the equation for:  
```
distance = 15
```
![](https://github.com/Xenation/ProjetS2/blob/master/docs/images/DistanceFadeExemple.png)

Even if this equation caps the light level at 1 for a single source. When there is multiple sources close to each other the light level will add up making something bigger than 1.  
This is fixed in the shader where if the light level for a certain color is greater than 1 all the colors will be lowered so that the color mix is the same but no color goes over 1.