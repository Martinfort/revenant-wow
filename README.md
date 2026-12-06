# Revenant Muster hub

Guild Muster for <The Revenant>, outside the game: https://martinfort.github.io/revenant-wow/

Pages: Home, Raids, Events, Fundraisers, Crafting (Worker board, Find a crafter, Looking for, Professions, Most requested, Lockboxes, Market), Community (kudos, polls, tabard contest) and the Roster.

Where the data comes from:
- `data/guild.json`: published by the **Guild Muster Companion** on an officer's PC whenever Guild Muster saves (logout or /reload). Only what members can see in game; never officer notes, audit, history, scripts, security or the blacklist. Anonymous donors stay "Anonymous".
- `data/raidhelper.json`: Raid-Helper events and sign-ups, refreshed every 15 minutes by the GitHub Action (`.github/workflows/raidhelper.yml`). Discord user IDs are not published.

Until `data/guild.json` exists the site shows sample data.
