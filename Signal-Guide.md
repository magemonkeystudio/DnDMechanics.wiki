# Signals Guide

This guide explains how to use the signal system in DnDMechanics to create authentic D&D spell mechanics, such as spell attacks and saving throws.

## Understanding DnDMechanics Signals

DnDMechanics uses Fabled's signal system to implement more complex D&D mechanics beyond basic effects. Signals allow your skills to perform proper spell attacks and saving throws following D&D 5e rules.

## Using the Signal Mechanic

To use signals with DnDMechanics, you'll need to use Fabled's Signal mechanic in your skills. The plugin understands specific signal formats that trigger different D&D mechanics.

## Signal Format in Fabled's Editor

When creating a skill in Fabled's web editor:

- Add a Signal mechanic
- Type the signal string following one of the formats below
- Use Fabled's targeting system (linear, area, etc.) to determine who is affected
- The signal will automatically apply to whoever is hit by the skill based on your targeting selection

## Spell Attack Signals

Spell attacks in D&D require an attack roll against the target's Armor Class. DnDMechanics implements this with a special signal format.

### Spell Attack Format
```
spell_attack_[damage_type]_[effect]_[duration]
```
Where:

- `[damage_type]` is the type of damage (fire, cold, etc.)
- `[effect]` is an optional effect to apply on hit (uppercase)
- `[duration]` is the duration of the effect in seconds

The targets are determined by Fabled's targeting system, not within the signal itself.

### Spell Attack Examples

**Fire Bolt (damage only):**
```
spell_attack_fire_none_0
```
- fire - The damage type is fire
- none - No additional effect is applied (damage only)
- 0 - Duration of 0 seconds (not applicable since there's no effect)

**Ray of Frost (with slow effect):**
```
spell_attack_cold_RESTRAINED_3
```
- cold - The damage type is cold
- RESTRAINED - Applies the Restrained effect on hit
- 3 - The Restrained effect lasts for 3 seconds

**Witch Bolt (lightning damage with poison):**
```
spell_attack_lightning_POISONED_5
```
- lightning - The damage type is lightning
- POISONED - Applies the Poisoned effect on hit
- 5 - The Poisoned effect lasts for 5 seconds

### What Happens Behind the Scenes

When this signal is processed:

- The plugin identifies who was hit based on Fabled's targeting system
- The plugin calculates the caster's spell attack bonus based on their class
- A d20 is rolled and added to the bonus
- The total is compared to the target's Armor Class
- If successful, the effect is applied with the specified duration
- On a natural 20, the spell does double damage
- On a miss, no effect is applied

## Saving Throw Signals

Many D&D spells require targets to make saving throws to resist effects. DnDMechanics implements this as well.

### Saving Throw Format
```
saving_throw_[ability]_[dc]_[effect]_[duration]_[damage]
```
Where:

- `[ability]` is the ability used (str, dex, con, int, wis, or cha)
- `[dc]` is the Difficulty Class (typically 13-20)
- `[effect]` is the effect to apply on failure (uppercase)
- `[duration]` is the duration of the effect in seconds
- `[damage]` is what happens on success (none, half, or full)

The targets are determined by Fabled's targeting system, not within the signal itself.

### Saving Throw Examples

**Fireball (half damage on success):**
```
saving_throw_dex_15_none_0_half
```
- dex - A Dexterity saving throw is required
- 15 - The DC (Difficulty Class) is 15
- none - No additional effect is applied (damage only)
- 0 - Duration of 0 seconds (not applicable since there's no effect)
- half - Target takes half damage on a successful save

**Hold Person (no damage, paralyze effect):**
```
saving_throw_wis_14_PARALYZED_10_none
```
- wis - A Wisdom saving throw is required
- 14 - The DC (Difficulty Class) is 14
- PARALYZED - Applies the Paralyzed effect on failed save
- 10 - The Paralyzed effect lasts for 10 seconds
- none - Target takes no damage regardless of save result

**Poison Spray (poison effect with full damage):**
```
saving_throw_con_13_POISONED_8_full
```
- con - A Constitution saving throw is required
- 13 - The DC (Difficulty Class) is 13
- POISONED - Applies the Poisoned effect on failed save
- 8 - The Poisoned effect lasts for 8 seconds
- full - Target takes full damage even on a successful save

### What Happens Behind the Scenes

When this signal is processed:

- The plugin identifies who was hit based on Fabled's targeting system
- The target makes a saving throw using the specified ability
- If the save fails, they suffer the full effect and damage
- If the save succeeds, they avoid the effect and take modified damage based on the last parameter
- The target sees a message about their saving throw result

## Using Signals with Targeting Systems

Signals work with all of Fabled's targeting systems:

- **Linear targeting:** Effects the first entity hit by the projectile
- **Area targeting:** Can affect multiple targets in the area
- **Self targeting:** Usually used for buff spells

For area spells with multiple targets, the signal will be processed individually for each target in the area.

## Combining Signals and Commands

You can combine signals with command mechanics for more complex skills. For example:

- Use a signal for the main spell attack or saving throw
- Use a command to apply additional visual effects
- Use another command to play a sound effect

## Example Skills Using Signals

### Wizard: Fireball (Area Spell)
```
saving_throw_dex_15_none_0_half
```
Detailed explanation: This creates a classic D&D Fireball that:
- Requires a Dexterity saving throw (DC 15)
- Deals fire damage to anyone who fails
- Those who succeed take half damage
- Set this with area targeting with a 5-block radius to affect multiple targets

### Cleric: Sacred Flame
```
saving_throw_dex_14_none_0_none
```
Detailed explanation: This creates a Sacred Flame spell that:
- Requires a Dexterity saving throw (DC 14)
- Deals radiant damage only on a failed save
- On a successful save, the target takes no damage at all
- Best set with linear or single targeting

### Warlock: Eldritch Blast
```
spell_attack_force_none_0
```
Detailed explanation: This creates an Eldritch Blast spell that:
- Makes a spell attack roll against the target's Armor Class
- Deals force damage on a hit
- No additional effects are applied
- Works well with linear targeting for a beam-like effect

### Druid: Entangle
```
saving_throw_str_13_RESTRAINED_10_none
```
Detailed explanation: This creates an Entangle spell that:
- Requires a Strength saving throw (DC 13)
- On failure, the target becomes Restrained for 10 seconds
- Deals no damage (control spell rather than damage spell)
- Works well with area targeting to catch multiple creatures

## Troubleshooting Signals

If your signals aren't working correctly:

- Check for typos in the signal format
- Ensure you're using the correct ability abbreviation (str, dex, con, int, wis, cha)
- Verify that effect names are in ALL CAPS
- Make sure the damage parameter is one of: none, half, full
- Confirm that your targeting system is properly set up

## Advanced Signal Usage

### Calculated DC
For high-level play, you might want DCs to scale with character level. Use commands in combination with signals to allow for this.

### Multiple Saving Throws
For complex spells that require multiple saving throws, chain multiple signal mechanics together with appropriate conditions.

### Persistent Effects
For spells that have persistent effects over time, combine signals with mechanic cooldowns and repeat mechanics.
