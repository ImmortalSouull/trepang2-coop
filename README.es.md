<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Un mod no oficial que añade a **Trepang2** un **modo cooperativo para hasta 4 jugadores**: el modo **Horda (Survival)**
y toda la **campaña**, con las misiones secundarias. Usa la red propia de Unreal Engine y el cargador de mods
[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).

> El mod se hizo con IA (Claude) según el diseño de un jugador. No está afiliado a Trepang Studios / Team17. Aquí no se
> guardan ni se distribuyen archivos del juego.

**Versión actual: v1.0.47** — descárgala en [Releases](../../releases). Notas de cada versión: [docs/releases](docs/releases).

![El anfitrión ve al compañero](screenshots/host_sees_client.png)

## Instalación (cada jugador)
1. Cierra el juego, descomprime el archivo de la versión y ejecuta `install.bat` (encuentra Trepang2 a través de Steam).
   Linux / Steam Deck (Proton): ejecuta `bash install.sh` en su lugar y pon `WINEDLLOVERRIDES="dwmapi=n,b" %command%` en las opciones de lanzamiento de Steam (nuevo, aún no probado por mí en Linux).
2. Inicia el juego una vez. Si el mod dice «restart the game once», reinícialo.
3. Todos necesitan la misma versión del mod.
- **Desinstalar:** ejecuta `uninstall.bat` del archivo. El cargador UE4SS se queda si otro mod de UE4SS (p. ej., DeadPixel) todavía lo usa.
- **Con DeadPixel:** los dos mods se pueden instalar en el mismo juego en cualquier orden. Comparten un mismo UE4SS y
  cada instalador solo añade sus propios ajustes. **Cooperativo de DeadPixel** (cada jugador necesita DeadPixel 1.2.0+
  y Trepang2 Co-op 1.0.31+): el mundo de Minecraft del anfitrión es compartido y el Minecraft de los compañeros se une
  solo; modo IP o una VPN, y el anfitrión abre además TCP 25565. La línea de red del menú F4 muestra el puerto / la
  dirección del Minecraft de DeadPixel. Modo Steam: todavía no.

## Cómo jugar
Todo está en un menú: **F4** (en el menú principal o en un nivel).
- **CREAR PARTIDA (HOST)** inicia tu partida, **UNIRSE (JOIN)** se conecta a la dirección del anfitrión (IP; en modo Steam, SteamID64 o código de amigo), **SALIR (LEAVE)** sale; OTRA ARENA elige la arena de Horda.
- **Modo de red:** IP (el anfitrión abre el **puerto UDP 7777**, o todos usan Porthole / Radmin VPN / ZeroTier) o Steam
  (sin abrir puertos: el anfitrión pulsa **INVITAR (STEAM)** y elige a un amigo en la interfaz de Steam; el amigo acepta
  o hace clic en el anfitrión en «Amigos de Steam con partida» del menú F4). Cambiar el modo requiere reiniciar el juego.
- **SEGUNDO JUGADOR EN ESTE PC (SECOND PLAYER ON THIS PC)** (nuevo en v1.0.47): dos jugadores en un mismo ordenador. Conecta un mando (de Xbox, o
  uno que Windows reconozca como tal) y pulsa este botón en F4: el juego abre una segunda ventana y cada jugador tiene media pantalla. Tú sigues con teclado y ratón, el
  segundo jugador usa el mando; entra solo en tu partida y su ventana se cierra con la tuya. Hacen falta el modo IP y un PC capaz de
  mover el juego dos veces (la segunda ventana ocupa unos 3 GB de memoria). El sonido de la segunda ventana está apagado: los dos oís el tuyo.
  El segundo jugador tiene su propia carpeta de guardado, una copia de la tuya, así que no cambia tu progreso.
- **VIDA DE LOS ENEMIGOS (ENEMY HEALTH):** enemigos más duros con más jugadores (+0..200 % por jugador extra, +50 % por defecto).
- **PVP** (nuevo en v1.0.30, lo activa el anfitrión, desactivado por defecto): los disparos, golpes, patadas voladoras
  y granadas de los jugadores se hieren entre sí (los disparos a la cabeza cuentan). Quien muere a manos de otro jugador
  vuelve a estar de pie con la salud completa 5 s después, sin reanimar ni reiniciar; las bajas aparecen en la lista
  de jugadores de F4. Desactivado = nada de fuego amigo. También `pvp=1` en config.txt.
