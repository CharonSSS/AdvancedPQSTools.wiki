
The BoundedDecalPQS mod is intended to be a more sophisticated replacement for the typical MapDecal and MapDecalTangent pqs mods.

The BoundedDecalPQS lets the user specify a top, bottom, left and right bounds for the PQS mod rather than just a generic radius value.

All textures should be in equirectangular projection otherwise texture sampling may look skewed.

---

Example Node:
```
BoundedDecal
{
    heightMap = Sol-Addons/PluginData/03_Earth/Tiles/n27w100_Height.dds
    colorMap  = Sol-Addons/PluginData/03_Earth/Tiles/n27w100_Color.dds
    offset = 41.84808880750744
    deformity = 1477.4519111924926
    maxLong = -99
    minLong = -100
    maxLat = 27
    minLat = 26
    order = 21
}
```

`heightMap` - A 8 bit or 16 bit grayscale height

`colorMap` - A 24 bit colormap, recommended format is DXT1

`offset ` - Vertical displacement

`deformity` - The vertical deformity

The height of a given pixel is: `(DN)/2^BitDepth * deformity + offset`, where DN is the digital number which is the actual byte value in the texture.

`maxLong` - East-most longitude value (-180 - 180)

`minLong` - West-most longitude value (-180 - 180)

`maxLat` - North-most latitude value (-90 - 90)

`minLat` - South-most latitude value (-90 - 90)

---

### Warnings

If you have a config that crosses 90 in longitude you may have to swap the minLong and maxLong values.