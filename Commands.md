ToolProgression comes with an included chat command to ease the process of configuration. The command is `tpr`. Keep in mind though that the command doesn't support all different overwrites.

### reload

```
tpr reload
```

Tries to reload the configuration. Unfortunately, it isn't possible to apply changes without a restart of the game. Block and tool overwrite settings can be reloaded just fine. Material overwrites require a complete restart of the game, though.

### get

```
tpr get
```

This command prints the active overwrite for the current hold block or item of the player.


### set

```
tpr set ToolClass HarvestLevel
```

This command writes an overwrite for the current hold block or item of the player to the config files and applies its changes.

### unset

```
tpr unset
```

This command deletes a specific overwrite for the current hold block or item of the player to the config files and applies its changes. Note: This will not have any effect on Wildcard or OreDict entries in case of blocks.

