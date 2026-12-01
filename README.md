<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](dist_src/README.ru.md)

An unofficial mod that adds **co-op** to **Trepang2**: **Horde (Survival)** mode and the whole **story campaign** (since v1.0).
Built on Unreal Engine's own networking plus the [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) mod loader.

> The mod was made with AI (Claude) to the player's design. It is not affiliated with Trepang Studios /
> Team17. No game files are stored or distributed here.

**Current version: v1.0.14** — download it from [Releases](../../releases).
Notes for every version are in [docs/releases](docs/releases).

![Host sees the partner](screenshots/host_sees_client.png)

## Install (both players)
1. Close the game, unpack the release zip, run `install.bat` (finds Trepang2 through Steam).
2. Start the game once; if the mod says "restart the game once" — restart it.

## Play
Everything is in one menu: press **F4** (main menu or in a level).
HOST, NEXT ARENA (Horde), JOIN (type the address), LEAVE, players, network mode (IP / Steam),
Steam invite, ENEMY HEALTH (tougher enemies for more players), and LOOK - your look for the others (safehouse outfit or any of 300 enemy variants
in 30 factions) with a turning preview of it.

Over the internet the host needs **UDP port 7777** open, or both players use Porthole / Radmin VPN / ZeroTier.

**Steam mode (experimental):** switch it in the F4 menu (both players, then restart the game). The host's
SteamID64 is shown in the menu; the friend types it as the join address. No port forwarding needed.
Easier: the host presses **INVITE (STEAM)** in the F4 menu and picks the friend in the Steam overlay;
the friend accepts the invite (or clicks "Join game" on the host in the Steam friends list, or the
host's name under "Steam friends hosting" in the F4 menu) and joins automatically.
Not yet tested between two different Steam accounts.

## Campaign
Side missions work the same way. Play the campaign as usual; in the safehouse or in a mission the host presses **F4 → HOST** (the level
reloads from the last checkpoint with the server on) and the friend joins. Wherever the host's game goes
(mission start, next level, checkpoint, restart) friends follow automatically. Story triggers are shared,
enemy squads come from the host, everyone down = back to the last checkpoint. Since v0.7 cutscenes play for
everyone at the same time (and wait until every player has come to where they start - "waiting for players k/n"), radio/dialogue lines with subtitles are heard by all, and doors the host's story
unlocks are unlocked for everyone. Since v0.7.4 anything used with the interact key (terminals, buttons,
levers, elevators, scripted scenes like the cultists' heavy doors) is shared - a partner pressing F moves
the story for everyone - and story objective markers show for every player.

## Features
- Each player plays their own full character; enemies, waves and money run on the host.
- Shots, damage (incl. headshots) and enemy deaths synced both ways; enemies hurt both players.
- Horde HUD for the partner; down & revive instead of death; auto-reconnect after an arena restart.
- Partners can use the Horde shop (shared money); partner picks up dropped / bought weapons; partner kills earn Horde money; partner markers; up to 4 players.
- Partners' reload, weapon melee strike, grenade throw and weapon switch are shown on their body.
- Tougher enemies for more players: +0..200% health per extra player (F4 menu - ENEMY HEALTH, default +50%).
- Boss health bars for every player.
- While down you watch through your partner's eyes (left click - your own view).
- Missions finished, HVTs killed, weapon customizations and dual wield count in every player's own unlocks.
- When the level moves the host far away (Backrooms, scene cuts), partners are brought along automatically.
- F4 player list shows each player's health (or DOWN) and ping.
- Flashlights (T) are seen by everyone; slow-mo (Q) - the host's or a partner's - slows time for all players; invisibility (E) hides you from everyone and from the enemies.
- Partner markers show their health ("Name 60%") or DOWN.
- Stuck or fell through the map? F4 - TO THE HOST puts you next to the host.
- Ping (X): a marker with your name where you look, for everyone.
- Human shields: a partner can grab an enemy (hold it, let it go, throw it) and everyone sees it.
- Partner fire (incendiary rounds, molotovs) burns the real enemies; burning enemies burn for everyone.
- Every side mission and all 47 Horde arenas checked with a partner; partners get back in on their own after an arena change.
- Steam mode works (it used to ask for a restart forever); better sync over VPN / the internet (higher network speed).
- F4 menu in three short tabs: CO-OP, LOOK, EXTRAS.
- Enemy looks that froze the game (28 of 328) are left out; the F4 LOOK preview no longer crashes co-op games.
- EXTRAS (optional, each player sets their own, off = the game as it is): health regen up to 50/75/100%, max armor 100/200/300, auto resupply (ammo, grenade, focus every 60/30 s), resupply on kill, heal on execution, keep your weapon mods on guns you pick up, remember cheats between game launches, randomizer (weapon mods and colours).
- F6 quick access: weapon mods anywhere; in the safehouse missions, outfit, combat simulator, cheats; in Horde the shop.
- Elevators, roll-up doors, laser gates and other scripted level pieces move / change for everyone.
- Fell off the map? You're brought back to the host automatically.
- Up to 4 players (F4 list, spectating cycles through every partner, joins and level changes tested with 4 game copies).
- Checkpoint reloads and joining a mission in progress no longer crash the partner; every campaign map checked with a partner (join + level restarts).
- The end of the game works in co-op: after the final credits partners stay in the main menu ("the end").

## Known issues
See [docs/releases](docs/releases). v1.0: every campaign map, Horde arena and side mission has been played in co-op with joins, restarts, checkpoint reloads, mission ends and the credits. Boss fights are shared like every other enemy, but their scripted scenes have not been played start to finish in co-op yet - reports welcome.

Up to 4 players: every feature was run through big automated test passes with 1, 2, 3 and 4 game copies. v1.0.1: friends can join one after another at any time. v1.0.3: smoother partners over VPN / internet, partner hits count as seen on their screen, no ghost enemies. v1.0.8: the joining player can pick up weapons, sees their own bullets, executions work, safehouse airlock doors per player. v1.0.9: fixes from the automatic crash reports (first start, level changes, cutscene hold). v1.0.10: extra checks when a partner's body changes its look (one such crash still came from that version, cause not found yet). v1.0.11: the outfit preview crash, mod tasks no longer run inside other game code, the reconnect counter works. v1.0.12: LOOK in the main menu no longer crashes the game (the real cause of the body-look crash), mod tasks run only on the main game thread. v1.0.13: the installer turns off UE4SS's stock `BPModLoaderMod` when no blueprint mods (.pak files in `CPPFPS/Content/Paks/LogicMods`) are installed: it fits one crash report, not proven. If you add a blueprint mod later, set `BPModLoaderMod : 1` in `CPPFPS/Binaries/Win64/ue4ss/Mods/mods.txt`. v1.0.14: names of Steam friends no longer get into the log or reports, every connection attempt gets its full time (not proven to be what failed for players), a hint when the host doesn't answer for 45 seconds. Not reproduced yet: ragdolls stretched / flying off, sound gone when a player leaves - press F7 when it happens.

Steam mode: joining by SteamID needs Steam mode on both sides (F4 - IP / STEAM MODE, then restart the game). v1.0.2 says so instead of retrying forever, and no longer cuts a slow Steam connection short. If a Steam join still fails, IP mode with Radmin VPN / ZeroTier works; a UE4SS.log from the joining player helps.

## Error and crash reports
Since v1.0.6 the mod sends an automatic report when it hits an error, when a join doesn't get through within
90 s (or reconnecting gives up), and on the next start after a game crash: the error text, the mod's and the
game's log of that session and the crash dump.
Cut out of the texts and logs: C:\Users\<name>, the second half of IP addresses, SteamIDs and, since
v1.0.14, the player names we know the logs contain (older versions could leave a Steam friend's name in the log). The
crash dump is a small copy of the game's memory and is sent as it is. `send_reports=0`
in `ue4ss\Mods\T2Coop\config.txt` turns it off. The upload is done by `modsentry.dll`.

**F7 - send a bug report** (since v1.0.8): press it the moment something goes wrong. The mod sends this game's
UE4SS.log and game log, and every other player's game (v1.0.8+) sends theirs with the same report number, so both
sides of a desync arrive together. Then say on Nexus what happened and give the number shown on screen.

**Session logs** (since v1.0.8): while you are in a co-op game, the mod also sends the new part of its log and
the game's log every 10 minutes (at most 4 times per game start), cleaned the same way - so problems nobody
writes about still reach the author. `auto_logs=0` in config.txt turns just this off; `send_reports=0` turns off
all reports.

## Experimental: messages in batches
`net_batch=1` in `ue4ss\Mods\T2Coop\config.txt` (default 0, since v1.0.8): the co-op messages queued in 30 ms
for one player go as one network call instead of one call each (40+ a second per player). Might help over a VPN /
high ping. Each player decides for what they send; older versions of the mod keep getting single messages.

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
