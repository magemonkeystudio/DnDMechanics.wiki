# Attack Rolls System

## Ability Score Modifier Chart

Ability modifiers are calculated based on the following chart:

| Ability Score | Modifier |
|---------------|----------|
| 1–3           | -4       |
| 4–5           | -3       |
| 6–7           | -2       |
| 8–9           | -1       |
| 10–11         | +0       |
| 12–13         | +1       |
| 14–15         | +2       |
| 16–17         | +3       |
| 18–19         | +4       |
| 20–21         | +5       |
| 22–23         | +6       |
| 24–25         | +7       |
| 26–27         | +8       |
| 28–29         | +9       |
| 30            | +10      |

---

## Proficiency Bonus Progression

Automatically applied based on character level:

| Character Level | Proficiency Bonus |
|-----------------|-------------------|
| 1–4             | +2                |
| 5–8             | +3                |
| 9–12            | +4                |
| 13–16           | +5                |
| 17–20           | +6                |

---

## Attack Roll Mechanics

### Basic Components
An attack roll consists of:
- Base d20 roll
- Ability modifier
- Proficiency bonus

### Attack Types
- **Melee Attacks**: Use Strength modifier
- **Ranged Attacks**: Use Dexterity modifier
- **Spell Attacks**: Use spellcasting ability modifier

### Roll Resolution
1. Roll a d20
2. Add appropriate ability modifier
3. Add proficiency bonus
4. Compare total to target's Armor Class (AC)

### Success Criteria
- **If total ≥ target's AC**: Hit
- **If total < target's AC**: Miss
- **Natural 20**: Always hits (Critical Hit)
- **Natural 1**: Always misses

### Critical Hits
- Occurs on a natural 20
- Typically doubles base weapon damage
- Represents an exceptionally precise attack

### Advantage and Disadvantage
- **Advantage**: Roll 2d20, take highest
- **Disadvantage**: Roll 2d20, take lowest  
Triggered by:
- Specific character conditions
- Tactical positioning
- Special abilities

---

## Configuration Options

```yaml
combat:
  critical-hit-multiplier: 2
  attack-notifications: true
  debug-mode: false
```

---

## Performance Considerations

- Lightweight calculation system  
- Minimal server resource usage  
- Integrated with Fabled skills plugin

---

## Best Practices

- Understand your character's primary ability  
- Pay attention to condition effects  
- Use tactical positioning  
- Communicate with team members
