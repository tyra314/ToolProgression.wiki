This page describes a few basic concepts.

## Harvestability

In order to determine if a player can break a block in Minecraft, the harvestability system is used.
Each tool has one or more _tool classes_ and every block can require a tool class. For example, stone blocks require a `pickaxe`.
Some blocks don't require the usage of a tool with the correct _tool class_, but using one allows faster breaking. For example, wood logs can be harvest without a tool, but a lot faster with axes. Such a tool is called _effective_ on the block. 

Blocks and tools have a number, representing their respective _harvest level_. This level is always bound to a specific _tool class_. A block can have zero or one _tool classes_. In the case it doesn't have a tool class, the harvest level is -1. That means the block can be broken by hands. A tool can have several different _tool classes_ with independent harvest levels. For example, the well-known paxel is a _pickaxe_, an _axe_, and a _shovel_ in one tool.

## Block.Material

Each block has a material. While it has no influence on the tool class or the harvest level, it stores whether a tool is required or not.

## Tool.Material

Unlike their block pendant, tool materials act as a fallback for the harvest level. Tools do not have to specify their harvest level themselves, instead, the check falls back to the level given by the material. In this case, the harvest level of the tool itself is specified in the tool as -1, but the materials level is returned.

## TiC Materials

In TinkersConstruct harvest levels are completely done with Materials. Also, harvest levels are stored in the specific item as NBT data. Therefore, the harvest levels of existing TiC tools cannot be changed.

## Block hardness

Blocks have another important value, their hardness. This determines their resistance to being broken by any means. The resistance will manifest differently for the action to break them - explosions need to be stronger or closer to break the block and tools need longer against blocks. The higher the value, the higher the resistance. For comparison, the hardness of several blocks:
* sand = 0.5
* dirt = 0.5
* grass = 0.6
* stone = 1.5
* logs = 2.0
* coal and iron ore = 3.0
* obsidian = 50
