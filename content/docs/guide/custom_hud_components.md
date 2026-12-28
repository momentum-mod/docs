---
title: Custom HUD Components
categories:
  - guide
tags:
  - hud
  - hud customizer
  - panorama
---

This guide covers how to make your own HUD customizer component

Custom components don't replace any of the game's files. Everything is added on top of the official HUD, so updates to the game won't break your component, and several custom components from different people can be installed at the same time.

{{< hint info >}} Custom components are installed through the `momentum/custom/` folder. If you haven't used it before, read [Overriding Custom Assets](/guide/override_custom_assets/) first. {{< /hint >}}

## How it works

A custom component is made of three files:

1. A **default layout file** (`.kv3`) that gives the component an ID, a default position and size, and default values for its settings.
2. A **layout file** (`.xml`) that defines the panels the component is made of.
3. A **script** (`.ts`) that registers the component with the HUD customizer and defines its settings.

When a map loads, the HUD customizer reads every default layout file in `cfg/hud/`. For every component ID in them that the official HUD doesn't have, it creates a panel with that ID, then loads the layout file named after that ID into it. The layout file includes the script, and the script registers the panel with the HUD customizer.

## Names and IDs

A custom component uses a handful of names. Some you choose freely, others have to match each other exactly. The example in this guide uses these:

| Name | Example | Where it comes from | Must match |
| :-- | :-- | :-- | :-- |
| Pack name | `custom-square` | You choose it. | Nothing. It's used for the pack's folder, feel free to choose anything but keep in mind simple names might result in clashes with packs of other people. |
| .kv3 Custom ID | `custom-square` | You choose it. | Nothing. Ideally it matches the pack name so that it's clear where it came from |
| Component ID | `CustomSquare` | The key in your `.kv3` file. This is the only place it's defined | The layout file name. |
| Layout file name | `customsquare.xml` | The file in `layout/hud/custom/` | The component ID **in lowercase**. |
| Script path | `scripts/hud/custom-square/custom-square.ts` | You choose it. | The `<include>` in your layout file. |

Rules for each name:

