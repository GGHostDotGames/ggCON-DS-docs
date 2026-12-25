# Help and known limits

## Known limits in the beta

- **After a Deadside update**, ggCON-DS can switch itself off until GG Host releases a matching version. Your game server
  keeps running, but the panel cannot read it and the in-game menu does not work until then. Once the version is out, open
  the **Settings** tab in GG Nexus, select **Update** on ggCON-DS under **Add-ons**, and restart your server.
- **Messages, bans and the server password** are not in the panel yet. Use the game's own admin panel for those.
- **Map picture:** only Mirny has one. Potny and generated maps show a plain grid.
- **Squads** are new and have not been used on many live servers. Please tell us if a squad looks wrong.
- **PC only.** Console servers are not supported.

## Something is not working

| What you see | What to do |
|---|---|
| **Server unreachable** in the panel | The game server may be stopped or restarting. If it is running and this does not clear in a few minutes, contact GG Host support. |
| **The in-game shop needs the ggCON mod** on the Store page | Normal after a restart. The mod connects when a player joins. If it stays while players are online, check that Workshop item 3846482738 is on your **Mods** tab, then contact GG Host support. |
| A sign-in link has expired | Open ggCON-DS from GG Nexus again. |
| You can look but not change anything | You are signed in as a viewer. Ask the server's owner to change your access in GG Nexus. |
| Contracts or paychecks are on but nobody is paid | Check that the amounts and limits are above 0. The page says what is missing. |
| Players report that mod versions differ | They need to restart Steam, then join again. If it still happens, your server has not loaded the mod update yet: in GG Nexus, open the Mods tab, press **Check for updates now**, then restart your server. |

## Turning it off

ggCON-DS is optional. To remove it:

1. Open your server in GG Nexus, go to the **Settings** tab and remove **ggCON-DS** under **Add-ons**.
2. Remove Workshop item **3846482738** on the **Mods** tab.
3. Restart your server.

Your ggCON-DS data stays on your server, so your store and settings are still there if you install it again.

## Feedback

ggCON-DS is in beta, and your reports decide what we fix and build next. You need a free GitHub account.

| I want to... | Use this form |
|---|---|
| Report something that does not work | [Bug report](https://github.com/GGHostDotGames/ggCON-DS-docs/issues/new?template=bug_report.yml) |
| Ask for something new | [Feature request](https://github.com/GGHostDotGames/ggCON-DS-docs/issues/new?template=feature_request.yml) |
| Tell us what you think | [Feedback](https://github.com/GGHostDotGames/ggCON-DS-docs/issues/new?template=feedback.yml) |

- **Help with your server or account:** contact GG Host support.

GitHub issues are public. Never post passwords, webhook URLs, RCON details or other private information there.
