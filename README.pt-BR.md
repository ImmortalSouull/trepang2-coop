<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

Um mod não oficial que adiciona ao **Trepang2** um **modo cooperativo para até 4 jogadores**: o modo **Horda (Survival)**
e toda a **campanha**, com as missões secundárias. Usa a rede própria da Unreal Engine e o carregador de mods
[UE4SS](https://github.com/UE4SS-RE/RE-UE4SS).

> O mod foi feito com IA (Claude) a partir do projeto de um jogador. Ele não tem ligação com a Trepang Studios / Team17.
> Nenhum arquivo do jogo é guardado ou distribuído aqui.

**Versão atual: v1.0.47** — baixe em [Releases](../../releases). Notas de cada versão: [docs/releases](docs/releases).

![O anfitrião vê o parceiro](screenshots/host_sees_client.png)

## Instalação (cada jogador)
1. Feche o jogo, descompacte o arquivo da versão e execute `install.bat` (ele encontra o Trepang2 pela Steam).
   Linux / Steam Deck (Proton): execute `bash install.sh` no lugar e coloque `WINEDLLOVERRIDES="dwmapi=n,b" %command%` nas opções de inicialização da Steam (novo, ainda não testado por mim no Linux).
2. Inicie o jogo uma vez. Se o mod disser "restart the game once", reinicie.
3. Todos precisam da mesma versão do mod.
- **Desinstalar:** execute `uninstall.bat` do arquivo. O carregador UE4SS fica se outro mod de UE4SS (por exemplo, DeadPixel) ainda o usa.
- **Com o DeadPixel:** os dois mods podem ser instalados no mesmo jogo em qualquer ordem. Eles compartilham um único
  UE4SS, e cada instalador só adiciona as próprias configurações. **Co-op do DeadPixel** (cada jogador precisa do
  DeadPixel 1.2.0+ e do Trepang2 Co-op 1.0.31+): o mundo do Minecraft do anfitrião é compartilhado e o Minecraft dos
  parceiros entra nele sozinho; modo IP ou uma VPN, e o anfitrião também abre a TCP 25565. A linha de rede do menu F4
  mostra a porta / o endereço do Minecraft do DeadPixel. Modo Steam: ainda não.

## Como jogar
Tudo fica em um menu: **F4** (no menu principal ou em uma fase).
- **CRIAR JOGO (HOST)** cria uma partida, **ENTRAR (JOIN)** conecta ao endereço do anfitrião (IP; no modo Steam, SteamID64 ou código de amigo), **SAIR (LEAVE)** sai; OUTRA ARENA escolhe a arena da Horda.
- **Modo de rede:** IP (o anfitrião abre a **porta UDP 7777**, ou todos usam Porthole / Radmin VPN / ZeroTier) ou Steam
  (sem abrir portas: o anfitrião aperta **CONVIDAR (STEAM)** e escolhe um amigo na sobreposição da Steam; o amigo aceita ou
  clica no anfitrião em "Amigos do Steam com jogo aberto" no menu F4). Trocar o modo exige reiniciar o jogo.
- **SEGUNDO JOGADOR NESTE PC (SECOND PLAYER ON THIS PC)** (novo na v1.0.47): dois jogadores no mesmo computador. Conecte um controle (de Xbox, ou
  um que o Windows reconheça como tal) e aperte este botão no F4: o jogo abre uma segunda janela e cada jogador fica com metade da tela. Você continua com teclado e mouse, o
  segundo jogador usa o controle; ele entra sozinho no seu jogo e a janela dele fecha junto com a sua. Precisa do modo IP e de um PC que
  aguente o jogo duas vezes (a segunda janela ocupa cerca de 3 GB de memória). O som da segunda janela fica desligado: os dois ouvem o seu.
  O segundo jogador tem a própria pasta de saves, uma cópia da sua, então não muda o seu progresso.
- **VIDA DOS INIMIGOS (ENEMY HEALTH):** inimigos mais resistentes com mais jogadores (+0..200% por jogador extra, padrão +50%).
- **PVP** (novo na v1.0.30, o anfitrião liga, desligado por padrão): tiros, golpes, voadoras e granadas dos jogadores
  ferem uns aos outros (tiros na cabeça contam). Quem é morto por outro jogador volta de pé com a vida cheia 5 s depois,
  sem reviver e sem reiniciar; as mortes aparecem na lista de jogadores do F4. Desligado = nada de fogo amigo. Também `pvp=1` no config.txt.
- **PARTIDA (MATCH)** (novo na v1.0.44, o anfitrião liga): vence quem chegar primeiro a 5, 10, 15, 20 ou 30 abates. Todos veem o resultado, por 10 segundos os jogadores não se ferem e depois começa uma nova partida do zero. Também `pvp_limit=10` no config.txt. Depois de uma morte PvP numa arena de Horda você volta longe dos adversários, não na frente deles.
- **EQUIPES (TEAMS)** (novo na v1.0.44, 3-4 jogadores, o anfitrião liga): VERMELHO são o anfitrião e o jogador que ele escolher, AZUL o resto. Companheiros não se ferem e os abates da equipe são somados. Também `pvp_teams=1` no config.txt.
- O menu e as mensagens do mod seguem o idioma do jogo (novo na v1.0.44): português do Brasil, inglês, russo, alemão, espanhol, polonês, chinês simplificado. Outro: `lang=en` no config.txt.
- Quando sai uma versão nova, o mod avisa no menu principal e no F4 (novo na v1.0.44). Ele só pergunta ao GitHub o número da versão; `check_updates=0` no config.txt desliga isso.
- **VISUAL (LOOK):** como os outros te veem — sua roupa do esconderijo ou qualquer um de 300 visuais de inimigos em 30 facções, com prévia.
- **EXTRAS** (cada jogador tem os seus, desligado = o jogo como é): regeneração de vida, mais armadura, reabastecimento
  automático, reabastecimento por abate, cura por execução, manter as modificações em armas pegas, lembrar trapaças,
  randomizador.
- **F6:** modificações de armas em qualquer lugar; no esconderijo missões, roupa, simulador de combate e trapaças; na Horda a loja.
- **X:** um marcador para todos. **F7:** enviar um relatório de erro (veja abaixo).

## Campanha
Jogue como sempre: no esconderijo ou em uma missão o anfitrião aperta **F4 → CRIAR JOGO** (a fase recarrega do último
checkpoint) e os amigos entram. Para onde a partida do anfitrião for (início de missão, próxima fase, checkpoint,
reinício), os amigos seguem. Gatilhos da história, portas, terminais, alavancas, elevadores e cenas roteirizadas são
compartilhados, as cinemáticas esperam todos e passam para todos ao mesmo tempo, o rádio e as legendas são ouvidos por
todos e todos veem os marcadores de objetivo. Se todos caírem, volta-se ao último checkpoint. O final também funciona
no cooperativo.

## O que é compartilhado
- Cada um joga com o próprio personagem completo; inimigos, ondas e dinheiro rodam no anfitrião.
- Tiros, dano (inclusive na cabeça) e mortes de inimigos nos dois sentidos; os inimigos atacam todos os jogadores, e mais o que tem menos vida.
- Derrubado e reviver em vez de morrer; caído, você rasteja e atira com uma pistola (uma temporária se não tiver nenhuma) até um parceiro te levantar.
- HUD da Horda, loja com dinheiro compartilhado, pegar armas, dinheiro pelos abates do parceiro, barras de vida dos chefes.
- Recargas, golpes corpo a corpo, granadas, troca de arma, lanternas (T), câmera lenta (Q) e invisibilidade (E).
- Escudos humanos (agarrar, segurar, arremessar um inimigo); o fogo dos parceiros queima os inimigos reais.
- Desbloqueios (missões, alvos de alto valor, personalização de armas, duas armas) contam para cada jogador.
- Caiu do mapa ou ficou preso? Você volta para o anfitrião (ou F4 → IR AO HOST).

## Problemas conhecidos
- Ainda não verificado: as cenas roteirizadas dos chefes do início ao fim no cooperativo e entrar pela Steam entre duas
  contas reais em todos os casos. Foram relatados corpos esticados e som sumindo quando um jogador sai, mas não
  conseguimos repetir — aperte F7 quando acontecer.
- Se não conseguir entrar pela Steam, o modo IP com Radmin VPN / ZeroTier funciona.
- O jogo fecha logo ao iniciar depois de instalar outro mod: talvez a pasta `CPPFPS\Binaries\Win64` tenha o mesmo
  carregador de DLL com dois nomes (ex.: `version.dll` e `winmm.dll`). O instalador avisa (desde a v1.0.32); mantenha
  o que o outro mod pede e renomeie o segundo para `.off`.
- O jogo fecha ao iniciar ou roda sem o co-op (sem menu F4): pode faltar o runtime do Microsoft Visual C++ (x64) - instale https://aka.ms/vs/17/release/vc_redist.x64.exe - ou um antivírus removeu `ue4ss\UE4SS.dll` (restaure da quarentena ou adicione uma exceção para a pasta do jogo). O instalador avisa nos dois casos (desde a v1.0.33).
- Detalhes de cada versão: [docs/releases](docs/releases).

## Relatórios de erros e travamentos
O mod envia um relatório sozinho quando tem um erro, quando uma conexão não acontece em 90 s e no próximo início depois
de um travamento do jogo (texto do erro, pilha de chamadas, log do mod e linhas de erro do jogo). Durante o cooperativo
ele também envia a parte nova do log a cada 10 minutos (no máximo 4 vezes por início). Nada pessoal é enviado: nomes
(Windows, PC, Steam, jogadores), endereços IP, SteamIDs e caminhos de pastas são removidos antes, e nenhum despejo de
memória é enviado. Um número de instalação aleatório distingue relatórios de PCs diferentes. **F7** envia um relatório
de todos os jogadores ao mesmo tempo, com o mesmo número. Para desligar, em `ue4ss\Mods\T2Coop\config.txt`:
`send_reports=0` (tudo) ou `auto_logs=0` (só os logs de sessão).

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele só é publicado aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, o autor ImmortalSouull e a página de onde baixou, com link) e adicioná-lo a Nexus Collections. Reenvios, versões modificadas, traduções e reaproveitamento do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
