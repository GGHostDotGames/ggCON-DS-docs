# RCON tools

If your server's page in GG Nexus shows **ggCON-DS RCON**, you can connect a standard Source RCON tool. RCON is off until you
switch it on.

1. On your server's **Overview** in GG Nexus, find **ggCON-DS RCON** and select **Switch RCON on**.
2. Copy the **RCON address** and the **RCON password** into your tool. It can take a few minutes before the server accepts it.

RCON is read only for now. Commands that change something are refused.

| Command | What it shows |
|---|---|
| `help` | The commands you can use |
| `players` | Who is connected |
| `status` | The state of the server |
| `settings` | The game's settings |
| `events` | Recent events |
| `kills` | Recent player kills |
| `mods` | The Workshop mods installed on your server |

**Make a new password** in GG Nexus replaces the old one and disconnects every tool that used it. **Switch RCON off** deletes
the password.
