# Microwave keypad: notes for AI agents

An adjustable microwave oven control panel for Blender, with flat buttons, a dark window for the digits and a button that opens the door. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Microwave keypad.blend", link=False) as (src, dst):
    dst.objects = ["Microwave keypad"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Microwave keypad"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Width"]).value = 0.13
getattr(modifier.properties.inputs, ids["Height"]).value = 0.3
getattr(modifier.properties.inputs, ids["Button pushed"]).value = 1.0
piece.update_tag()
```

## What to rely on

- **Origin:** the middle of the bottom edge, at the back. The panel faces -Y, with its front at Y = -Depth.
- **The window** is 28 mm high and 16 mm narrower than the panel. Its middle is 28 mm below the top, and its front is 0.7 mm in front of the panel.
- **Material slots:** `Panel`, `Keys`, `Open button`, `Window`, `Print`, `Trim`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- **Faces:** about 19,500 at Hero, 13,000 at Standard and 2,800 at Background, which has no printing.
- Units are metres.

## Known traps

- **The printing is flat and open on purpose.** In a recipe, give the piece `"open": true`.
- **Text can't be changed by a setting.** The words are in `ROWS` in the script.

## Change it

The script is `microwave-keypad/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Check the smallest and largest sizes, with the button in and out.