- **PARTIDA (MATCH)** (nuevo en v1.0.44, lo activa el anfitrión): gana quien llegue primero a 5, 10, 15, 20 o 30 bajas. Todos ven el resultado, durante 10 segundos los jugadores no se hieren entre sí y luego empieza una partida nueva desde cero. También `pvp_limit=10` en config.txt. Tras una muerte PvP en una arena de Horda vuelves lejos de tus rivales, no delante de ellos.
- **EQUIPOS (TEAMS)** (nuevo en v1.0.44, 3-4 jugadores, lo activa el anfitrión): ROJO son el anfitrión y el jugador que elija, AZUL el resto. Los compañeros no se hieren entre sí y las bajas de un equipo se suman. También `pvp_teams=1` en config.txt.
- El menú y los mensajes del mod siguen el idioma del juego (nuevo en v1.0.44): español, inglés, ruso, alemán, polaco, portugués de Brasil, chino simplificado. Otro: `lang=en` en config.txt.
- Si hay una versión nueva, el mod lo dice en el menú principal y en F4 (nuevo en v1.0.44). Solo pregunta a GitHub el número de versión; `check_updates=0` en config.txt lo desactiva.
- **ASPECTO (LOOK):** cómo te ven los demás — tu ropa del refugio o cualquiera de 300 aspectos de enemigos en 30 facciones, con vista previa.
- **EXTRAS** (cada jugador los suyos, desactivado = el juego tal cual): regeneración de salud, más armadura, recarga
  automática, recarga al matar, curación por ejecución, conservar las modificaciones en armas recogidas, recordar los
  trucos, aleatorizador.
- **F6:** modificaciones de armas en cualquier lugar; en el refugio misiones, ropa, simulador de combate y trucos; en Horda la tienda.
- **X:** un marcador para todos. **F7:** enviar un informe de errores (ver abajo).

## Campaña
Juega como siempre: en el refugio o en una misión el anfitrión pulsa **F4 → CREAR PARTIDA** (el nivel se recarga desde el último
punto de control) y los amigos se unen. Vaya adonde vaya la partida del anfitrión (inicio de misión, siguiente nivel,
punto de control, reinicio), los amigos lo siguen. Los disparadores de la historia, puertas, terminales, palancas,
ascensores y escenas guionizadas son compartidos, las cinemáticas esperan a todos y se ven a la vez, la radio y los
subtítulos los oyen todos, y todos ven los marcadores de objetivos. Si caen todos, se vuelve al último punto de control.
El final también funciona en cooperativo.

## Qué se comparte
- Cada uno juega con su propio personaje completo; enemigos, oleadas y dinero funcionan en el anfitrión.
- Disparos, daño (también a la cabeza) y muertes de enemigos en ambos sentidos; los enemigos atacan a todos, y más al que tiene menos vida.
- Derribado y reanimación en lugar de muerte; en el suelo te arrastras y disparas una pistola (una temporal si no llevas ninguna) hasta que un compañero te levanta.
- HUD de Horda, tienda con dinero compartido, recoger armas, dinero por las bajas del compañero, barras de vida de los jefes.
- Recargas, golpes cuerpo a cuerpo, granadas, cambio de arma, linternas (T), cámara lenta (Q) e invisibilidad (E).
- Escudos humanos (agarrar, sujetar, lanzar a un enemigo); el fuego de los compañeros quema a los enemigos reales.
- Los desbloqueos (misiones, objetivos de alto valor, personalización de armas, doble arma) cuentan para cada jugador.
- ¿Caíste del mapa o te atascaste? Vuelves con el anfitrión (o F4 → IR AL HOST).

## Problemas conocidos
- Aún sin comprobar: las escenas guionizadas de los jefes de principio a fin en cooperativo y unirse por Steam entre dos
  cuentas reales en todos los casos. Se han informado cuerpos estirados y sonido que desaparece cuando sale un jugador,
  pero no se ha podido repetir — pulsa F7 cuando ocurra.
- Si no puedes unirte por Steam, el modo IP con Radmin VPN / ZeroTier funciona.
- El juego se cierra nada más arrancar tras instalar otro mod: puede que en la carpeta `CPPFPS\Binaries\Win64` esté
  el mismo cargador DLL con dos nombres (p. ej. `version.dll` y `winmm.dll`). El instalador lo avisa (desde v1.0.32);
  deja el que pide el otro mod y renombra el segundo a `.off`.
- El juego se cierra al arrancar o funciona sin el cooperativo (sin menú F4): puede faltar el runtime de Microsoft Visual C++ (x64) - instala https://aka.ms/vs/17/release/vc_redist.x64.exe - o un antivirus borró `ue4ss\UE4SS.dll` (recupéralo de la cuarentena o añade una excepción para la carpeta del juego). El instalador avisa de ambos casos (desde v1.0.33).
- Detalles de cada versión: [docs/releases](docs/releases).

## Informes de errores y cierres
El mod envía un informe por sí mismo cuando tiene un error, cuando una conexión no se logra en 90 s y en el siguiente
inicio tras un cierre del juego (texto del error, pila de llamadas, registro del mod y líneas de error del juego).
Durante el cooperativo también envía la parte nueva de su registro cada 10 minutos (como mucho 4 veces por inicio). No
se envía nada personal: antes se quitan los nombres (Windows, PC, Steam, jugadores), las direcciones IP, los SteamID y
las rutas de carpetas, y no se envía ningún volcado de memoria. Un número de instalación aleatorio distingue los
informes de distintos PC. **F7** envía un informe de todos los jugadores a la vez, con el mismo número. Para
desactivarlo, en `ue4ss\Mods\T2Coop\config.txt`: `send_reports=0` (todo) o `auto_logs=0` (solo los registros de sesión).

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de donde lo descargaste, con enlace) y añadirlo a Nexus Collections. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Condiciones completas: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
