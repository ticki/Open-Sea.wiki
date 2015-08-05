This is the specification for model files. (`data/models/*.json`) All units are tiles (16x16 pixels) unless specified otherwise.



# Keys

#### name

This is an arbitrary name for the model. Conventionally, this should match the filename (without ".json".)



#### size

This is the size of the model in tiles. If a model is not contiguous for whatever reason, these dimensions should encompass the whole object. Relative positions of the parts of a non-contiguous model cannot change.



#### sprite_data (WIP)

This list contains the data for the sprites of the model.

In this 

Each item in `sprite_data` contains keys. Here is a full list of valid keys:

Key        | Default?        | Type         | Description
-----------|-----------------|--------------|------------
`cut_from` | Required        | `[u32, u32]` | Where from the image to cut the tiles
`file`     | `"tileset.png"` | `string`     | The path to the image, relative to `data/graphics`
`frame`    | `0`             | `u32`        | The `frame` the graphic belongs to
`pin_to`   | `[0, 0]`        | `[u32, u32]` | Where the graphic should be drawn relative to the model
`size`     | Size of model   | `[u32, u32]` | The size of the rectangle cut from the image
`sprite`   | `"default"`     | `string`     | 



#### occupied_tiles

This is a list of tiles which the model occupies, relative to the model, of course.



# Examples

Here's a model for a tree.

```json5
// Contents of the file data/models/tree.json
{
  // The name of the model
  "name": "tree",

  // The tree is 2 tiles wide, and 2 tiles high
  "size": [2,2],

  // The sprite is in a contiguous block in the default tileset, 4 tiles from the left and 2 from the top
  "sprite_data": {
    // The default (and only) sprite
    "default": [ { "cut_from": [4,2] } ]
  },

  // The tree only occupies its bottom two tiles (entities can sit behind the tree)
  "occupied_tiles": [ [0,1], [1,1] ]
}
```