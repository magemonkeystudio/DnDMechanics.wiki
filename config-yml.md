# config.yml Reference

The `config.yml` file is the main configuration file for DnDMechanics. It controls general plugin settings, database connectivity, and gameplay mechanics.

---

## General Settings

```yaml
# Plugin Settings
settings:
    debug: true  # Set to true to enable debug messages
```

**`debug`**: When set to `true`, detailed information is logged to the console to help troubleshoot issues. For production servers, set this to `false` to reduce console spam.

---

## Dice Settings

```yaml
# Dice Settings
dice:
    broadcast-rolls: false  # Whether to broadcast rolls to nearby players
    roll-distance: 10       # Distance in blocks to broadcast rolls
```

- **`broadcast-rolls`**: If enabled, dice rolls will be visible to players within the defined distance.  
- **`roll-distance`**: Radius (in blocks) for broadcasting dice roll messages.

---

## MySQL Configuration

```yaml
# MySQL settings
mysql:
    enabled: true
    host: localhost
    port: 3306
    database: dnd_database
    username: root
    password: yourpassword
    useSSL: false
    allowPublicKeyRetrieval: true
```

DnDMechanics supports both MySQL and flat file storage.

- **`enabled`**: `true` for MySQL, `false` for flat file storage  
- **`host`**, **`port`**, **`database`**, **`username`**, **`password`**: Your MySQL connection details  
- **`useSSL`**: Use SSL for secure database connections  
- **`allowPublicKeyRetrieval`**: Required for some MySQL configurations  

> If MySQL is disabled or the connection fails, the plugin will automatically fall back to file storage.

---

## Armor Class Values

```yaml
# Armor Class Values for different mob types
armor-class:
    "brittle skeleton": 12
    "zombie": 8
    "skeleton": 13
    "goblin": 15
    "orc": 13
    "troll": 15
```

- Defines custom **Armor Class (AC)** values by mob name (case-insensitive).  
- If a mob is not listed, it defaults to AC **10**.  
- Suggested AC range: **8–20**, following D&D standards.

---

## Attack Notifications

```yaml
# Attack Roll Notifications
attack-notifications:
    attacker:
        miss: "&c[DnD] Your attack missed completely!"
        crit: "&e[DnD] &6CRITICAL HIT! &eYou struck with exceptional precision!"
        blocked-by-ac: "&e[DnD] Your attack was blocked by the target's Armor Class."
    target:
        miss: "&a[DnD] The attack against you missed!"
        crit: "&c[DnD] You were struck by a devastating critical hit!"
        protected-by-ac: "&a[DnD] Your Armor Class protected you from the attack."
```

- Messages are grouped by recipient (`attacker` or `target`)  
- Customize messages using **Minecraft color codes** (use `&` symbols)

---

## Respec System Messages

```yaml
# Respec System Messages
messages:
    prefix: "§e[DnDMechanics] §r"
    player-only: "§cThis command can only be used by players."
    no-permission: "§cYou do not have permission to use this command."
    # Additional messages...
```

- Controls all messaging for the **respec system**  
- Supports placeholder variables:
  - `{player}` = Player's name  
  - `{amount}` = Number of respecs given/used  
  - `{remaining}` = Number of respecs remaining  

---

## Respec System Configuration

```yaml
# Respec system configuration
respecs:
    free-respecs: 1       # Max free respecs per character
    cooldown: 24          # Cooldown in hours between respecs
```

- **`free-respecs`**: Number of free respecs granted per character  
- **`cooldown`**: Time in hours before another respec is allowed

---

## Tips for Configuring `config.yml`

- **Economy Integration**: Adapt respec system to fit your economy plugin  
- **Monster Difficulty**: Adjust AC values to fine-tune combat difficulty  
- **Custom Mobs**: Add AC entries for any mobs you create with custom names  
- **Database Security**: Use a dedicated MySQL user with limited permissions  
- **Color Coding**: Use consistent color codes for a polished player experience
