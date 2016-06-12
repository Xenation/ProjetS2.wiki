## Chunk Map

### Storage

A Chunk Map is used to store chunk using their position. A Chunk Map is only a map that links a Chunk to a Vector2i.  
The reason to store chunks using their position is to be able to load the tiles of only a limited amount of chunk depending on their position. This is used to optimise rendering, collisions, updates and lighting.

![ChunkMap](https://github.com/Xenation/ProjetS2/blob/master/docs/images/ChunkMap.png)

## Chunks

### Position

A chunk position is the world position divided by the number of tiles in a chunk `worldPos/chunkSize` it's an integer.  
The size of a chunk is 16 tiles, meaning 256 tiles in a single chunk.

### Storage

A Chunk stores tiles in a more complicated manner than the Chunk Map does for Chunks.  
Tiles are stored using their variant all the tiles with the same variant are stored in a same list.  
That way we can optimise the rendering by loading the same variant once per chunk.

![Chunk](https://github.com/Xenation/ProjetS2/blob/master/docs/images/Chunk.png)