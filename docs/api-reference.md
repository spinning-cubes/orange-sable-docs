# OrangeSable API Reference
*Based on Protocol 4 of OrangeSable, subject to change.*

## `main.registerBlock`
```javascript
main.registerBlock({
    name: "block_name",
    description: "Block description",
    isTransparent: false,
    isFluid: false,
    isSolid: true,
    isSelectable: true,
    actsTransparent: false,
    renderType: "node",
    transparentType: "cutout",
    ambientOcclusion: true,
    textureAlign: "world",
    nodebox: undefined,
    texture: function(face, x, y, z, world, part) {
        return "block_name";
    }
});
```

### `name`: String

Returns the ID of the block as a string.

### `description`: String

Returns the description of the block as a string.

### `texture`: Function

The function should return a string representing the texture to use for the given face.

- `face`: The face of the block being rendered.
- `x`: The x coordinate of the block.
- `y`: The y coordinate of the block.
- `z`: The z coordinate of the block.
- `world`: The world object.
- `part`: The part of the block being rendered.

### `nodebox`: Array

Each element in the array is an array of 6 numbers representing the bounding box of the block in the format `[x1, y1, z1, x2, y2, z2]`.  

Additionally, you are able to include a string in the first element of a nodebox array, which is able to be used in the `texture` function. It will be passed to the `part` argument, allowing for custom per-nodebox textures. An example of this is `['part1', -0.25, -0.5, -0.25, 0.25, 0.0, 0.25]`.

### `isTransparent`: Boolean

Whether the block is transparent.

### `isFluid`: Boolean

Whether the block is a fluid.

### `isSolid`: Boolean

Whether the block is solid.

### `isSelectable`: Boolean

Whether the block is selectable.

### `actsTransparent`: Boolean

Whether the block acts transparent.

### `renderType`: String

The render type of the block. Can be `node` or `mesh`.

### `transparentType`: String

The transparent type of the block. Can be `cutout` or `blend`.

### `ambientOcclusion`: Boolean

Whether the block has ambient occlusion.

### `textureAlign`: String

How this block will render textures relative to the block face/nodebox.

Can be one of the following (note that the dash is optional): 

- `top-left`
- `top-right`
- `bottom-left`
- `bottom-right`
- `world`



## `main.include`
```javascript
main.include(path);
```

Includes another JavaScript file. This is useful for organizing code into multiple files.

### `path`: String
The path to the file to include.



## `main.registerDecoration`
```javascript
main.registerDecoration({
    node: 'block_name', 
    density: 0.5,
    minHeight: 0,
    maxHeight: 64,
    spread: 16,
    biome: '*',
    generatesOn: '*'
});
```

### `node`: String
The ID of the node to spawn.

### `density`: Number
The density of the decoration. This is a number between 0 and 1.

### `minHeight`: Number
The minimum height of the decoration.

### `maxHeight`: Number
The maximum height of the decoration.

### `spread`: Number
The spread of the decoration. This is a number between 0 and 1.

### `generatesOn`: String | Array
The block ID(s) to spawn the decoration on. Can be '*' for all blocks.
If an array is specified it will only generate on those block IDs.

**`biome`: String**  
*This feature is not supported yet.*  
The biome to spawn the decoration in. Can be '*' for all biomes.