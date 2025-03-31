# Signal System

The DnDMechanics plugin integrates directly with Fabled's signal system to bring core D&D spell mechanics into Minecraft. This guide provides a complete overview of how to create spells using signals and how those signals are processed by the plugin to simulate attack rolls, saving throws, and status effects.

## Overview

Signals in DnDMechanics act as event triggers that convert Fabled's magic system into D&D mechanics. When a player casts a spell in Fabled, it can emit a signal that DnDMechanics detects and processes according to D&D rules.

## Signal Types

DnDMechanics currently supports two main signal types:

### 1. Spell Attack Signals

**Format:**
```
spell_attack_[effect]_[duration]
```

**Used for:** Spells that require an attack roll against the target's Armor Class.

**Parameters:**
- `effect`: Effect to apply on hit (BLINDED, CHARMED, etc.) - use "none" to skip
- `duration`: Duration in seconds for the effect - defaults to 10 seconds if omitted

**Example Signal:**
```
spell_attack_BURNING_5
```

**Mechanics:**
- Performs a spell attack roll using the caster's spellcasting ability
- Checks against target's Armor Class
- Applies the effect if the attack hits
- Critical hits (natural 20) double the damage

### 2. Saving Throw Signals

**Format:**
```
saving_throw_[ability]_[dc]_[effect]_[damage]
```

**Used for:** Spells that allow targets to make a saving throw to resist effects.

**Parameters:**
- `ability`: Ability used for the saving throw (str, dex, con, int, wis, cha)
- `dc`: Difficulty class for the saving throw
- `effect`: Effect to apply if save fails (BLINDED, CHARMED, etc.) - use "none" to skip
- `damage`: Damage outcome on successful save ("none", "half", "full") - defaults to "full" if omitted

**Example Signal:**
```
saving_throw_dex_15_PRONE_half
```

**Mechanics:**
- Target rolls a saving throw using the specified ability
- DC is checked against the roll + ability modifier
- On failed save, effect is applied
- On successful save, damage modification is applied (none, half, or full)

## Creating Spells with Signals

### Step 1: Design Your Spell

Determine:
- Is this an attack roll or saving throw spell?
- What effects might it apply?
- What should happen on a successful save?

### Step 2: Configure Signal Emit in Fabled

When creating your skill in the Fabled web editor, add a Signal Emit component with the appropriate signal format.

## Example Signal Configurations

### Fire Bolt
```
spell_attack_BURNING_5
```

