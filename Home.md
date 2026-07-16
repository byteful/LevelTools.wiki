# LevelTools Wiki

Documentation for LevelTools configuration files.

## Quick Links

- [Configuration (config.yml)](Configuration)
- [Trigger Profiles](Trigger-Profiles)
- [Reward Profiles](Reward-Profiles)
- [Display Profiles](Display-Profiles)
- [Item Profiles](Item-Profiles)
- [Developer API](Developer-API)

## Overview

LevelTools v2.0 introduces a profile-based configuration system. Any item can be configured to level up with custom triggers, rewards, and displays.

LevelTools v2.2 adds configurable named XP formulas, permission-selected XP formulas, the `ARMOR_DURABILITY` trigger, optional enchanted-book blocking for LevelTools items, and updated default farming behavior for fully grown crops.

### Profile System

LevelTools uses 4 types of profiles that work together:

| Profile Type | Purpose | File |
|-------------|---------|------|
| **Trigger Profiles** | Define how XP is gained | `trigger_profiles.yml` |
| **Reward Profiles** | Define rewards per level | `reward_profiles.yml` |
| **Display Profiles** | Define name, lore, action bar | `display_profiles.yml` |
| **Item Profiles** | Tie everything together | `item_profiles.yml` |

### How It Works

1. Create a **Trigger Profile** that defines what action gives XP (mining, killing, fishing, etc.)
2. Create a **Reward Profile** that defines what enchantments/commands run at each level
3. Create a **Display Profile** that defines how the item looks (lore, action bar, name)
4. Create an **Item Profile** that links materials to the above profiles

### Default Setup

Shipped default item profiles (all `max_level: 100`):
- Pickaxes, Axes, Shovels (block mining)
- Swords (combat)
- Bows, Crossbows (combat)
- Fishing Rods (fishing)
- Tridents (combat)
- Hoes (farming)

## Migration from v1

If you're upgrading from LevelTools v1.x, your old config will be automatically backed up to `old_config.yml` and migrated to the new profile system. Your existing settings are preserved.

If you're upgrading from an earlier v2.x release, the old root `level_xp_formula` setting is moved into `xp_formulas.global` automatically.

## Support

- Discord: https://discord.gg/G8BDgqsuyw
- SpigotMC: https://www.spigotmc.org/resources/leveltools-rpg-item-leveling.97516/
- Issues: https://github.com/byteful/LevelTools/issues
