# Reward Profiles (reward_profiles.yml)

Reward profiles define what happens when an item reaches a specific level. Rewards can include enchantments, commands, and attribute modifications.

## File Location

```
plugins/LevelTools/reward_profiles.yml
```

## Structure

```yaml
profiles:
  profile_id:
    levels:
      1:
        - "enchant2 efficiency 1"
      5:
        - "enchant2 efficiency 2"
        - "command broadcast {player} reached level 5!"
      10:
        - "enchant2 efficiency 3"
        - "attribute generic.attack_speed 0.5"
```

## Reward Handlers

Each reward line follows the format: `handler argument1 argument2 ...`

### enchant

Adds an enchantment, overriding the existing level.

```yaml
- "enchant efficiency 3"
```

If the item has Efficiency 5, it will become Efficiency 3.

### enchant2

Adds an enchantment only if the new level is higher than existing.

```yaml
- "enchant2 efficiency 3"
```

If the item has Efficiency 5, nothing happens. If it has Efficiency 2, it becomes Efficiency 3.

**Recommended** for most use cases to prevent accidental downgrades.

### enchant3

Adds to the existing enchantment level.

```yaml
- "enchant3 efficiency 1"
```

If the item has Efficiency 2, it becomes Efficiency 3.

### command

Runs a command as console.

```yaml
- "command give {player} diamond 1"
- "command broadcast {player} leveled up their tool!"
```

**Placeholders:**
- `{player}` (or `%player%`) - Player name

> Only `{player}`/`%player%` is substituted for `command`, `player-command`, and `player-opcommand`. `{level}` and `{item}` are **not** replaced — those values are only known to the `enchant*` and `attribute` handlers via the YAML level key.

### player-command

Runs a command as the player. Same placeholder rules as `command`.

```yaml
- "player-command spawn"
```

### player-opcommand

Runs a command as the player with temporary OP permissions. Same placeholder rules as `command`.

```yaml
- "player-opcommand specialplugin enchant"
```

Use with caution. The OP permission is removed immediately after execution.

### attribute

Modifies an item attribute.

```yaml
- "attribute generic.attack_speed 0.5"
- "attribute generic.attack_damage 2"
```

See [Attribute Reference](https://minecraft.fandom.com/wiki/Attribute) for valid attributes.

## Default Profiles

The plugin ships with seven reward profiles: `tools`, `swords`, `bows`, `crossbows`, `fishing_rods`, `tridents`, and `hoes`. See `reward_profiles.yml` for the full level table of each.

### tools

Used by pickaxes, axes, and shovels. See `reward_profiles.yml` for the full level table.

### swords

Used by swords. See `reward_profiles.yml` for the full level table.

### bows

Used by bows. See `reward_profiles.yml` for the full level table.

### crossbows

Used by crossbows. See `reward_profiles.yml` for the full level table.

### fishing_rods

Used by fishing rods. See `reward_profiles.yml` for the full level table.

### tridents

Used by tridents. See `reward_profiles.yml` for the full level table.

### hoes

Used by hoes. See `reward_profiles.yml` for the full level table.

## Creating Custom Profiles

Example: Combat tool with attribute bonuses

```yaml
profiles:
  elite_swords:
    levels:
      1:
        - "enchant2 sharpness 1"
      10:
        - "enchant2 sharpness 5"
        - "attribute generic.attack_speed 0.2"
      25:
        - "enchant2 fire_aspect 2"
        - "command broadcast &6{player} &eunlocked &cFire Aspect&e!"
      50:
        - "enchant2 sharpness 7"
        - "attribute generic.attack_damage 2"
        - "command give {player} experience_bottle 10"
```

## Reference Links

- [Spigot Enchantment List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
- [Spigot Attribute List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html)
- [Minecraft Attribute Wiki](https://minecraft.fandom.com/wiki/Attribute)
