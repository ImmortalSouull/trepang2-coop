<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Eine inoffizielle Mod, die **Trepang2** einen **Koop-Modus für bis zu 4 Spieler** hinzufügt: den **Horde-Modus
(Survival)** und die ganze **Story-Kampagne** samt Nebenmissionen. Sie nutzt das eigene Netzwerk der Unreal Engine und
den Mod-Loader [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).

> Die Mod wurde mit KI (Claude) nach dem Entwurf eines Spielers erstellt. Sie steht in keiner Verbindung zu Trepang
> Studios / Team17. Hier werden keine Spieldateien gespeichert oder verbreitet.

**Aktuelle Version: v1.0.47** — Download unter [Releases](../../releases). Hinweise zu jeder Version: [docs/releases](docs/releases).

![Der Host sieht den Partner](screenshots/host_sees_client.png)

## Installation (jeder Spieler)
1. Spiel schließen, das Release-Archiv entpacken und `install.bat` starten (findet Trepang2 über Steam).
   Linux / Steam Deck (Proton): stattdessen `bash install.sh` ausführen und als Steam-Startoption `WINEDLLOVERRIDES="dwmapi=n,b" %command%` setzen (neu, unter Linux noch nicht von mir getestet).
2. Das Spiel einmal starten. Meldet die Mod „restart the game once“, starte es neu.
3. Alle brauchen dieselbe Mod-Version.
- **Deinstallieren:** `uninstall.bat` aus dem Archiv starten. Der UE4SS-Loader bleibt, wenn noch eine andere UE4SS-Mod (z. B. DeadPixel) ihn nutzt.
- **Zusammen mit DeadPixel:** Beide Mods lassen sich in beliebiger Reihenfolge ins selbe Spiel installieren. Sie teilen
  sich ein UE4SS, und jeder Installer fügt nur seine eigenen Einstellungen hinzu. **DeadPixel-Koop** (jeder Spieler
  braucht DeadPixel 1.2.0+ und Trepang2 Co-op 1.0.31+): Die Minecraft-Welt des Hosts wird geteilt, das Minecraft der
  Mitspieler tritt ihr von selbst bei; IP-Modus oder ein VPN, der Host öffnet zusätzlich TCP 25565. Die Netzwerkzeile
  im F4-Menü zeigt Port / Adresse von DeadPixels Minecraft. Steam-Modus: noch nicht.

## Spielen
Alles ist in einem Menü: **F4** (im Hauptmenü oder in einem Level).
- **HOSTEN (HOST)** startet ein Spiel, **JOIN** verbindet mit der Adresse des Hosts (IP; im Steam-Modus SteamID64 oder Freundescode), **RAUS (LEAVE)** verlässt es; NÄCHSTE ARENA wählt die Horde-Arena.
- **Netzwerkmodus:** IP (der Host öffnet **UDP-Port 7777**, oder alle nutzen Porthole / Radmin VPN / ZeroTier) oder
  Steam (keine Portfreigabe: Der Host drückt **EINLADEN (STEAM)** und wählt einen Freund im Steam-Overlay; der Freund
  nimmt an oder klickt im F4-Menü unter „Steam-Freunde, die hosten“ auf den Host). Nach dem Wechsel das Spiel neu starten.
- **ZWEITER SPIELER AN DIESEM PC (SECOND PLAYER ON THIS PC)** (neu in v1.0.47): zu zweit an einem Computer. Gamepad anschließen (Xbox
  oder eines, das Windows als solches erkennt) und diesen Knopf in F4 drücken: Das Spiel öffnet ein zweites Fenster, jeder Spieler bekommt die halbe Bildschirmfläche. Du behältst
  Tastatur und Maus, Spieler zwei hat das Gamepad; er tritt deinem Spiel von selbst bei, und sein Fenster schließt sich mit deinem.
  Nötig sind der IP-Modus und ein PC, der das Spiel zweimal schafft (das zweite Fenster braucht etwa 3 GB Speicher). Der Ton des
  zweiten Fensters ist aus: Beide hören deinen. Spieler zwei hat einen eigenen Speicherordner, eine Kopie von deinem, und ändert
  deinen Fortschritt nicht.
