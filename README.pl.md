<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Nieoficjalny mod, który dodaje do **Trepang2** **tryb kooperacji dla maksymalnie 4 graczy**: tryb **Horda (Survival)**
i całą **kampanię fabularną** razem z misjami pobocznymi. Działa na wbudowanej sieci Unreal Engine i programie do
ładowania modów [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).

> Mod powstał z pomocą AI (Claude) według pomysłu gracza. Nie jest powiązany z Trepang Studios / Team17. Pliki gry nie
> są tu przechowywane ani rozpowszechniane.

**Aktualna wersja: v1.0.47** — do pobrania w sekcji [Releases](../../releases). Opis każdej wersji: [docs/releases](docs/releases).

![Host widzi partnera](screenshots/host_sees_client.png)

## Instalacja (każdy gracz)
1. Zamknij grę, rozpakuj archiwum i uruchom `install.bat` (sam znajdzie Trepang2 przez Steam).
   Linux / Steam Deck (Proton): zamiast tego uruchom `bash install.sh` i ustaw w opcjach uruchamiania Steam `WINEDLLOVERRIDES="dwmapi=n,b" %command%` (nowe, jeszcze nie testowane przeze mnie na Linuksie).
2. Uruchom grę raz. Jeśli mod napisze „restart the game once”, uruchom ją ponownie.
3. Wszyscy muszą mieć tę samą wersję moda.
- **Odinstalowanie:** uruchom `uninstall.bat` z archiwum. Loader UE4SS zostaje, jeśli korzysta z niego jeszcze inny mod na UE4SS (np. DeadPixel).
- **Razem z DeadPixel:** oba mody można zainstalować w tej samej grze w dowolnej kolejności. Korzystają z jednego
  UE4SS, a każdy instalator dodaje tylko własne ustawienia. **Kooperacja w DeadPixel** (każdy gracz potrzebuje
  DeadPixel 1.2.0+ i Trepang2 Co-op 1.0.31+): świat Minecrafta hosta jest wspólny, Minecraft partnerów sam do niego
  dołącza; tryb IP lub VPN, host otwiera też TCP 25565. Linia sieci w menu F4 pokazuje port / adres Minecrafta dla
  DeadPixel. Tryb Steam: jeszcze nie.

## Jak grać
Wszystko jest w jednym menu: **F4** (w menu głównym albo na poziomie).
- **STWÓRZ GRĘ (HOST)** uruchamia twoją grę, **DOŁĄCZ (JOIN)** łączy z adresem hosta (IP; w trybie Steam SteamID64 lub kod znajomego), **WYJDŹ (LEAVE)** wychodzi; INNA ARENA wybiera arenę Hordy.
- **Tryb sieci:** IP (host otwiera **port UDP 7777** albo wszyscy używają Porthole / Radmin VPN / ZeroTier) lub Steam
  (bez przekierowania portów: host klika **ZAPROŚ (STEAM)** i wybiera znajomego w nakładce Steam; znajomy przyjmuje
  zaproszenie albo klika hosta na liście „Znajomi ze Steam z otwartą grą” w menu F4). Zmiana trybu wymaga restartu gry.
- **DRUGI GRACZ NA TYM PC (SECOND PLAYER ON THIS PC)** (nowość w v1.0.47): dwóch graczy przy jednym komputerze. Podłącz pada (Xbox albo takiego,
  którego Windows widzi jako Xbox) i naciśnij ten przycisk w F4: gra otworzy drugie okno i każdy gracz dostanie połowę ekranu. Ty masz klawiaturę i mysz, drugi gracz pada; sam
  dołącza do twojej gry, a jego okno zamyka się razem z twoim. Wymaga trybu IP i komputera, który udźwignie grę dwa razy (drugie okno
  zajmuje około 3 GB pamięci). Dźwięk drugiego okna jest wyłączony: obaj słyszycie twój. Drugi gracz ma
  własny folder zapisów, kopię twojego, więc nie zmienia twoich postępów.
- **ZDROWIE WROGÓW (ENEMY HEALTH):** twardsi wrogowie przy większej liczbie graczy (+0..200% za każdego dodatkowego, domyślnie +50%).
- **PVP** (nowość w v1.0.30, włącza host, domyślnie wyłączone): strzały, ciosy, kopnięcia z wyskoku i granaty graczy
  ranią się nawzajem (strzały w głowę się liczą). Gracz zabity przez innego gracza po 5 s wstaje z pełnym zdrowiem —
  bez podnoszenia i bez restartu; zabójstwa widać na liście graczy F4. Wyłączone = żadnego ognia w swoich. Także `pvp=1` w config.txt.
- **MECZ (MATCH)** (nowość w v1.0.44, włącza host): wygrywa ten, kto pierwszy zdobędzie 5, 10, 15, 20 lub 30 zabójstw. Wynik widzą wszyscy, przez 10 sekund gracze nie ranią się nawzajem, potem zaczyna się nowy mecz od zera. To samo: `pvp_limit=10` w config.txt. Po śmierci w PvP na arenie Hordy wracasz z dala od przeciwników, a nie tuż przed nimi.
- **DRUŻYNY (TEAMS)** (nowość w v1.0.44, 3–4 graczy, włącza host): CZERWONI to host i wybrany przez niego gracz, NIEBIESCY to reszta. Gracze z jednej drużyny nie ranią się nawzajem, a zabójstwa drużyny liczą się razem. To samo: `pvp_teams=1` w config.txt.
- Menu i komunikaty moda są w języku gry (nowość w v1.0.44): polski, angielski, rosyjski, niemiecki, hiszpański, portugalski (Brazylia), chiński uproszczony. Inny: `lang=en` w config.txt.
- Gdy jest nowa wersja, mod powie o tym w menu głównym i w F4 (nowość w v1.0.44). Pyta GitHuba tylko o numer wersji; `check_updates=0` w config.txt to wyłącza.
- **WYGLĄD (LOOK):** jak widzą cię inni — strój z kryjówki albo dowolny z 300 wyglądów wrogów z 30 frakcji, z podglądem.
- **DODATKI (EXTRAS)** (każdy gracz ma własne, „wył.” = gra bez zmian): regeneracja zdrowia, więcej pancerza, automatyczne
  uzupełnianie, uzupełnianie za zabójstwo, leczenie za egzekucję, zachowanie modyfikacji na podniesionej broni,
  zapamiętywanie kodów, randomizer.
