# Trigger Profiles (trigger_profiles.yml)

Trigger profiles define how items gain XP. Each profile specifies what action triggers XP gain, how much XP is given, and what blocks/entities are filtered.

## File Location

```
plugins/LevelTools/trigger_profiles.yml
```

## Structure

```yaml
profiles:
  profile_id:
    type: BLOCK_BREAK  # Trigger type
    slots: # Applicable slots
      - HAND
      - OFF_HAND
    xp_modifier:       # XP amounts
      default:
        min: 1.0
        max: 2.0
      custom:
        DIAMOND_ORE:
          min: 5.0
          max: 10.0
    filter:            # Whitelist/blacklist
      type: BLACKLIST
      list:
        - "STONE"
```

## Trigger Types

| Type | Description | Filter Applies To |
|------|-------------|-------------------|
| `BLOCK_BREAK` | XP when breaking blocks | Block material |
| `ENTITY_KILL` | XP when killing entities | Entity type |
| `FISHING` | XP when catching items | Caught item material |
| `RIGHT_CLICK` | XP on right click | N/A |
| `LEFT_CLICK` | XP on left click | N/A |
| `CONSUME` | XP when consuming item | N/A |
| `FARMING` | XP when tilling soil and breaking plants | Block material |
| `ARMOR_DURABILITY` | XP when armor item takes damage | Item material |

### ARMOR_DURABILITY Notes

Fires when an armor item takes durability damage. The filter applies to the armor item's own material (the item being worn). Typical slots: `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`.

### FARMING Notes

The `FARMING` trigger handles tilling soil and harvesting mature crop-like blocks. Immature crops do not give farming XP.

If `playerPlacedBlocks` is `false`, fully grown crop-like farming sources can still give farming XP by default through this main config option:

```yaml
farming:
  ignore_player_placed_blocks_for_fully_grown_crops: true
```

This only affects farming XP. Normal `BLOCK_BREAK` XP for player-placed blocks remains blocked.

## XP Modifier

Defines the random XP range given per action.

```yaml
xp_modifier:
  default:
    min: 0.5   # Minimum XP
    max: 1.5   # Maximum XP
  custom:
    DIAMOND_ORE:
      min: 5.0
      max: 10.0
```

- **default**: Base XP range for all blocks/entities
- **custom**: Override XP for specific blocks/entities

The actual XP given is randomly selected between `min` and `max`.

## Filter

Controls which blocks/entities give XP.

```yaml
filter:
  type: BLACKLIST  # or WHITELIST
  list:
    - "STONE"
    - "DIRT"
```

| Type | Behavior |
|------|----------|
| `BLACKLIST` | Everything gives XP except items in the list |
| `WHITELIST` | Only items in the list give XP |

## Click Mode (RIGHT_CLICK / LEFT_CLICK only)

```yaml
click_mode: ANY  # ANY, ON_BLOCK, ON_ENTITY, ON_AIR
```

| Mode | Description |
|------|-------------|
| `ANY` | Any click triggers XP |
| `ON_BLOCK` | Only clicking on blocks |
| `ON_ENTITY` | Only clicking on entities |
| `ON_AIR` | Only clicking in air |

## Slots

Valid slot names: `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`, `HAND`, `OFF_HAND`. Other names are ignored.

```yaml
slots: [] # Allow any slot
slots:
  - HAND # Limit to just main hand
```

| Type | Description |
|------|-------------|
| `HAND` | Main hand |
| `OFF_HAND` | Off hand |
| `HELMET` | Helmet/head armor slot |
| `CHESTPLATE` | Chest/chestplate armor slot |
| `LEGGINGS` | Leggings/legs armor slot |
| `BOOTS` | Boots/feet armor slot |

## Default Profiles

### block_mining

Used by pickaxes, axes, and shovels. Gains XP from breaking blocks.

```yaml
block_mining:
  type: BLOCK_BREAK
  xp_modifier:
    default:
      min: 0.5
      max: 1.5
    custom:
      DIAMOND_ORE:
        min: 5.0
        max: 10.0
  filter:
    type: BLACKLIST
    list:
      - "FIRE"
      - "SOUL_FIRE"
      - "CRIMSON_FUNGUS"
      - "BROWN_MUSHROOM"
      - "RED_MUSHROOM"
      - "CRIMSON_ROOTS"
      - "GRASS"
      - "TALL_GRASS"
      - "SEAGRASS"
      - "TORCH"
      - "FERN"
      - "LARGE_FERN"
      - "SUNFLOWER"
      - "CORNFLOWER"
```

### combat

Used by swords, bows, and crossbows. Gains XP from killing entities.

```yaml
combat:
  type: ENTITY_KILL
  xp_modifier:
    default:
      min: 1.0
      max: 2.5
    custom:
      BLAZE:
        min: 5.0
        max: 7.5
  filter:
    type: BLACKLIST
    list:
      - "PLAYER"  # Prevent PvP XP farming
```

### fishing

Used by fishing rods. Gains XP from catching items.

```yaml
fishing:
  type: FISHING
  xp_modifier:
    default:
      min: 1.0
      max: 5.0
    custom:
      COD:
        min: 1.0
        max: 2.0
  filter:
    type: BLACKLIST
    list: []
```

### farming

Used by hoes. Gains XP from tilling soil and harvesting mature crops.

```yaml
farming:
  type: FARMING
  xp_modifier:
    default:
      min: 1.0
      max: 2.0
    custom:
      TILL:
        min: 0.5
        max: 1.0
      WHEAT:
        min: 1.0
        max: 2.0
      CARROTS:
        min: 1.0
        max: 2.0
      POTATOES:
        min: 1.0
        max: 2.0
      BEETROOTS:
        min: 1.5
        max: 2.5
      NETHER_WART:
        min: 2.0
        max: 3.0
      MELON:
        min: 1.5
        max: 2.5
      PUMPKIN:
        min: 1.5
        max: 2.5
      COCOA:
        min: 1.5
        max: 2.5
      SWEET_BERRY_BUSH:
        min: 1.0
        max: 1.5
  filter:
    type: WHITELIST
    list:
      - "TILL"
      - "WHEAT"
      - "CARROTS"
      - "POTATOES"
      - "BEETROOTS"
      - "NETHER_WART"
      - "COCOA"
      - "SWEET_BERRY_BUSH"
      - "MELON"
      - "PUMPKIN"
      - "SUGAR_CANE"
      - "BAMBOO"
      - "CACTUS"
      - "KELP"
      - "KELP_PLANT"
      - "BROWN_MUSHROOM"
      - "RED_MUSHROOM"
```

## Creating Custom Profiles

Example: custom mining trigger with higher diamond ore XP:

```yaml
profiles:
  rich_mining:
    type: BLOCK_BREAK
    xp_modifier:
      default:
        min: 1.0
        max: 2.0
      custom:
        DIAMOND_ORE:
          min: 5.0
          max: 10.0
    filter:
      type: BLACKLIST
      list: []
```

## Reference Links

- [Spigot Material List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
- [Spigot EntityType List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)
