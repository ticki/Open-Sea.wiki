This is the specification for model files. (`data/models/*.json`)



# Keys

#### name

This is an arbitrary name for the model. Conventionally, this should match the filename (without ".json".)



#### size

This is the size of the model in tiles. If a model is not contiguous for whatever reason, these dimensions should encompass the whole object. Relative positions of the parts of a non-contiguous model cannot change.



#### sprite_data

This list contains the sprite data for the model. Each item in `sprite_data` is a structure containing one or `sprite_data` keys. Each of these structures is evaluated and then all the data is composed to form the full graphic for the model. Here is a full list of valid `sprite_data` keys:

Key        | Default?      | Type         | Description
-----------|---------------|--------------|------------
`cut_from` | Required      | `[u32, u32]` | Where from the image to cut the tiles
`file`     | `tileset.png` | `string`     | The path to the image, relative to `data/graphics`
`pin_to`   | `[0, 0]`      | `[u32, u32]` | Where the graphic should be drawn relative to the model
`size`     | Size of model | `[u32, u32]` | The size of the rectangle cut from the image



#### occupied_tiles

This is a list of tiles which the model occupies, relative to the model, of course.



# Example

```json5
{
  // The name of the model
  "name": "tree",

  // The size of the model in tiles
  "size": [2,2],

  // The sprite data for the model
  "sprite_data": [{ "cut_from": [4,2] }],

  // The "collision data" for the model
  "occupied_tiles": [ [0,1], [1,1] ]
}
```