- **F6:** modyfikacje broni w dowolnym miejscu; w kryjówce misje, strój, symulator walki, kody; w Hordzie sklep.
- **X:** znacznik dla wszystkich. **F7:** wyślij raport o błędzie (patrz niżej).

## Kampania
Graj jak zwykle: w kryjówce albo w misji host wciska **F4 → STWÓRZ GRĘ** (poziom wczytuje się od ostatniego punktu
kontrolnego), a znajomi dołączają. Gdziekolwiek pójdzie gra hosta (start misji, kolejny poziom, punkt kontrolny,
restart), znajomi idą za nim. Wyzwalacze fabularne, drzwi, terminale, dźwignie, windy i sceny skryptowe są wspólne,
przerywniki czekają na wszystkich i grają u wszystkich naraz, radio i napisy słyszy każdy, znaczniki celów widzi każdy.
Gdy wszyscy padną — powrót do ostatniego punktu kontrolnego. Zakończenie też działa w kooperacji.

## Co jest wspólne
- Każdy gra własną, pełną postacią; wrogowie, fale i pieniądze działają u hosta.
- Strzały, obrażenia (także w głowę) i śmierci wrogów w obie strony; wrogowie atakują każdego gracza, najwięcej z nich tego z najmniejszym zdrowiem.
- Powalenie i podnoszenie zamiast śmierci; leżąc, czołgasz się i strzelasz z pistoletu (tymczasowego, jeśli nie masz własnego), aż partner cię podniesie.
- HUD Hordy, sklep ze wspólnymi pieniędzmi, podnoszenie broni, pieniądze za zabójstwa partnera, paski zdrowia bossów.
- Przeładowania, ciosy, granaty, zmiana broni, latarki (T), spowolnienie (Q) i niewidzialność (E).
- Żywe tarcze (chwyć, trzymaj, rzuć wroga), ogień partnerów podpala prawdziwych wrogów.
- Odblokowania (misje, cele specjalne, modyfikacje broni, dwie bronie) liczą się każdemu graczowi.
- Spadłeś z mapy albo utknąłeś? Wrócisz do hosta (albo F4 → DO HOSTA).

## Znane problemy
- Jeszcze nie sprawdzone: sceny skryptowe bossów od początku do końca w kooperacji oraz dołączanie przez Steam między
  dwoma prawdziwymi kontami we wszystkich wariantach. Zgłaszano rozciągnięte ciała i znikający dźwięk po wyjściu gracza,
  ale nie udało się tego powtórzyć — wciśnij F7, gdy to się stanie.
- Jeśli dołączanie przez Steam nie działa, działa tryb IP z Radmin VPN / ZeroTier.
- Gra zamyka się zaraz po uruchomieniu po instalacji innego moda: w folderze `CPPFPS\Binaries\Win64` ten sam loader
  DLL może leżeć pod dwiema nazwami (np. `version.dll` i `winmm.dll`). Instalator o tym ostrzega (od v1.0.32);
  zostaw ten, którego wymaga drugi mod, a drugi przemianuj na `.off`.
- Gra zamyka się przy starcie albo działa bez co-opa (brak menu F4): może brakować środowiska Microsoft Visual C++ (x64) - zainstaluj https://aka.ms/vs/17/release/vc_redist.x64.exe - albo antywirus usunął `ue4ss\UE4SS.dll` (przywróć go z kwarantanny lub dodaj wyjątek dla folderu gry). Instalator ostrzega o obu przypadkach (od v1.0.33).
- Szczegóły każdej wersji: [docs/releases](docs/releases).

## Raporty o błędach i awariach
Mod sam wysyła raport o swoich błędach, gdy połączenie nie uda się w 90 s, oraz przy kolejnym uruchomieniu po awarii gry
(treść błędu, stos wywołań, dziennik moda i linie błędów gry). Podczas kooperacji wysyła też nową część dziennika co 10
minut (najwyżej 4 razy na uruchomienie). Nic osobistego nie jest wysyłane: nazwy (Windows, PC, Steam, graczy), adresy
IP, SteamID i ścieżki folderów są wcześniej usuwane, a zrzut pamięci nie jest wysyłany. Raporty z różnych PC odróżnia
losowy numer instalacji. **F7** wysyła raport od wszystkich graczy naraz, z tym samym numerem. Wyłączenie w
`ue4ss\Mods\T2Coop\config.txt`: `send_reports=0` (wszystko) albo `auto_logs=0` (tylko dzienniki sesji).

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Jest publikowany wyłącznie tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327). Możesz w niego grać, pokazywać go w filmach i na streamach (podaj nazwę moda, autora ImmortalSouull i stronę, z której go pobrano, z linkiem) oraz dodawać go do Nexus Collections. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); elementy zewnętrzne: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
