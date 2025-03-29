# D&D Mechanics Advantage/Disadvantage Flags

## Advantage Flags
These flags grant advantage on specific rolls when present on a player.

| Flag Name | Description | Effect |
|-----------|-------------|--------|
| `advantage_strength` | Advantage on Strength-based rolls | Advantage on Strength attack rolls and ability checks |
| `advantage_dexterity` | Advantage on Dexterity-based rolls | Advantage on Dexterity attack rolls and ability checks |
| `advantage_constitution` | Advantage on Constitution-based rolls | Advantage on Constitution checks and saving throws |
| `advantage_intelligence` | Advantage on Intelligence-based rolls | Advantage on Intelligence checks and saving throws |
| `advantage_wisdom` | Advantage on Wisdom-based rolls | Advantage on Wisdom checks and saving throws |
| `advantage_charisma` | Advantage on Charisma-based rolls | Advantage on Charisma checks and saving throws |
| `advantage_melee` | Advantage on all melee attacks | Advantage on all melee weapon attack rolls |
| `advantage_ranged` | Advantage on all ranged attacks | Advantage on all ranged weapon attack rolls |
| `advantage_all` | Advantage on all d20 rolls | Advantage on all attack rolls, saving throws, and ability checks |

## Disadvantage Flags
These flags impose disadvantage on specific rolls when present on a player.

| Flag Name | Description | Effect |
|-----------|-------------|--------|
| `disadvantage_strength` | Disadvantage on Strength-based rolls | Disadvantage on Strength attack rolls and ability checks |
| `disadvantage_dexterity` | Disadvantage on Dexterity-based rolls | Disadvantage on Dexterity attack rolls and ability checks |
| `disadvantage_constitution` | Disadvantage on Constitution-based rolls | Disadvantage on Constitution checks and saving throws |
| `disadvantage_intelligence` | Disadvantage on Intelligence-based rolls | Disadvantage on Intelligence checks and saving throws |
| `disadvantage_wisdom` | Disadvantage on Wisdom-based rolls | Disadvantage on Wisdom checks and saving throws |
| `disadvantage_charisma` | Disadvantage on Charisma-based rolls | Disadvantage on Charisma checks and saving throws |
| `disadvantage_melee` | Disadvantage on all melee attacks | Disadvantage on all melee weapon attack rolls |
| `disadvantage_ranged` | Disadvantage on all ranged attacks | Disadvantage on all ranged weapon attack rolls |
| `disadvantage_all` | Disadvantage on all d20 rolls | Disadvantage on all attack rolls, saving throws, and ability checks |

## Special Case Flags
These flags handle special D&D rules and conditions.

| Flag Name | Description | Effect |
|-----------|-------------|--------|
| `lucky` | Lucky feat effect | Can reroll one d20 per turn |
| `elven_accuracy` | Elven Accuracy feat | Roll 3 dice instead of 2 when having advantage on Dex, Int, Wis, or Cha |
| `reckless_attack` | Barbarian's Reckless Attack | Advantage on Strength attack rolls, but attacks against you have advantage |
| `pack_tactics` | Pack Tactics feature | Advantage on attack rolls against creature if ally is within 5 feet |
| `flanking` | Flanking rule | Advantage when attacking with ally on opposite side |
| `combat_inspiration` | Bardic Combat Inspiration | Can add inspiration die to attack roll |

## Usage Examples in Fabled

To add these flags when creating skills in Fabled:
- For Barbarian's Rage: Add the `advantage_strength` flag
- For Rogue's Steady Aim: Add the `advantage_ranged` flag
- For being poisoned: Add the `disadvantage_all` flag
- For blinded condition: Add the `disadvantage_dexterity` flag