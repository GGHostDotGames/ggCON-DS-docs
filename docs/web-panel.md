# Web panel

Admins can change settings. Viewers see the same pages, read only.

## Dashboard

Whether the server is up, its game version, map, uptime and number of players, and your server's entry in the public
PC server list.

![The Dashboard: server up, game version, map, uptime, 12 of 50 players, and the server's entry in the public list](img/dashboard.png)

## Players

Everyone who is connected, with their Steam ID, squad and map square. You can filter by name or Steam ID.

![The player list, with each player's name, Steam ID, squad and map square](img/players.png)

The **Squads** list shows each squad's members, its leader, and who is offline or dead. If the server cannot read a
player's squad, the panel says **Not known**. It never guesses "No squad".

Select a player to see their details and the actions your server offers for them.

## Map

Your players' positions on the map. On Mirny you see a picture of the map with the same cell names as in the game. Other
maps show positions on a plain grid.

![The Mirny map with cell names, and a green dot for each player](img/map.png)

## Kill feed

Recent player kills, newest first, with both players, the weapon and the distance. The killer's name and weapon can take
a minute or two to appear, because they come from the game's own log.

**Show on map** is available for kills the server saw happen. A kill on a squadmate is marked **Squadmate**.

## Server settings

The game's own settings, read from the running server. Every change asks you to confirm.

!!! warning "Use this page with care"
    A confirmed change means the server now holds the new value. It does not prove that the change works in play or that it
    survives a restart. For settings you rely on, use your server's configuration in GG Nexus.

## Discord

Keeps one message in your Discord channel up to date with whether the server is online, how many are playing and the
wipe time.

![Preview of the Discord message: server name, online, 12 of 50 players, last wipe and last check](img/discord-card.png)

1. In Discord, open the channel's settings, then **Integrations**, then **Webhooks**, and create a webhook.
2. Copy its URL, and paste it into the **Discord** page.
3. Check the preview, switch the card on and save.
4. Pin the message in Discord by hand if you want it at the top.

If the page says Discord is not set up on your server, ask GG Host support to switch it on.

Treat the webhook URL like a password: anyone who has it can post in that channel. The panel never shows it again after
you save.

## Activity log

Every change made through the panel, newest first, with who made it. It also lists shop purchases.

## Diagnostics

Signs of stutter on your server, read from the game's log. Useful when players report lag.
