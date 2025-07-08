Liby version 3 brings many new features, like rendering obj models, a custom model and blockstate format and a revamped registration system.

**As of now version 3 has not been released**

## Liby Model Format
The liby model format allows you to have three axis rotation that is not bound to minecrafts 22.5° turns.

For starters we need to define the format, that is as simple as just adding a property "format" with the value "liby"
```json
{
    "format": "liby"
}
```

The second biggest difference between a normal minecraft model and a liby model is the rotation property of an element.
```json
{
    "format": "liby",
    "textures": {
        "0": "block/dirt",
        "particle": "block/dirt"
    },
    "elements": [
        {
            "from": [0, 0, 0],
            "to": [16, 16, 16],
            "rotation": {
                "x": 0, 
                "y": 10, 
                "z": 0, 
                "origin": [0, 0, 0]
            },
            "faces": {
                "north": {"uv": [0, 0, 16, 16], "texture": "#0"},
                "east": {"uv": [0, 0, 16, 16], "texture": "#0"},
                "south": {"uv": [0, 0, 16, 16], "texture": "#0"},
                "west": {"uv": [0, 0, 16, 16], "texture": "#0"},
                "up": {"uv": [0, 0, 16, 16], "texture": "#0"},
                "down": {"uv": [0, 0, 16, 16], "texture": "#0"}
            }
        }
    ]
}
```

## Liby Blockstate Format

As like the liby model format, the blockstate format also allows free rotation in all three axis.
```json
{
  "format": "liby",
  "variants": {
    "": {
      "model": "test_mod:block/test_block",
      "x": 35,
      "y": 45,
      "z": 0
    }
  }
}
```