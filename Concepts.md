This page describes a few basic concepts.

## Harvestability

In order to determine if a player can break a block in minecraft, the harvestability system is used.
Each tool has a tool class and every block can have a tool class, which is required, e.g., stone requires a _pickaxe_.
Or the usage of the correct tool allows faster breaking, e.g., wood logs can be harvest without a tool, but a lot faster with axes.

Blocks and tools have a number, representing their respective harvest level. This level is always bound to a specific tool class. A block can have zero or one tool classes. In the case it doesn't have a tool class, the harvest level is -1. A tool can have several different tool classes with independent harvest levels, e.g., a paxel is a _pickaxe_, an _axe_, and a _shovel_.

## Block.Material

Each block has a material. While it has no influence on the tool class or the harvest level, it stores whether a tool is required ore not.

## Tool.Material

Unlike their block pendant, tool materials act like a fallback for the harvest level. Tools do not have to specify their harvest level themselves, instead they fall back to the level given by the material. In this case, the harvest level of the tool is specified in the tool as -1.

## TiC Materials

In TinkersConstruct harvest levels are completely done with Materials.