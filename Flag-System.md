# DnDMechanics Flag System

DnDMechanics uses a **flag system** that integrates with the **Fabled** plugin to handle D&D mechanics like **advantage**, **disadvantage**, and **condition effects**. This page documents all the flags used and how to work with them.

---

## Flag Overview

Flags are temporary markers placed on players that modify gameplay. Managed by Fabled’s `FlagManager`, these flags are automatically detected by DnDMechanics to apply effects like:

- Advantage/disadvantage on rolls
- Automatic saving throw failures
- State-based effects (e.g., prone)

---

## Flag Tables

### Advantage and Disadvantage Flags

| Flag                   | Effect                                 | Used By                          |
|------------------------|----------------------------------------|----------------------------------|
| `advantage_all`        | Advantage on all rolls                 | Invisible, general mechanics     |
| `disadvantage_all`     | Disadvantage on all rolls              | Blinded, Poisoned, Prone         |
| `advantage_strength`   | Strength roll advantage                | Special abilities                |
| `advantage_dexterity`  | Dexterity roll advantage               | Special abilities                |
| `advantage_constitution` | Constitution roll advantage           | Special abilities                |
| `advantage_intelligence` | Intelligence roll advantage          | Special abilities                |
| `advantage_wisdom`     | Wisdom roll advantage                  | Special abilities                |
| `advantage_charisma`   | Charisma roll advantage                | Special abilities                |
| `disadvantage_strength` | Strength roll disadvantage            | Conditions                       |
| `disadvantage_dexterity` | Dexterity roll disadvantage          | Restrained                       |
| `disadvantage_constitution` | Constitution roll disadvantage     | Conditions                       |
| `disadvantage_intelligence` | Intelligence roll disadvantage     | Conditions                       |
| `disadvantage_wisdom`  | Wisdom roll disadvantage               | Conditions                       |
| `disadvantage_charisma` | Charisma roll disadvantage            | Conditions                       |
| `advantage_melee`      | Advantage on melee attacks             | Special abilities                |
| `advantage_ranged`     | Advantage on ranged attacks            | Special abilities                |
| `disadvantage_melee`   | Disadvantage on melee attacks          | Conditions                       |
| `disadvantage_ranged`  | Disadvantage on ranged attacks         | Conditions                       |

---

### Special Combat Flags

| Flag             | Effect                                      | Used By          |
|------------------|---------------------------------------------|------------------|
| `reckless_attack`| Advantage on Strength-based melee attacks   | Combat mechanics |
| `flanking`       | Advantage when flanking in melee combat     | Combat mechanics |
| `pack_tactics`   | Advantage when allies are nearby            | Combat mechanics |

---

### Saving Throw Flags

| Flag                 | Effect                                      | Used By                          |
|----------------------|---------------------------------------------|----------------------------------|
| `fail_strength_saves`| Auto-fail Strength saves                    | Paralyzed, Petrified, etc.       |
| `fail_dexterity_saves`| Auto-fail Dexterity saves                  | Paralyzed, Stunned, Unconscious  |

---

### Condition State Flags

| Flag       | Effect                       | Used By             |
|------------|------------------------------|---------------------|
| `is_prone` | Marks the player as prone    | Prone, Unconscious  |

---

## Using Flags with Fabled's Web Editor

DnDMechanics supports flag use through the **Fabled web editor**, allowing server owners to create skills with zero code.

---

### Adding Flags in Skill Effects

1. Create or edit a skill.
2. Add a **flag mechanic**.
3. In the `key` field, enter a flag (e.g., `advantage_strength`).
4. Set the flag **duration in seconds**.
5. DnDMechanics will automatically apply related effects.

---

### Using Flag Conditions (Optional)

> ✅ Flag conditions are optional—DnDMechanics will detect and apply effects automatically.

However, you can use **flag conditions** to control skill behavior:

**Example:** Only activate a skill if the player is *not* affected by `disadvantage_all`.

Steps:
1. Add a flag condition to the skill.
2. Set flag key (e.g., `disadvantage_all`).
3. Choose if the condition passes/fails when the flag is present.
4. Add effects based on the result.

---

### Example Skills Using Flags

#### Barbarian’s Rage
```
Effect: Add Flag "advantage_strength" (Duration: 30 seconds)
Effect: Add Flag "reckless_attack" (Duration: 30 seconds)
```

#### Hunter’s Mark
```
Effect: Target gains Flag "advantage_all" (Duration: 60 seconds)
```

#### Defensive Stance (conditional example)
```
Condition: Flag "disadvantage_all" is NOT present
Effect: Add Flag "advantage_constitution" (Duration: 20 seconds)
```

---

## Using Flags Programmatically (For Developers)

If you're creating **add-ons** or extensions, use the Fabled API:

### Adding Flags
```java
import studio.magemonkey.fabled.api.util.FlagManager;

// Add flag (duration in ticks)
FlagManager.getFlagData(player).addFlag("advantage_strength", 600);
```

### Checking Flags
```java
boolean hasAdvantage = FlagManager.getFlagData(player).hasFlag("advantage_strength");
```

### Removing Flags
```java
FlagManager.getFlagData(player).removeFlag("advantage_strength");
```

---

### Event Example
```java
@EventHandler
public void onPlayerInteract(PlayerInteractEvent event) {
    if (FlagManager.getFlagData(event.getPlayer()).hasFlag("reckless_attack")) {
        // Apply special effect
    }
}
```

---

### Duration Formatting

- 20 ticks = 1 second  
- 600 ticks = 30 seconds  
- 1200 ticks = 1 minute  
- 72000 ticks = 1 hour  

```java
int duration = 30 * 20; // 30 seconds = 600 ticks
FlagManager.getFlagData(player).addFlag("advantage_strength", duration);
```

---

## Common Flag Combinations

### Advantage + Disadvantage

If a player has both, they cancel out (as per **D&D 5e rules**).  
DnDMechanics handles this automatically.

---

### Condition Stacking

Some conditions apply multiple flags.  
Example: **Unconscious** also applies `is_prone`.

---

## Troubleshooting Flag Issues

If flags aren't working:

1. ✅ Ensure **Fabled plugin** is installed and up-to-date.
2. ✅ Make sure the player has a valid **Fabled character**.
3. ✅ Check that DnDMechanics detects **Fabled**.
4. ✅ Run `/dndreload` after config or skill changes.

> You can also create a **debug skill** that lists all active flags for a player.