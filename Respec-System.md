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

- `free-respecs`: Number of free respecs granted to each character
- `cooldown`: Hours a player must wait between using respec tokens

You can customize messages and permissions related to the respec system in the `messages` section of the config.

