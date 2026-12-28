<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

An unofficial mod that adds **co-op for up to 4 players** to **Trepang2**: the **Horde (Survival)** mode and the whole
**story campaign**, side missions included. Built on Unreal Engine's own networking and the
[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) mod loader.

> The mod was made with AI (Claude) to the player's design. It is not affiliated with Trepang Studios / Team17.
> No game files are stored or distributed here.

**Current version: v1.0.47** — download it from [Releases](../../releases). Notes for every version: [docs/releases](docs/releases).

![Host sees the partner](screenshots/host_sees_client.png)

## Install (every player)
1. Close the game, unpack the release zip and run `install.bat` (it finds Trepang2 through Steam).
   Linux / Steam Deck (Proton): run `bash install.sh` instead and set the Steam launch options to `WINEDLLOVERRIDES="dwmapi=n,b" %command%` (new, not tested on Linux by me yet).
2. Start the game once. If the mod says "restart the game once", restart it.
3. Everybody needs the same mod version.
- **Uninstall:** run `uninstall.bat` from the zip. The UE4SS loader stays if another UE4SS mod (e.g. DeadPixel) still uses it.
- **With DeadPixel:** both mods can be installed into the same game in either order. They share one UE4SS, and each
  installer only adds its own settings. **DeadPixel co-op** (DeadPixel 1.2.0+ and Trepang2 Co-op 1.0.31+ for every
  player): the host's Minecraft world is shared, partners' Minecraft joins it by itself; IP mode or a VPN, the host
  also opens TCP 25565. The F4 menu's network line shows DeadPixel's Minecraft port / address. Steam mode: not yet.

## Play
Everything is in one menu: **F4** (in the main menu or in a level).
- **HOST** starts a game, **JOIN** connects to the host's address (IP; in Steam mode SteamID64 or friend code), **LEAVE** quits; NEXT ARENA picks the Horde arena.
- **Network mode:** IP (the host opens **UDP port 7777**, or everyone uses Porthole / Radmin VPN / ZeroTier) or
  Steam (no port forwarding: the host presses **INVITE (STEAM)** and picks a friend in the Steam overlay; the friend
  accepts, or clicks the host under "Steam friends hosting" in the F4 menu). Switching the mode needs a game restart.
- **SECOND PLAYER ON THIS PC** (new in v1.0.47): two players on one computer. Connect a gamepad (Xbox, or one that Windows sees
  as that) and press this button in F4: the game opens a second window and each player gets half of the screen. You keep keyboard and mouse, player two has the gamepad; they join your
  game by themselves, and their window closes with yours. It needs IP mode and a PC that can run the game twice (the second window takes
  about 3 GB of memory). The second player's sound is off: both hear yours. Player two
  has their own save folder, a copy of yours, so nothing they do changes your progress.
- **ENEMY HEALTH:** tougher enemies for more players (+0..200% per extra player, default +50%).
- **PVP** (new in v1.0.30, the host's switch, off by default): players' shots, melee, dropkicks and grenades hurt
  each other (headshots count). A player killed by another is back on their feet with full health 5 s later - no
  revive, no restart; kills show in the F4 player list. Off = no friendly fire at all. Also `pvp=1` in config.txt.
- **MATCH** (new in v1.0.44, the host's switch): the first player with 5, 10, 15, 20 or 30 kills wins, everyone sees the
  result, and after 10 seconds without PvP damage a new match starts from zero. Also `pvp_limit=10` in config.txt. After a PvP kill in a Horde arena you come back away from your opponents, not in front of them.
- **TEAMS** (new in v1.0.44, 3-4 players, the host's switch): RED is the host and the player they pick, BLUE the rest. Teammates can't hurt each other, and a team's kills count together. Also `pvp_teams=1` in config.txt.
- The mod's menu and messages follow the game's language (new in v1.0.44): English, Russian, German, Spanish, Polish, Brazilian Portuguese, Simplified Chinese. Another one: `lang=en` in config.txt.
- When a newer version is out, the mod says so in the main menu and in F4 (new in v1.0.44). It only asks GitHub for the version number; `check_updates=0` in config.txt turns it off.
- **LOOK:** how the others see you — your safehouse outfit or any of 300 enemy looks in 30 factions, with a preview.
- **EXTRAS** (each player's own, off = the game as it is): health regen, more armour, auto resupply, resupply on kill,
  heal on execution, keep weapon mods on picked-up guns, remember cheats, randomizer.
- **F6:** weapon mods anywhere; in the safehouse missions, outfit, combat simulator, cheats; in Horde the shop.
- **X:** a ping marker for everyone. **F7:** send a bug report (see below).

## Campaign
Play it as usual: in the safehouse or in a mission the host presses **F4 → HOST** (the level reloads from the last
checkpoint) and friends join. Wherever the host's game goes (mission start, next level, checkpoint, restart),
friends follow. Story triggers, doors, terminals, levers, elevators and scripted scenes are shared, cutscenes wait
for every player and play for all at once, radio lines and subtitles are heard by everybody, objective markers show
for everyone. Everybody down = back to the last checkpoint. The ending works in co-op too.

## What is shared
- Each player plays their own full character; enemies, waves and money run on the host.
- Shots, damage (headshots too) and enemy deaths both ways; enemies attack every player, more of them go for the one with the least health.
- Down and revive instead of death; while down you lie on the floor, crawl and shoot a pistol (a temporary one if you carry none) until a partner revives you.
- Horde HUD, shop with shared money, weapon pick-ups, partner kills earn money, boss health bars.
- Reloads, melee strikes, grenades, weapon switches, flashlights (T), slow motion (Q) and invisibility (E).
- Human shields (grab, hold, throw an enemy), fire from partners burns the real enemies.
- Unlocks (missions, HVTs, weapon customizations, dual wield) count for every player.
- Fell off the map or stuck? You're brought back to the host (or F4 → TO THE HOST).

## Known issues
- Not yet seen: boss fights' scripted scenes played start to finish in co-op, and Steam joins between two real
  accounts in every setup. Ragdolls stretching or sound going away when a player leaves were reported but not
  reproduced — press F7 when it happens.
- If a Steam join keeps failing, IP mode with Radmin VPN / ZeroTier works.
- The game crashes right at start after another mod was added: the same DLL loader may sit in the game's
  `CPPFPS\Binaries\Win64` folder under two names (e.g. `version.dll` and `winmm.dll`). The installer warns about it
  (v1.0.32+); keep the one the other mod asks for and rename the second to `.off`.
- The game crashes on start or runs without the co-op (no F4 menu): the Microsoft Visual C++ runtime (x64) may be missing - install https://aka.ms/vs/17/release/vc_redist.x64.exe - or an antivirus removed `ue4ss\UE4SS.dll` (restore it from the quarantine or add an exception for the game folder). The installer warns about both (v1.0.33+).
- Details for every version: [docs/releases](docs/releases).

## Error and crash reports
The mod sends a report on its own errors, when a join doesn't get through within 90 s, and on the next start after a
game crash (error text, the call stack, the mod's own log and the game's error lines). While you play co-op it also
sends the new part of its log every 10 minutes (at most 4 times per start). Nothing personal is sent: names (Windows,
PC, Steam, players), IP addresses, SteamIDs and folder paths are removed first, and no memory dump is sent. A random
install number tells reports of different PCs apart. **F7** sends a bug report from every player at once, with the same
number. Turn it off in `ue4ss\Mods\T2Coop\config.txt`: `send_reports=0` (everything) or `auto_logs=0` (only the session
logs).

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
