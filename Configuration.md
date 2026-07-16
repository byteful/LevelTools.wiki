# Configuration (config.yml)

The main configuration file for LevelTools. This file contains global settings that apply across all profiles.

## File Location

```
plugins/LevelTools/config.yml
```

## Settings

### Update Checker

```yaml
update:
  start: true        # Check for updates on server start
  periodically: true # Check for updates periodically
```

Controls whether LevelTools checks for new versions.

### Block Data Storage

```yaml
block_data_storage:
  type: SQLITE
```

Defines how placed block data is stored (for preventing XP from player-placed blocks).

| Type | Description |
|------|-------------|
| `SQLITE` | Embedded SQLite database (default). |
| `LEGACY_TEXT` | Plain text file format. Slower with large datasets. |

### Messages

```yaml
messages:
  no_permission: "&cYou do not have permission to execute this command!"
  successful_reload: "&aSuccessfully reloaded LevelTools!"
  successfully_executed_action: "&aSuccessfully executed action for item in hand."
  item_not_tool: "&cThe item in hand is not supported by LevelTools!"
  successfully_reset_tools: "&aSuccessfully reset all tool XP/Levels for {player}."
  successfully_reset_hand_tool: "&aSuccessfully reset tool in hand's XP/Levels for {player}."
```

All plugin messages. Supports color codes with `&`.

### Anvil Combine Mode

```yaml
anvil_combine: "ADD_BOTH"
```

Determines what happens when combining two leveled items in an anvil.

| Mode | Behavior |
|------|----------|
| `ADD_BOTH` | Adds the levels and XP of both items together |
| `HIGHER_OF_BOTH` | Takes the level and XP of the higher level item |
| `LOWER_OF_BOTH` | Takes the level and XP of the lower level item |

### XP Formulas

Only `global` is shipped by default:

```yaml
xp_formulas:
  global: "100 + {current_level} * 100"
```

You may add more named formulas (the `vip` and `slow` entries below are illustrative, not defaults):

```yaml
xp_formulas:
  global: "100 + {current_level} * 100"
  vip: "75 + {current_level} * 75"
  slow: "250 + {current_level} * 150"
```

Mathematical formulas for calculating required XP per level. The `{current_level}` placeholder is replaced with the item's current level.

`xp_formulas.global` is required and is the default formula used for all players and items unless another formula takes priority.

Additional formulas can be selected with permissions of the form `leveltools.formula.<id>` (for example `leveltools.formula.vip`).

If a player has multiple formula permissions, LevelTools uses the first matching formula in config order. Wildcard or inherited permissions count if your permissions plugin makes Bukkit report the permission as true.

**Examples:**
- `"100 + {current_level} * 100"` - Level 1 needs 200 XP, Level 10 needs 1100 XP
- `"{current_level} * {current_level} * 50"` - Exponential scaling
- `"1000"` - Fixed 1000 XP per level

Formulas must stay positive: every formula is validated on load and `/leveltools reload` and must return a value above `0` for every level from 0 to 1000. A formula that decays to zero or below (for example `"1000 - {current_level} * 100"`) fails to load with an error naming the offending formula. If a formula still produces a non-positive value at runtime, LevelTools clamps it to `1.0` and logs a warning.

Formula priority:

1. Item profile `level_xp_formula`
2. First matching permission formula from `xp_formulas`
3. `xp_formulas.global`

When a permission formula is used, item lore/name updates to show that formula's max XP the next time LevelTools rebuilds the item, such as when the player gains XP. If the item is given to another player with different formula permissions, the lore updates again on that player's next normal LevelTools item update.

### Player Placed Blocks

```yaml
playerPlacedBlocks: false
```

If `false`, blocks placed by players won't give XP when broken. This prevents XP farming exploits.

### Farming Placed-Block Override

```yaml
farming:
  ignore_player_placed_blocks_for_fully_grown_crops: true
```

When `playerPlacedBlocks` is `false`, normal placed blocks still do not give block-break XP. This farming option allows fully grown crop-like farming sources to give `FARMING` trigger XP even if the crop was originally planted by a player.

Set this to `false` if you want farming to respect `playerPlacedBlocks` exactly like other block breaking.

### Prevent Enchanted Books on LevelTools Items

```yaml
prevent_enchanted_books_on_leveltools_items: false
```

If `true`, players cannot apply enchanted books to items governed by LevelTools in an anvil. LevelTools item-to-item combining and normal repair-material behavior still work.

### Level Up Sound

```yaml
level_up_sound:
  sound: "ENTITY_PLAYER_LEVELUP"
  pitch: 1.0
  volume: 1.0
```

Sound played when an item levels up. Set `sound` to `null` to disable.

If `sound` is unknown or unsupported on your server version, LevelTools logs a warning when the config loads and disables the sound.

See [Spigot Sound List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) for valid sounds.

### Hide Attributes

```yaml
hide_attributes: true
```

If `true`, attribute modifiers added by LevelTools won't show in item lore.

### Disabled Worlds

```yaml
disabled_worlds:
  - "disabled_world"
```

List of worlds where LevelTools is disabled. Items won't gain XP in these worlds. API functionality still works.

## Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `leveltools.admin` | op | Access to all `/leveltools` admin subcommands. |
| `leveltools.enabled` | true | Required for an item to gain XP. |
| `leveltools.formula.<id>` | false | Grants use of the named XP formula `<id>` from `xp_formulas`. |
| `leveltools.booster.<multiplier>` | false | Multiplies all XP the player gains by `<multiplier>`. For example, `leveltools.booster.1.5` grants 1.5x XP. |

### XP Boosters

Grant `leveltools.booster.<multiplier>` to boost a player's XP gain. If a player has multiple booster permissions, the multipliers stack multiplicatively: `leveltools.booster.1.5` plus `leveltools.booster.2` gives 3x XP. The resolved multiplier is cached briefly, so permission changes take effect within about 5 seconds.

## Commands

| Command | Description |
|---------|-------------|
| `/leveltools help [page]` | Shows command help. |
| `/leveltools reload` | Reloads all config files. |
| `/leveltools reset <player> [--all]` | Resets the held item; `--all` (shorthand `-a`) resets every LevelTools item the player owns. |
| `/leveltools xp <amount>` | Sets the held item's XP. |
| `/leveltools level <level>` | Sets the held item's level. |
| `/leveltools levelup` | Levels up the held item once. |
| `/leveltools debug` | Prints debug info for the held item. |

On Minecraft 1.13+, `<player>` arguments also accept vanilla entity selectors such as `@p`.

## Useful Links

- [Attribute Reference](https://minecraft.fandom.com/wiki/Attribute)
- [Spigot Attribute List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html)
- [Spigot Material List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
- [Spigot Enchantment List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
- [Spigot Sound List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)
- [Spigot EntityType List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)
