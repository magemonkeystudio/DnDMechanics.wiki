# DnDMechanics Permissions

DnDMechanics uses a permission system to control access to commands and features. This guide explains all available permissions and how to set them up on your server.

---

## Permission Structure

Permissions follow a hierarchical structure:

- `dndmechanics.*` – Grants access to **all plugin features**
- `dndmechanics.command.*` – Grants access to **all commands**
- `dndmechanics.command.[specific]` – Grants access to **specific commands**

---

## Permission Nodes

### Wildcard Permissions

| Permission                  | Description                                      | Default |
|----------------------------|--------------------------------------------------|---------|
| `dndmechanics.*`           | Grants access to all DnDMechanics features       | op      |
| `dndmechanics.command.*`   | Grants access to all DnDMechanics commands       | op      |

---

### Basic Commands

| Permission                          | Description                          | Default |
|------------------------------------|--------------------------------------|---------|
| `dndmechanics.command.base`        | Access to `/dndmechanics` base cmd   | true    |
| `dndmechanics.command.roll`        | Allows using `/roll`                 | true    |
| `dndmechanics.command.attribute`   | Allows using `/attribute`            | true    |
| `dndmechanics.command.proficiency` | Allows using `/proficiency`          | true    |
| `dndmechanics.command.stats`       | Allows using `/dndstats`             | true    |

---

### Administrative Permissions

| Permission                        | Description                                  | Default |
|----------------------------------|----------------------------------------------|---------|
| `dndmechanics.command.reload`    | Allows reloading plugin configuration        | op      |
| `dndmechanics.command.effect`    | Access to the condition effect system        | op      |

---

### Respec System Permissions

| Permission                                 | Description                                | Default |
|-------------------------------------------|--------------------------------------------|---------|
| `dndmechanics.command.respec.admin`       | Allows giving respec tokens to players     | op      |
| `dndmechanics.command.respec.use`         | Allows using respec tokens                 | true    |
| `dndmechanics.command.respecs`            | Check own respec count                     | true    |
| `dndmechanics.command.showrespecs.others` | Check other players' respec counts         | op      |

---

## Default Permission Settings

By default, the following permissions are **granted to all players**:

- `/dndmechanics`
- `/roll`
- `/attribute`
- `/proficiency`
- `/dndstats`
- `/userespec`, `/respecconfirm`
- `/respecs` (own count only)

> All other commands are restricted to server operators (`op`) by default.

---

## Setting Up Permissions

### With LuckPerms

Use the following commands:

```bash
# Give a player access to condition effects
/lp user <username> permission set dndmechanics.command.effect true

# Give all players in a group access to manage respecs
/lp group <groupname> permission set dndmechanics.command.respec.admin true

# Remove a permission
/lp user <username> permission unset dndmechanics.command.effect
```

---

### With GroupManager

```bash
# Add permission to a player
/manuaddp <player> dndmechanics.command.effect
```

Or add it to your `groups.yml`:

```yaml
groups:
  Moderator:
    permissions:
      - dndmechanics.command.effect
```

---

## Permission Inheritance

DnDMechanics supports **permission inheritance**:

- `dndmechanics.*` → Grants access to **everything**
- `dndmechanics.command.*` → Grants access to **all commands**
- `dndmechanics.command.respec.*` → Grants access to all **respec-related commands**

---

## Recommended Permission Setups

### For RPG Servers

```bash
# Default players
/lp group default permission set dndmechanics.command.roll true
/lp group default permission set dndmechanics.command.attribute true
/lp group default permission set dndmechanics.command.proficiency true
/lp group default permission set dndmechanics.command.respec.use true

# Dungeon Masters or Moderators
/lp group dm permission set dndmechanics.command.effect true

# Server Admins
/lp group admin permission set dndmechanics.* true
```

---

### For Survival Servers with RPG Elements

```bash
# All players
/lp group default permission set dndmechanics.command.roll true
/lp group default permission set dndmechanics.command.attribute true

# VIP players (paid perks)
/lp group vip permission set dndmechanics.command.respec.use true

# Staff
/lp group mod permission set dndmechanics.command.effect true
/lp group admin permission set dndmechanics.* true
```

---

## Troubleshooting Permissions

If players can’t use commands they should have access to:

- ✅ Check the **permission node** spelling (case-sensitive)
- ✅ Verify your **permissions plugin** is working
- ✅ Test with **temporary OP** to rule out plugin issues
- ✅ Check for **permission errors in console**