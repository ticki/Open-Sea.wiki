This is the specification for model files. (`data/models/*.json`) All units are tiles (16x16 pixels) unless specified otherwise.



# Keys

#### name

This is an arbitrary name for the model. Conventionally, this should match the filename (without ".json".)


#### size

This is the size of the model in tiles. If a model is not contiguous for whatever reason, these dimensions should encompass the whole object. Relative positions of the parts of a non-contiguous model cannot change.


#### sprite_data

This list contains the data for the sprites of the model.

Key        | Default?        | Type         | Description
-----------|-----------------|--------------|------------
`cut_from` | Required        | `[u32, u32]` | Where from the image to cut the graphic
`file`     | `"tileset.png"` | `string`     | The path to the image, relative to `data/graphics`
`frame`    | `0`             | `u32`        | The `frame` the graphic belongs to
`pin_to`   | `[0, 0]`        | `[u32, u32]` | Where the graphic should be drawn relative to the model
`size`     | `[1, 1]`        | `[u32, u32]` | The size of the rectangle cut from the image
`sprite`   | `"default"`     | `string`     | The sprite of the model that this graphic belongs to
`with`     | N/A             | `structure`  | A set of graphic structures containing different defaults

This is a hair complex, so check out the examples.


#### occupied_tiles

The elements of this list take one of these two forms:

- `{ "individual": [ [3,4], [4,4], [5,4] ] }`
- `{ "rectangle": { "start": [3,4], "size": [3,1] } }`

The two examples are equivalent.



# Examples

####


#### tree

Here's a model for a 2x2 tile tree. Its "collision box" is just the bottom two tiles.

```json5
// Contents of the file data/models/tree.json
{
  // The name of the model
  "name": "tree",

  // The tree is 2 tiles wide, and 2 tiles high
  "size": [2,2],

  // The sprite is in a contiguous block in the default tileset, 4 tiles
  // from the left and 2 from the top
  "sprite_data": [
    { "cut_from": [4,2], "size": [2,2] }
  ],

  // The tree only occupies its bottom two tiles (entities can sit behind
  // the tree)
  "occupied_tiles": [
    { "individual": [ [0,1], [1,1] ] }
  ]
}
```