- **GEGNER-GESUNDHEIT (ENEMY HEALTH):** zähere Gegner bei mehr Spielern (+0..200 % pro zusätzlichem Spieler, Standard +50 %).
- **PVP** (neu in v1.0.30, schaltet der Host, standardmäßig aus): Schüsse, Nahkampf, Dropkicks und Granaten der Spieler
  verletzen sich gegenseitig (Kopftreffer zählen). Wer von einem Spieler getötet wird, steht 5 s später mit voller
  Gesundheit wieder auf – ohne Wiederbeleben, ohne Neustart; Kills stehen in der F4-Spielerliste. Aus = gar kein
  Eigenbeschuss. Auch `pvp=1` in config.txt.
- **MATCH** (neu in v1.0.44, schaltet der Host): Wer zuerst 5, 10, 15, 20 oder 30 Kills hat, gewinnt. Alle sehen das Ergebnis, 10 Sekunden lang verletzen sich die Spieler nicht, dann beginnt ein neues Match bei null. Auch `pvp_limit=10` in config.txt. Nach einem PvP-Kill in einer Horde-Arena kommst du fern von deinen Gegnern zurück, nicht direkt vor ihnen.
- **TEAMS** (neu in v1.0.44, 3–4 Spieler, schaltet der Host): ROT sind der Host und der Spieler, den er wählt, BLAU der Rest. Teamkollegen verletzen sich nicht, und die Kills eines Teams zählen zusammen. Auch `pvp_teams=1` in config.txt.
- Menü und Meldungen der Mod folgen der Sprache des Spiels (neu in v1.0.44): Deutsch, Englisch, Russisch, Spanisch, Polnisch, brasilianisches Portugiesisch, vereinfachtes Chinesisch. Andere: `lang=en` in config.txt.
- Gibt es eine neue Version, sagt die Mod es im Hauptmenü und in F4 (neu in v1.0.44). Sie fragt GitHub nur nach der Versionsnummer; `check_updates=0` in config.txt schaltet es ab.
- **AUSSEHEN (LOOK):** wie dich die anderen sehen — dein Safehouse-Outfit oder eines von 300 Gegner-Aussehen aus 30 Fraktionen, mit Vorschau.
- **EXTRAS** (jeder Spieler für sich, aus = Spiel wie gewohnt): Gesundheitsregeneration, mehr Rüstung, automatisches
  Nachfüllen, Nachfüllen bei Kills, Heilung bei Exekutionen, Waffenmods auf aufgehobenen Waffen behalten, Cheats
  merken, Randomizer.
- **F6:** Waffenmods überall; im Safehouse Missionen, Outfit, Kampfsimulator, Cheats; in der Horde der Shop.
- **X:** eine Markierung für alle. **F7:** Fehlerbericht senden (siehe unten).

## Kampagne
Spiel wie gewohnt: Im Safehouse oder in einer Mission drückt der Host **F4 → HOSTEN** (das Level lädt vom letzten
Checkpoint neu), und die Freunde treten bei. Wohin das Spiel des Hosts auch geht (Missionsstart, nächstes Level,
Checkpoint, Neustart), die Freunde folgen. Story-Auslöser, Türen, Terminals, Hebel, Aufzüge und geskriptete Szenen sind
gemeinsam, Zwischensequenzen warten auf alle und laufen bei allen gleichzeitig, Funksprüche und Untertitel hören alle,
Zielmarkierungen sehen alle. Sind alle am Boden — zurück zum letzten Checkpoint. Das Ende funktioniert auch im Koop.

