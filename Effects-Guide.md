# DnDMechanics Effects Guide

This guide explains how to use DnDMechanics’ powerful **D&D effects system** with the **Fabled web editor** to create authentic Dungeons & Dragons mechanics on your Minecraft server.

---

## Understanding D&D Effects

DnDMechanics implements all **15 standard D&D 5e status effects**:

| Effect       | Description                                                   | Saving Throw |
|--------------|---------------------------------------------------------------|--------------|
| Blinded      | Cannot see; disadvantage on attacks; others have advantage    | Strength     |
| Charmed      | Can’t attack charmer; charmer has social advantage            | Wisdom       |
| Deafened     | Can’t hear; fails checks requiring hearing                    | Constitution |
| Exhaustion   | Tiered effects with increasing penalties                      | Constitution |
| Frightened   | Disadvantage on checks while source of fear is visible        | Wisdom       |
| Grappled     | Speed = 0; ends if grappler is incapacitated                  | Strength     |
| Incapacitated| Can’t take actions or reactions                               | Constitution |
| Invisible    | Can’t be seen; advantage on attacks                           | Wisdom       |
| Paralyzed    | Can’t move; auto-fail Strength/Dexterity saves                | Constitution |
| Petrified    | Transformed to stone; incapacitated and unaware               | Constitution |
| Poisoned     | Disadvantage on attacks and ability checks                    | Constitution |
| Prone        | Limited movement; disadvantage on attacks                     | Dexterity    |
| Restrained   | Speed = 0; disadvantage on Dex saves and attacks              | Dexterity    |
| Stunned      | Incapacitated; auto-fail Strength/Dexterity saves             | Constitution |
| Unconscious  | Drops items; auto-fails all saves                             | Constitution |

---

## Applying Effects with Command Mechanic

Use the **Fabled web editor** and the **Command mechanic** to apply effects easily.

### Basic Format

```
dndeffect apply {target} EFFECT_NAME DURATION DC
```

- `{target}` or `{caster}`: Affects the skill target or the caster  
- `EFFECT_NAME`: The name of the effect in **UPPERCASE**  
- `DURATION`: Duration in seconds  
- `DC`: Saving Throw difficulty (0 for self-buffs)

---

### Using `{caster}` and `{target}`

| Example | Explanation |
|--------|-------------|
| `dndeffect apply {target} BLINDED 5 15` | Applies **Blinded** to the skill's target |
| `dndeffect apply {caster} INVISIBLE 10 0` | Makes the **caster** invisible for 10s |

---

### Example: Creating a Stun Effect

1. Create a skill in the Fabled web editor  
2. Add a **Command** mechanic with:
```
dndeffect apply {target} STUNNED 10 15
```

DnDMechanics will:
- Handle visual effects
- Restrict player actions
- Manage saving throws
- Automatically end the effect when appropriate

---

## Automated Saving Throws

DnDMechanics automatically handles saving throws:

- Affected players make saves at set intervals
- Appropriate ability score is used (see table above)
- If successful, the effect ends
- Messages are displayed to inform the player

> ⚠️ **No extra mechanics are needed for saving throws** in your skill design.

---

## Command Examples for Different Effects

### Basic Combat Spell: Paralysis
```
dndeffect apply {target} PARALYZED 8 16
```

### Fear Effect with Lower DC
```
dndeffect apply {target} FRIGHTENED 15 12
```

### Powerful Petrification
```
dndeffect apply {target} PETRIFIED 30 18
```

### Exhaustion (Single Level)
```
dndeffect apply {target} EXHAUSTION 60 14
```

### Exhaustion (Level 2)
```
dndeffect apply {target} EXHAUSTION 60 14 2
```

### Self-Buff: Invisibility
```
dndeffect apply {caster} INVISIBLE 20 0
```

---

## Removing Effects

### Remove a Specific Effect
```
dndeffect remove {target} BLINDED
```

### Remove All Effects
```
dndeffect clear {target}
```

### Force a Saving Throw
```
dndeffect save {target}
```

---

## Designing Skills with Effects

### Gameplay Considerations

- **Duration**: Short for strong effects (Stunned), longer for mild ones (Poisoned)
- **DC**: 13–16 for balanced effects; 17+ for powerful spells
- **Cooldowns**: Prevent spamming strong effects
- **Counterplay**: Create skills to remove or resist effects

---

### Example: Complete Spell Design — *Hold Person*

1. Add a Command mechanic:
```
dndeffect apply {target} PARALYZED 6 15
```
2. Add a visual particle effect  
3. Add a cooldown (e.g., 45s)  
4. (Optional) Add a resource cost

---

## Advanced Usage: Chaining Effects

You can stack multiple effects in a single skill:

```
dndeffect apply {target} POISONED 10 14
dndeffect apply {target} BLINDED 5 16
```

---

## Troubleshooting Effects

If an effect doesn't apply:

- ✅ Confirm **effect name is uppercase**
- ✅ Make sure **DnDMechanics & Fabled** are updated
- ✅ Check the **command syntax** in the skill
- ✅ Use `/dndreload` after config/skill edits
- ✅ Check **permissions** for the player

---

## Example Class Skills Using Effects

### Wizard: Paralyzing Touch
```
dndeffect apply {target} PARALYZED 5 15
```

### Ranger: Blinding Arrow
```
dndeffect apply {target} BLINDED 8 14
```

### Rogue: Poisoned Blade
```
dndeffect apply {target} POISONED 12 13
```

### Barbarian: Intimidating Presence
```
dndeffect apply {target} FRIGHTENED 10 15
```

### Cleric: Divine Shield
```
dndeffect apply {caster} INVISIBLE 5 0
```
