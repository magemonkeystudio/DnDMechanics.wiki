# effects.yml Reference

The `effects.yml` file controls all aspects of the condition system in **DnDMechanics**. This file allows you to customize how D&D conditions like **Blinded**, **Paralyzed**, and **Stunned** work on your server.

---

## General Settings

```yaml
settings:
  saving-throws-enabled: true
  automatic-saving-throws: true
  saving-throw-interval: 600
  show-effect-messages: true
```

**Explanation:**

- **`saving-throws-enabled`**: Allows players to attempt saving throws to end conditions early.  
- **`automatic-saving-throws`**: If true, saving throws are attempted automatically at intervals.  
- **`saving-throw-interval`**: Time between automatic saving throws in ticks (20 ticks = 1 second).  
- **`show-effect-messages`**: Displays messages when conditions are applied or removed.

---

## Condition Configuration

Each condition has its own section under `conditions:` with detailed settings.

```yaml
conditions:
  blinded:
    material: GRAY_DYE
    custom-model-data: 1001
    default-duration: 600
    default-dc: 15
    description: "Cannot see; automatically fails ability checks that require sight"
    saving-throw-ability: strength
```

**Per-Condition Options:**

- **`material`**: Minecraft item used for UI display.
- **`custom-model-data`**: Custom model ID for resource pack visuals.
- **`default-duration`**: Time in ticks (20 ticks = 1 second).
- **`default-dc`**: Saving throw difficulty to end the effect early.
- **`description`**: Short explanation of the effect.
- **`saving-throw-ability`**: Ability score used for the saving throw.

---

## Available Conditions

The plugin includes all **15 standard D&D 5e conditions**:

1. **Blinded**: Disadvantage on attacks; can’t see; others have advantage
2. **Charmed**: Can’t attack charmer; charmer has social advantage
3. **Deafened**: Can’t hear; fails checks requiring hearing
4. **Exhaustion**: Tiered penalties that worsen with each level
5. **Frightened**: Disadvantage while the source of fear is visible
6. **Grappled**: Speed is 0; ends if grappler is incapacitated
7. **Incapacitated**: Can’t take actions or reactions
8. **Invisible**: Can’t be seen; advantage on attacks; attackers have disadvantage
9. **Paralyzed**: Can’t move; auto-fail Str/Dex saves; attackers have advantage
10. **Petrified**: Transformed into stone; unaware of surroundings
11. **Poisoned**: Disadvantage on attacks and ability checks
12. **Prone**: Disadvantage on ranged attacks; melee attackers have advantage
13. **Restrained**: Speed 0; disadvantage on attacks and Dex saves
14. **Stunned**: Incapacitated; auto-fail Str/Dex saves
15. **Unconscious**: Falls to ground; drops items; can’t act or save

---

## Visual Effects and Integration

Conditions can be visually represented using:

- **Material**: Controls what shows in menus or UI.
- **Custom Model Data**: Enables texture overrides using a resource pack.
- **Duration**: How long the condition lasts by default.

---

## Default Saving Throw Abilities

| Ability       | Conditions Used For                                     |
|---------------|----------------------------------------------------------|
| **Strength**  | Blinded, Grappled, Prone                                 |
| **Dexterity** | Prone, Restrained                                        |
| **Constitution** | Deafened, Exhaustion, Incapacitated, Paralyzed, Petrified, Poisoned, Stunned, Unconscious |
| **Wisdom**    | Charmed, Frightened, Invisible                           |

---

## Tips for Configuring `effects.yml`

1. **Difficulty Adjustment**  
   Customize `default-dc` values to make effects easier or harder to resist.

2. **Duration Balancing**  
   Modify `default-duration` to make effects longer/shorter. (20 ticks = 1 sec)

3. **Resource Pack Integration**  
   Use `custom-model-data` to give each condition a unique appearance.

4. **Saving Throw Optimization**  
   Increase `saving-throw-interval` to reduce server load on large servers.

5. **Combat Flow**  
   Reduce durations for powerful effects like **Stunned** in PvP-focused servers.