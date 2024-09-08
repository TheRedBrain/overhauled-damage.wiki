This tutorial explains how the resource bars from "Health Regeneration Overhaul"/"Mana Attributes"/"Overhauled Damage"/"Stamina Attributes" can be customized.



# Changing the texture files
Each bar has 3 textures:
- background
- progress
- overlay
They can be customized via resource packs.
The files are found here:

	assets/MOD_ID/textures/gui/sprites/hud/DIRECTION_RESOURCE_TEXTURE_PART

|          | Overhauled Damage                              | Health Regeneration<br>Overhaul | Mana Attributes | Stamina Attributes |
| -------- | ---------------------------------------------- | ------------------------------- | --------------- | ------------------ |
| MOD_ID   | overhauleddamage                               | healthregenerationoverhaul      | manaattributes  | staminaattributes  |
| RESOURCE | bleeding, burn, freeze, poison, shock, stagger | health                          | mana            | stamina            |

DIRECTION can be: horizontal, vertical
TEXTURE_PART can be: background, progress, overlay

# Client Config
The following settings are all controlled by the client config file(s). They are found here:

	MINECRAFT_FOLDER/config/MOD_ID/

The client config for Overhauled Damage is split into multiple files.
The client configs can also be edited in game via Mod Menu.

# Display Settings
The first and largest part of the configuration controls how, when and where exactly the textures are displayed.

Each resource bar has 3 layers which correspond to the 3 textures.

The background layer does not change during normal game play.
The progress layer "fills up" depending on the current resource value compared to the max value.
The overlay layer is an optional layer that shows the current value.

The **"fill_direction"** determines in which direction the progress layer "fills up". It also determines the textures used.
TOP_TO_BOTTOM and BOTTOM_TO_TOP use the "vertical" textures.
LEFT_TO_RIGHT and RIGHT_TO_LEFT use the "horizontal" textures.

## Texture positions
Textures in Minecraft are drawn starting from the top left corner. This position can be configured for each layer.

The **"origin"** is one of 9 positions on the screen.

The background layer starts at
	**"origin"** + **"offset_x"**/**"offset_y"**

The progress layer starts at
	**"origin"** + **"offset_x"**/**"offset_y"** + **"progress_offset_x"**/**"progress_offset_y"**

The overlay layer starts at
	**"origin"** + **"offset_x"**/"offset_y" + **"progress_offset_x"**/**"progress_offset_y"** + "current value" + **"overlay_offset_x"**/**"overlay_offset_y"**
The "current value" is the current resource amount. Depending on the fill direction this value is positive or negative and affects the x or the y axis.

---

### *Overhauled Damage*
***"offset_x"** and **"offset_y"** are increased by **"dynamic_offset_increase_x"** and **"dynamic_offset_increase_y"** respectively for each build up bar already displayed.*

### *Mana Attributes / Stamina Attributes*
***"offset_x"** and **"offset_y"** are increased by 10 each when **"dynamically_adjust_to_armor_bar"** is true and the players armor is above 0.*

---

## Texture "Size"
To properly draw a texture, Minecraft needs to know the textures size. The resource bar textures have no set size, any texture can be used. Instead, the texture size is set in the client config. This is set for each texture individually.

The background and progress textures  are "split" into 3 parts. A middle part and left/right end for the horizontal textures or top/bottom end for the vertical textures.
Depending of the "middle_segment_amount" the middle part is displayed more than once. This allows for a customizable bar length.
Where the textures are "split" is controlled by the 3 config values. The sum of these values should equal the actual texture width/height.

# Animation

When **"enable_smooth_animation"** is true, the progress layer doesn't immediately jump to a new value when the resource amount changes. Instead it gradually "fills up/empties" 1 px / **"animation_interval"** ticks.
When **"max_value_change_is_animated"** is true, this also applies when the max value changes.

# Number Customization
When **"show_number"** is true, the current value is displayed numerical.
When **"show_max_value"** is true, the max value is displayed as well.

The number is displayed at
	**"origin"** + **"number_offset_x"**/**"number_offset_y"**

**"number_color"** is the numbers color as an int value.
