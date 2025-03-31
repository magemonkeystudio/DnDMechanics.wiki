# DnDMechanics Commands

DnDMechanics offers a variety of commands to access D&D mechanics, manage conditions, and administer character respecs. Here's a comprehensive list of all available commands.

---

## Core Commands

### `/roll` or `/r`

Rolls a d20 and displays the result.

- **Usage:** `/roll`  
- **Permission:** `dndmechanics.command.roll`  
- **Aliases:** `r`

---

### `/attribute` or `/attr`

Displays your character's D&D ability scores and modifiers.

- **Usage:** `/attribute`  
- **Permission:** `dndmechanics.command.attribute`  
- **Aliases:** `attr`

---

### `/proficiency` or `/prof`

Shows your character's proficiency bonus based on level.

- **Usage:** `/proficiency`  
- **Permission:** `dndmechanics.command.proficiency`  
- **Aliases:** `prof`

---

### `/dndstats` or `/dstats`

Displays detailed character stat information.

- **Usage:** `/dndstats [skillName]`  
- **Permission:** `dndmechanics.command.stats`  
- **Aliases:** `dstats`

---

## Condition System Commands

### `/dndeffect` or `/effect`

Main command for managing D&D condition effects.

- **Permission:** `dndmechanics.command.effect`  
- **Aliases:** `effect`

#### Subcommands:

- `/dndeffect apply <player> <effect> [duration] [dc]`  
  Applies a condition to a player.

- `/dndeffect remove <player> <effect>`  
  Removes a specific condition.

- `/dndeffect clear <player>`  
  Clears all conditions from a player.

- `/dndeffect list <player>`  
  Lists active conditions affecting a player.

- `/dndeffect info <effect>`  
  Shows info about a specific condition.

- `/dndeffect save <player>`  
  Forces a saving throw for all active conditions.

---

### Available Condition Types

Use these condition names with `/dndeffect apply`:

- `BLINDED`
- `CHARMED`
- `DEAFENED`
- `EXHAUSTION`
- `FRIGHTENED`
- `GRAPPLED`
- `INCAPACITATED`
- `INVISIBLE`
- `PARALYZED`
- `PETRIFIED`
- `POISONED`
- `PRONE`
- `RESTRAINED`
- `STUNNED`
- `UNCONSCIOUS`

---

## Respec System Commands

### `/respec`

Admin command to grant respec tokens.

- **Usage:** `/respec give <player> [amount]`  
- **Permission:** `dndmechanics.command.respec.admin`

---

### `/userespec`

Allows a player to begin the respec process.

- **Usage:** `/userespec`  
- **Permission:** `dndmechanics.command.respec.use`

---

### `/respecconfirm`

Confirms and completes the respec process.

- **Usage:** `/respecconfirm`  
- **Permission:** `dndmechanics.command.respec.use`

---

### `/respecs` or `/checkrespecs`

Displays how many respec tokens a player has.

- **Usage:** `/respecs [player]`  
- **Permissions:**  
  - Own: `dndmechanics.command.respecs`  
  - Others: `dndmechanics.command.showrespecs.others`  
- **Aliases:** `checkrespecs`

---

## Administrative Commands

### `/dndreload`

Reloads all configuration files without restarting the server.

- **Usage:** `/dndreload`  
- **Permission:** `dndmechanics.command.reload`

---

### `/dndmechanics` or `/dndm`

Displays base plugin help or reload options.

- **Usage:** `/dndmechanics [reload|help]`  
- **Permission:** `dndmechanics.command.base`  
- **Aliases:** `dndm`

---

## Command Usage Examples

### Applying a Condition

```
/dndeffect apply Steve CHARMED 30 15
```
Applies the **Charmed** condition to player **Steve** for 30 seconds with a DC of 15.

---

### Giving Respec Tokens

```
/respec give Alex 2
```
Gives player **Alex** 2 respec tokens.

---

### Rolling with Debug Info

```
/roll
```
Rolls a d20, showing modifiers and any advantage/disadvantage effects.

---

### Viewing Ability Scores

```
/attribute
```
Displays all six D&D ability scores and their modifiers.
