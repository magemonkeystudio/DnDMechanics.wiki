# DnDMechanics Configuration

DnDMechanics provides flexibility through its configuration files, allowing server owners to customize various aspects of the plugin to suit their server's gameplay style and theme.

---

## Configuration Files

The plugin uses two main configuration files:

### [config.yml](config-yml)

The primary configuration file controls general plugin settings, database connectivity, armor class values for mobs, combat messaging, and the respec system.

**Key sections include:**
- General debug settings  
- MySQL database configuration  
- Armor Class values for different mob types  
- Combat notification messages  
- Respec system settings and messages  

---

### [effects.yml](effects-yml)

This specialized configuration file handles all settings related to D&D condition effects, such as **Blinded**, **Charmed**, and **Stunned**.

**Key sections include:**
- General condition system settings  
- Individual configuration for all 15 D&D conditions  
- Saving throw mechanics  
- Visual appearance and duration settings  

---

## First-Time Setup

When first installed, DnDMechanics will generate default configuration files that follow standard **D&D 5e** rules. These default configurations work well for most servers, but you may want to review and adjust the settings to better suit your server's specific needs.

**Key settings to review initially:**
- MySQL configuration (if using a database)  
- Armor class values for any custom mobs  
- Message customization for your server's branding  

---

## Reloading Configuration

After making changes to any configuration file, use the following command to apply the changes without restarting your server:

```
/dndreload
```

This command requires the following permission:

```
dndmechanics.command.reload
```