## Was geteilt wird
- Jeder spielt seinen eigenen, vollständigen Charakter; Gegner, Wellen und Geld laufen beim Host.
- Schüsse, Schaden (auch Kopfschüsse) und Gegnertode in beide Richtungen; Gegner greifen jeden Spieler an, die meisten den mit der wenigsten Gesundheit.
- Niedergeschlagen und wiederbeleben statt sterben; am Boden liegst du, kriechst und schießt mit einer Pistole (ohne eigene Pistole gibt es eine vorübergehende), bis ein Partner dich aufhebt.
- Horde-HUD, Shop mit gemeinsamem Geld, Waffen aufheben, Geld für Kills des Partners, Lebensbalken der Bosse.
- Nachladen, Nahkampf, Granaten, Waffenwechsel, Taschenlampen (T), Zeitlupe (Q) und Unsichtbarkeit (E).
- Menschliche Schilde (Gegner packen, halten, werfen), Feuer der Partner verbrennt die echten Gegner.
- Freischaltungen (Missionen, HVTs, Waffenanpassungen, Dual Wield) zählen für jeden Spieler.
- Von der Karte gefallen oder festgesteckt? Du kommst zurück zum Host (oder F4 → ZUM HOST).

## Bekannte Probleme
- Noch nicht geprüft: geskriptete Bossszenen von Anfang bis Ende im Koop und Steam-Beitritte zwischen zwei echten
  Konten in allen Varianten. Gemeldet, aber nicht nachgestellt: gedehnte Körper und verschwundener Ton, wenn ein Spieler
  geht — drück F7, wenn es passiert.
- Klappt der Steam-Beitritt nicht, funktioniert der IP-Modus mit Radmin VPN / ZeroTier.
- Das Spiel stürzt direkt beim Start ab, nachdem ein anderer Mod installiert wurde: Im Ordner `CPPFPS\Binaries\Win64`
  liegt vielleicht derselbe DLL-Loader unter zwei Namen (z. B. `version.dll` und `winmm.dll`). Der Installer warnt
  davor (ab v1.0.32); behalte den, den der andere Mod verlangt, und benenne den zweiten in `.off` um.
- Das Spiel stürzt beim Start ab oder läuft ohne Koop (kein F4-Menü): Vielleicht fehlt die Microsoft-Visual-C++-Laufzeit (x64) - installiere https://aka.ms/vs/17/release/vc_redist.x64.exe - oder ein Virenscanner hat `ue4ss\UE4SS.dll` entfernt (aus der Quarantäne holen oder den Spielordner als Ausnahme eintragen). Der Installer warnt bei beidem (ab v1.0.33).
- Details zu jeder Version: [docs/releases](docs/releases).

## Fehler- und Absturzberichte
Die Mod sendet selbst einen Bericht bei eigenen Fehlern, wenn ein Beitritt nicht innerhalb von 90 s klappt, und beim
nächsten Start nach einem Spielabsturz (Fehlertext, Aufrufstapel, Log der Mod und Fehlerzeilen des Spiels). Während des
Koops sendet sie außerdem alle 10 Minuten den neuen Teil ihres Logs (höchstens 4-mal pro Start). Nichts Persönliches
wird gesendet: Namen (Windows, PC, Steam, Spieler), IP-Adressen, SteamIDs und Ordnerpfade werden vorher entfernt, und es
wird kein Speicherabbild gesendet. Eine zufällige Installationsnummer unterscheidet Berichte verschiedener PCs. **F7**
sendet einen Bericht von allen Spielern gleichzeitig, mit derselben Nummer. Abschalten in
`ue4ss\Mods\T2Coop\config.txt`: `send_reports=0` (alles) oder `auto_logs=0` (nur die Sitzungs-Logs).

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327) veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (nenne die Mod, ihren Autor ImmortalSouull und die Seite, von der du sie geladen hast, mit Link) und sie zu Nexus Collections hinzufügen. Neu-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