- **Pack name and file names** can use `a-z`, `0-9`, `_` and `-`.
- **Component ID** can only use letters, digits and `_`, and can't start with a digit. Hyphens aren't allowed, because `.kv3` keys can't contain them. It also has to be unique across every component installed, official or custom, so pick something specific to your pack.
- **`.kv3` file name** must start with `hud_default_`, or with `<gamemode>_default_` to override your defaults in one gamemode (see [Gamemode overrides](#gamemode-overrides)). End it with your pack name so it doesn't replace another pack's file.

{{< hint danger >}} Every file under `panorama/` must have a **lowercase** path. The game refuses to load scripts with uppercase letters anywhere in their path. This is why the layout file is named after the component ID in lowercase. {{< /hint >}}

## File structure

With the names above, the pack's files are laid out like this:

```
momentum/custom/custom-square/                        <- pack name
├── cfg/hud/hud_default_custom-square.kv3             <- hud_default_<custom id>.kv3
└── panorama/
    ├── layout/hud/custom/customsquare.xml            <- <component ID in lowercase>.xml
    └── scripts/hud/custom-square/custom-square.ts    <- any lowercase path
```

## Step 1 - Default layout file

Create `cfg/hud/hud_default_custom-square.kv3`:

```
<!-- kv3 encoding:text:version{e21c7f3c-8a33-41c5-9977-a76d3a32aa0d} format:generic:version{7412167c-06e9-4698-aff2-e63eb59037e7} -->
{
    CustomSquare =
    {
        enabled = true
        offsetX = 910
        offsetY = 490
        width = 100
        height = 100
        dynamicStyles =
        {
            color = "rgba(255, 0, 0, 1)"
        }
    }
}
```

{{< hint warning >}} Always keep the first line of the file (`<!-- kv3 encoding:text:version{...} format:generic:version{...} -->`) exactly as shown, in every `.kv3` file you make. It tells the game how to read the file, and if it's changed in any way the file won't load. {{< /hint >}}

`CustomSquare` is the **component ID**. The HUD customizer gives your component's panel this ID, and looks for its layout file under the ID in lowercase. A single `.kv3` file can define several components.

| Key | Description |
| :-- | :-- |
| `enabled` | Whether the component is visible by default. |
| `offsetX` | Distance from the left of the screen, in pixels on a 1920x1080 screen. |
| `offsetY` | Distance from the top of the screen, in pixels on a 1920x1080 screen. |
| `width` | Width in pixels. Optional, if left out the component fits its contents. |
| `height` | Height in pixels. Optional, if left out the component fits its contents. |
| `dynamicStyles` | Default values for the component's settings, keyed by the setting IDs from the script in step 3. **Every setting needs a value.** |

With a 100x100 square, an offset of 910, 490 puts it in the middle of the screen.

### Gamemode overrides

To use different defaults in one gamemode, add a second file named `<gamemode>_default_<custom id>.kv3`, e.g. `surf_default_custom-square.kv3`. In that gamemode it's applied on top of `hud_default_<custom id>.kv3`, so it only needs the values you want to change.

Adding the file below would mean offsetY would be 490 in every gamemode, except for surf in which it would be 100.

All other settings would share defaults across all gamemodes

```
<!-- kv3 encoding:text:version{e21c7f3c-8a33-41c5-9977-a76d3a32aa0d} format:generic:version{7412167c-06e9-4698-aff2-e63eb59037e7} -->
{
    CustomSquare =
    {
        offsetY = 100
    }
}
```

The gamemode names are the same ones the official files in `cfg/hud/` use (`surf`, `bhop`, `rj`, ...).

This only changes default values. To make the component only exist in certain gamemodes, see [Gamemode specific components](#gamemode-specific-components).

## Step 2 - Layout file

Create `panorama/layout/hud/custom/customsquare.xml`:

```xml
<root>
	<scripts>
		<include type="module" src="file://{scripts}/hud/custom-square/custom-square.ts" />
	</scripts>

	<Panel hittest="false">
		<Panel id="Square" style="width: 100%; height: 100%; background-color: rgba(255, 0, 0, 1);" />
	</Panel>
</root>
```

The file must be in `layout/hud/custom/` and be named after the component ID in lowercase: `CustomSquare` becomes `customsquare.xml`.

The top level `<Panel>` doesn't get an `id`. Its attributes are applied to the panel the HUD customizer created, which already has the component ID. Everything inside it is your component. Here it's a single `Square` panel that fills the component, so resizing the component in the HUD customizer resizes the square. IDs of panels inside your component, like `Square`, only need to be unique within your layout file.

The `<include>` must point at your script's path, which has to be lowercase.

## Step 3 - Script

Create `panorama/scripts/hud/custom-square/custom-square.ts`:

```ts
import { registerHUDCustomizerComponent, CustomizerPropertyType } from "common/hud-customizer";

const square = $<Panel>("#Square")!;

registerHUDCustomizerComponent($.GetContextPanel(), {
  name: "Custom Square",
  resizeX: true,
  resizeY: true,
  dynamicStyles: {
    color: {
      name: "Color",
      type: CustomizerPropertyType.COLOR_PICKER,
      callbackFunc: (_, value) => (square.style.backgroundColor = value),
    },
  },
});
```

`registerHUDCustomizerComponent` adds the component to the HUD customizer. `$.GetContextPanel()` is the panel the HUD customizer created for the component, so it already has the `CustomSquare` ID. That ID is how the HUD customizer finds the component's defaults in your `.kv3` file.

| Property        | Description                                                           |
| :-------------- | :-------------------------------------------------------------------- |
| `name`          | The name shown in the HUD customizer's component list.                |
| `resizeX`       | Whether the component can be resized horizontally.                    |
| `resizeY`       | Whether the component can be resized vertically.                      |
| `dynamicStyles` | The component's settings, shown when it's selected in the customizer. |

Each entry in `dynamicStyles` is one setting, and its key (`color`) is the setting ID. The `dynamicStyles` block in your `.kv3` file needs a default value under the same key. `type` decides what kind of input the setting gets, here a color picker. `callbackFunc` is called with the setting's value when the component loads and whenever the value changes, so this is where the value gets applied to your panels.

### Gamemode specific components

To only show a component in certain gamemodes, add the `gamemode` property to `registerHUDCustomizerComponent`. In every other gamemode the component is disabled and doesn't show up in the HUD customizer.

```ts
import { Gamemode, GamemodeCategory, GamemodeCategoryToGamemode } from "common/web/enums/gamemode.enum";

registerHUDCustomizerComponent($.GetContextPanel(), {
  // One gamemode
  gamemode: Gamemode.SURF,
  // Or several:
  gamemode: [Gamemode.BHOP, Gamemode.BHOP_HL1]
  // Or every gamemode in a category, e.g. all Defrag gamemodes:
  gamemode: GamemodeCategoryToGamemode.get(GamemodeCategory.DEFRAG)
});
```

Without `gamemode`, the component is shown in every gamemode.

## Result

If you did everything correctly, the game should create a red square in the middle of your screen that's customizable with HUD Customizer

![Custom Component](/images/custom-components_guide/custom-component.png)


## Limitations

- Custom components can't change the files of official components. A component's styles only apply to its own panels.
- To replace an official component with your own, hide the official one by setting `enabled = false` for its ID in your default layout file, then add your own component next to it.
