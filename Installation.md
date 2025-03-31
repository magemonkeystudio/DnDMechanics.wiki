# Installation Guide

## Prerequisites
- Minecraft Server running Spigot or Paper (Version 1.21+)
- Java 17 or higher
- Fabled Skills Plugin (Required)
- PlaceholderAPI (Optional)

## Installation Steps

### Step 1: Download the Plugin
1. Visit the Releases page: https://github.com/YourGitHubUsername/DnDMechanics/releases
2. Download the latest `DnDMechanics.jar` file.
3. Place the `.jar` file into your server's `plugins` folder.

### Step 2: Configure MySQL (Optional)
By default, the plugin uses file-based storage. To enable MySQL storage:

1. Navigate to your server's `plugins/DnDMechanics` folder.
2. Open the `config.yml` file.
3. Edit the MySQL section with your database details:

<pre>
mysql:
  enabled: true
  host: localhost
  port: 3306
  database: dnd_database
  username: your_username
  password: your_password
</pre>

### Step 3: Restart Your Server
- Restart your server to load DnDMechanics.
- Check your server console for successful startup messages.

## Dependencies
- Fabled: Character class and skills integration (Required)
- PlaceholderAPI: Enables additional placeholders (Optional)

## Troubleshooting
- Ensure all required plugins (especially Fabled) are installed.
- Check your server logs for errors.
- Verify that you are using Java 17 or newer.
