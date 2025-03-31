# Respec System

The DnDMechanics plugin includes a comprehensive respec system that allows players to reset their skill points and rebuild their characters. This feature is essential for any D&D-style server, giving players the opportunity to try different builds without starting over.

## Overview

Respecs are tokens that allow players to reset their skill points in the Fabled class system. Each player can have multiple respec tokens, and server administrators control their distribution.

## Features

- Token-based respec system
- MySQL or file storage for respec data
- Admin commands for giving respecs
- Player commands for using respecs
- PlaceholderAPI support for displaying respec counts

## Configuration

The respec system can be configured in `config.yml`:

```yaml
respecs:
  # Maximum number of free respecs per character
  free-respecs: 1

  # Cooldown between respecs (in hours)
  cooldown: 24
```

## Commands

### Admin Command: `/respec`
Gives respec tokens to a player.

**Usage:** `/respec give <player> [amount]`  
**Permission:** `dndmechanics.command.respec.admin`

### Player Command: `/userespec`
Begins the respec process.

**Usage:** `/userespec`  
**Permission:** `dndmechanics.command.respec.use`

### Player Command: `/respecconfirm`
Confirms and applies the respec.

**Usage:** `/respecconfirm`  
**Permission:** `dndmechanics.command.respec.use`

### Player Command: `/respecs` or `/checkrespecs`
Checks how many respec tokens a player has.

**Usage:** `/respecs [player]`  
**Permissions:**
- View own: `dndmechanics.command.respecs`
- View others: `dndmechanics.command.showrespecs.others`

## Permissions

| Permission                                  | Description                                | Default |
|--------------------------------------------|--------------------------------------------|---------|
| `dndmechanics.command.respec.admin`        | Allows giving respec tokens to players     | op      |
| `dndmechanics.command.respec.use`          | Allows using respec tokens                 | true    |
| `dndmechanics.command.respecs`             | Check own respec count                     | true    |
| `dndmechanics.command.showrespecs.others`  | Check other players' respec counts         | op      |

## Placeholders (PlaceholderAPI)

You can display respec counts using these placeholders:

- `%dndmechanics_respecs%`: Shows the number of respec tokens the player has
- `%dndmechanics_respecs_remaining%`: Shows how many respecs are left

## Tips for Server Owners

- Grant respecs as quest rewards, vote rewards, or admin tools
- Combine respec cooldown with your economy or point system
- Limit respec access in PvP-heavy environments to preserve balance

## Troubleshooting

If respecs aren't working:

1. ✅ Ensure the player has permission
2. ✅ Check if the cooldown is still active
3. ✅ Verify the player has respec tokens
4. ✅ Use `/dndreload` after editing config settings