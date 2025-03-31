# Weapons and Equipment System

## Overview

This guide covers the unique equipment mechanics in the `DnDMechanics` plugin.

---

## Equipment Level Requirement System

### Tier and Level Correspondence

- **Tier 1** = Level 1 Item  
- **Tier 2** = Level 2 Item  
- **Tier 3** = Level 3 Item  
- **Tier 4** = Level 4 Item  
- **Tier 5** = Level 5 Item  

### Level Requirement Configuration

```yaml
user-requirements-by-level:
  level:
    '1': '1'   # Tier 1 item requires player level 1
    '2': '5'   # Tier 2 item requires player level 5
    '3': '11'  # Tier 3 item requires player level 11
    '4': '15'  # Tier 4 item requires player level 15
    '5': '20'  # Tier 5 item requires player level 20
```

### Level Requirement Breakdown

| Item Tier / Level   | Player Level Requirement |
|---------------------|--------------------------|
| Tier 1 (Level 1)    | Character Level 1–4      |
| Tier 2 (Level 2)    | Character Level 5–10     |
| Tier 3 (Level 3)    | Character Level 11–14    |
| Tier 4 (Level 4)    | Character Level 15–19    |
| Tier 5 (Level 5)    | Character Level 20+      |

---

## Weapon System

> **Important Note**  
> THESE MECHANICS ONLY APPLY TO THE ITEMS PROVIDED IN THE PLUGIN

### Weapon Tier Mechanics

- 100+ pre-configured weapons included  
- Tier system replaces traditional "Extra Attack" mechanics  
- Weapons have class and level restrictions  

### Tier Progression Example – *Fighter Weapon Progression*

**Tier 1 Weapon (Levels 1–4)**  
- Damage Range: 1–4  
- Basic weapon capabilities  

**Tier 2 Weapon (Levels 5–8)**  
- Damage Range: 2–8  
- Increased combat ability  
- Usable by Fighters at level 5+  

---

### Weapon Lore Example

```
Masterwork Longsword  
Tier: 2  
Class: Fighter  
Level Requirement: 5+  
Damage: 2-8 Slashing  
```

---

## Armor Class (AC) Configuration

### Lore-Based AC Reading

The plugin reads Armor Class and Type directly from item lore:

```
Armor Class: <number>  
Armor Type: <light/medium/heavy>
```

### AC Calculation Rules

- **Light Armor**: Full Dexterity modifier added  
- **Medium Armor**: Dexterity modifier capped at +2  
- **Heavy Armor**: No Dexterity modifier added  

### Armor Type Significance

**Light Armor**
- Full Dexterity modifier to AC  
- Maximum flexibility  
- Lower base protection  

**Medium Armor**
- Dexterity modifier capped at +2  
- Balanced between protection and mobility  

**Heavy Armor**
- No Dexterity modifier  
- Maximum base protection  
- Minimal mobility impact  

---

## Configuration Options

```yaml
weapon-system:
  enforce-tier-restrictions: true
  enforce-class-proficiency: true

armor-system:
  ac-calculation-method: lore-based
```

---

## Using Custom Weapons and Armor

### Plugin Mechanics Compatibility
- You can use weapons and armor outside of the provided library
- Custom items will work with plugin mechanics IF they follow specific formatting
- Server owners are responsible for correctly configuring custom items

### Lore Requirements
To ensure full compatibility, custom items must include:
- Correct class restrictions
- Appropriate level requirements
- Matching lore format for mechanics to read properly

### Best Practices for Custom Equipment
- Carefully match the lore format of plugin-provided items
- Ensure lore includes necessary metadata
- Test custom items thoroughly
- Use plugin-provided items as a reference template
---

## Troubleshooting

- Make sure the Chestplate properly defines the Armor Class
- Check character level against item tier  
- Review server logs for equipment restrictions  
