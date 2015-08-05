This is the specification for model files. (`data/models/*.json`)

```json5
{
  // The name of the model
  "name": "tree",

  // The size of the model in tiles
  "size": [2,2],

  // The sprite data for the model
  "sprite_data": {
    "type": "continuous",
    "start_tile": [0,0]
  },

  // The "collision data" for the model
  "occupied_tiles": [ [0,1], [1,1] ]
}
```



#### name

This is an arbitrary name for the model. Conventionally, this should match the filename (without ".json".)



#### size

This is the size of the model in tiles. If a model is not contiguous for whatever reason, these dimensions should encompass the whole object. Relative positions of the parts of a non-contiguous model cannot change.



#### sprite_data

This structure contains the sprite data for the model.

##### type

This key is the type of the sprite data.