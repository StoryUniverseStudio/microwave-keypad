# Microwave keypad

An adjustable microwave oven control panel for Blender, with flat buttons, a dark window for the digits and a button that opens the door.

![A white panel with grey buttons and a black one with white printing](images/preview.jpg)

- **Twenty-three buttons** with printed words and numbers, and no brand
- **The door button moves**
- **Any size:** the buttons and words stretch to fit
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Microwave keypad.blend`, or append the **Microwave keypad** object to your scene. Select it and change the settings in its **Microwave keypad** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials. All of them go with [Plastic](https://github.com/StoryUniverseStudio/plastic), apart from **Window**, which goes with [LED display](https://github.com/StoryUniverseStudio/led-display).

The middle of the bottom edge at the back is at the origin, and the buttons face the front. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width, Height, Depth | The size of the panel |
| Button pushed | Pushes in the one that opens the door |
| Labels | The printed words and numbers |
| Seed, Edge wear | Which rubbed edges it has, and how much |
| Panel, Keys, Open button | Materials for the solid parts |
| Window, Print, Trim | Materials for the dark window, the printing and the gaps |
| Detail | Hero, Standard or Background |

**There are no digits,** so that you can choose them. [Digit display](https://github.com/StoryUniverseStudio/digit-display) makes them. Put it 28.3 mm below the top edge, and 0.76 mm in front of the panel.

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "microwave-keypad:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Microwave keypad | 105 × 244 mm | For a compact oven |
| Large microwave keypad | 130 × 300 mm | For a bigger oven |

## Where the design comes from

The buttons are the usual ones on American microwaves. The layout is an estimate, and it isn't a copy of any maker's panel.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files. The words use the font that comes with Blender.

The pictures use [Plastic](https://github.com/StoryUniverseStudio/plastic), [LED display](https://github.com/StoryUniverseStudio/led-display) and [Digit display](https://github.com/StoryUniverseStudio/digit-display).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.0.0:** first version
