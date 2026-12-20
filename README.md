# Galaxy Flight Deck 0.9

[English](#english) · [Português (Brasil)](#português-brasil) · [Telas / Screens](#telas-do-gfd) · [Changelog](CHANGELOG.md) · [Validation / Validação](docs/validation-0.9.md)

**A project by Hiddan · Projeto de Hiddan**

> Unofficial fan project, independently developed. Not affiliated with, sponsored by or endorsed by CIG/RSI. Star Citizen, ships, models and brands belong to their respective owners.
>
> Projeto independente de fã, sem afiliação, patrocínio ou endosso da CIG/RSI. Star Citizen, naves, modelos e marcas pertencem aos respectivos titulares.

**Downloads:** [Leve / Lite](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/Galaxy-Flight-Deck-Leve-Windows.zip) · [Completa / Complete](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/Galaxy-Flight-Deck-Completa-Windows.zip) · [Release 0.9](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9)

## Telas do GFD

**Screens / Galeria da versão 0.9.** Cada imagem mostra uma tela real do GFD com
dados de demonstração. As capturas são identificadas como telemetria simulada.
Clique em uma imagem para abrir em tamanho maior.

*Actual GFD 0.9 screens with simulated data, labeled in each capture. Click an
image to view it at full size.*

### Voo / Flight

O painel principal reúne velocidade, altitude, rumo, velocidade vertical, força G,
reservas e assistências. Ao lado ficam a nave 3D, os escudos, os alertas e os
sistemas recebidos do jogo.

*The main flight view combines instruments, reserves and assists with the 3D
ship, shield faces, alerts and reported system states.*

![Voo na Galaxy: instrumentos, reservas, escudos e sistemas — GFD 0.9, telemetria simulada](docs/images/21-flight-0.9.png)

### Aproximação / Approach

Ao descer abaixo de 150 m de altura de radar válida, o GFD destaca a distância do
solo, a velocidade vertical e o trem de pouso. O layout é reorganizado para a
aproximação e retorna ao Voo quando as condições deixam de se aplicar.

*Approach automatically emphasizes radar height, vertical speed and landing gear
when descending below 150 m of valid radar height.*

![Aproximação: altura de radar de 128 m, descida e trem baixado — GFD 0.9, telemetria simulada](docs/images/27-approach-0.9.png)

### Artilheiro / Gunner

Na função de artilheiro, as armas da estação ganham destaque. O painel mostra
alimentação e prontidão de cada arma, mantendo nave 3D, escudos, sistemas e
instrumentos compartilhados. O exemplo usa a torre dianteira da Ironclad.

*Gunner prioritizes station weapons, their power and readiness, while retaining
the ship reference, shields, systems and shared instruments.*

![Artilheiro na Ironclad: duas armas da torre dianteira prontas — GFD 0.9, telemetria simulada](docs/images/28-gunner-0.9.png)

### Jogador a pé / Player on foot

Fora do assento, aparecem saúde, oxigênio, alimentação, hidratação, frequência
cardíaca, temperaturas, ambiente e saldo conforme recebidos. O avatar humano 3D é
ilustrativo e pode ser girado; não representa os equipamentos do personagem.

*On-foot mode shows available vitals, personal reserves, environment and balance,
with a rotatable illustrative 3D avatar.*

![Jogador a pé: sinais vitais, avatar 3D e ambiente — GFD 0.9, telemetria simulada](docs/images/29-player-0.9.png)

### EVA

Em EVA, o avatar assume a pose flutuante e as leituras pessoais e ambientais
continuam em destaque. A condição respirável e os valores dependem do que o jogo
informa naquele momento.

*EVA uses a floating avatar pose while retaining personal and environmental
readings reported by the game.*

![EVA: pose flutuante, oxigênio e ambiente — GFD 0.9, telemetria simulada](docs/images/30-eva-0.9.png)

### Preparação do salto / Quantum preparation

Durante o alinhamento, duas barras mostram separadamente o carregamento do drive
e a calibração. O nome do alvo aparece quando enviado pela API.

*While aligning, separate meters show drive spool and target calibration. The
target name is displayed when the API supplies it.*

![Preparação quantum: carregamento e calibração separados — GFD 0.9, telemetria simulada](docs/images/26-preparation-0.9.png)

### Salto Quantum / Quantum travel

Durante a viagem, tempo e distância restantes ficam em destaque. A seta acompanha
a redução de distância desde a primeira leitura do trecho observado. Abrir o
painel no meio do salto inicia a referência naquele ponto; o destino depende do
envio do nome pela API.

*Travel highlights the reported ETA and remaining distance. Progress follows
decreasing distance from the first sample of the observed leg.*

![Salto Quantum: tempo, distância e seta em 45% do trecho acompanhado — GFD 0.9, telemetria simulada](docs/images/25-quantum-0.9.png)

### Lançador / Launcher

O lançador reúne abertura do painel, acesso pelo tablet, configurações da
telemetria e instalação da tradução PT-BR. No rodapé da lateral, verifica novas
versões do GFD; quando há uma mais nova, oferece a página de download. A captura
abaixo usa estados simulados, sem credenciais reais.

*The launcher provides dashboard/tablet access, telemetry settings, the offline
PT-BR installer and GFD version checks. This example uses synthetic states.*

![Lançador 0.9: Painel, Tablet, Configurações, Tradução e Verificar atualizações — demonstração](docs/images/33-launcher-0.9.jpg)

### Tablet

O mesmo painel pode ser aberto no navegador do tablet pela rede local. Os blocos
se reorganizam conforme a largura e o restante fica disponível por rolagem. O
compartilhamento e o QR code são controlados pelo lançador.

*The same dashboard runs in a tablet browser on the local network. Panels reflow
to the available width; sharing and QR access are managed from the launcher.*

![Painel de voo em layout de tablet — GFD 0.9, telemetria simulada](docs/images/35-tablet-flight-0.9.png)

### Temas por fabricante / Manufacturer themes

O visual acompanha o fabricante da nave identificada. Abaixo, exemplos da
Hornet Mk II da Anvil e da Syulen da Gatac, com os mesmos instrumentos e cores
interpretadas pelo GFD.

*The identified manufacturer changes the GFD visual theme. Examples below show
Anvil's Hornet Mk II and Gatac's Syulen.*

**Anvil — F7A Hornet Mk II**

![Tema Anvil na F7A Hornet Mk II — GFD 0.9, telemetria simulada](docs/images/31-anvil-0.9.png)

**Gatac — Syulen**

![Tema Gatac na Syulen — GFD 0.9, telemetria simulada](docs/images/32-gatac-0.9.png)

### Ultrawide horizontal e vertical / Landscape and portrait

Em telas horizontais largas, instrumentos e nave ficam lado a lado. Na vertical,
os instrumentos vêm primeiro e a visualização da nave fica abaixo, aproveitando a
proporção disponível.

*Wide screens place instruments beside the ship. Portrait layouts put instruments
first and the ship below.*

**Horizontal / Landscape**

![Layout ultrawide horizontal do GFD 0.9 — telemetria simulada](docs/images/22-ultrawide-0.9.png)

**Vertical / Portrait**

<a href="docs/images/23-portrait-0.9.png"><img src="docs/images/23-portrait-0.9.png" alt="Layout vertical do GFD 0.9 — telemetria simulada" width="380"></a>

## English

Your Star Citizen dashboard on a second monitor or tablet. Flight, approach,
quantum travel, gunner and player/EVA views adapt automatically. Manufacturer
themes, actual reported readings and the ship model share a responsive interface.
English and Brazilian Portuguese are supported.

### Windows downloads — 0.9

| Edition | ZIP | Ship models | Download |
| --- | --- | --- | --- |
| **Lite (Leve)** | 25.4 MB | None included; downloads identified ships as needed and keeps a local cache. | [Download Lite](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/Galaxy-Flight-Deck-Leve-Windows.zip) |
| **Complete (Completa)** | 733.7 MB | 251 verified GLBs in `Modelos`, beside the EXE. Missing models can download as needed. | [Download Complete](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/Galaxy-Flight-Deck-Completa-Windows.zip) |

Both use the same 64-bit Windows EXE without requiring Python. The generic player
avatar, interface, ship catalog and PT-BR translation copy are included. Ship GLBs
are outside the EXE. A WebGL-capable browser is needed for 3D. The local build is
unsigned. The local PC dashboard does not require administrator rights; tablet
firewall configuration and writing a protected game folder can require permission.

[Release 0.9](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9) · [SHA256 checksums](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/SHA256.txt) · [251-model manifest](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/MODELOS-Completa.json)

### New in 0.9

- **Quantum travel:** automatic entry while aligning or traveling, preparation
  meters, reported ETA and distance, and cooldown. NAV/QDRV alone do not trigger
  it. Gunner keeps priority. The arrow follows decreasing distance from the first
  sample of the observed leg; opening mid-trip starts the reference there. Missing
  distance hides the arrow. Interrupted travel never forces 100%.
- **Offline PT-BR installation:** **Game translation** installs the included local
  copy, with English audio, into the selected LIVE/PTU/other channel. It backs up
  the previous translation and user.cfg while preserving unrelated settings,
  comments, encoding and line endings. No online translation updater is included.
- **GFD version checks:** at startup, the launcher checks the latest stable
  release in the background. **Check for updates** repeats it; **Download new
  version** opens its Lite/Complete release page when newer files are available.
  Installation stays manual. Network errors do not block the dashboard.
- **Cleaner Reserves:** readings and meters take priority. Applicable last-reading
  indicators remain next to their values.

The dark launcher, separate game/tablet credentials, station weapons, MFD-style
shield faces, manufacturer themes and persistent tablet sharing from 0.8 remain.

### First run — Alpha 5.0

1. Extract the entire ZIP. In Complete, keep `Modelos` beside `Galaxy Flight Deck.exe`.
2. In Star Citizen: **Options → Comms, FOIP, VR & Head Tracking**. Set **Game Telemetry = Yes**, **Local Services Access = Local Only**, **Game Telemetry Actions = No**.
3. Open the EXE. Choose **Settings → Game passphrase**, paste the game's **Game Telemetry Passphrase** and connect. Optional saving uses Windows profile protection. Enter this credential only in the PC launcher.
4. Choose **Dashboard** or open <http://127.0.0.1:8420/>. Use F11 for full screen. Keep the GFD launcher open; exiting stops the local server it started.

No legacy telemetry environment variable is needed. A rejected passphrase and an
unavailable game service have separate states. Supply the new passphrase when the
game regenerates it. GFD's version checker concerns the application; the PT-BR
installer uses the copy bundled with that application version.

### Install the bundled PT-BR copy

Close Star Citizen, open **Game translation**, select the game channel folder
containing `Data.p4k` and `Bin64`, then click **Install translation**. Text uses
Portuguese and audio stays in English. Backups are stored under `GFD-Backups` in
that game folder. An identical active installation is left as is. The bundled
copy can contain untranslated strings; future game updates may need a revised copy.

### Tablet and layout

Connect PC and tablet to the same trusted network. Choose **Use on tablet**, select
the PC adapter and enable access. Approve Windows Firewall if prompted. Scan the
QR/open the displayed address and sign in with user **gfd** and the **Tablet
password** shown on the PC. Closing the QR window keeps sharing active; reopen it
or disable sharing from the launcher. Exiting GFD stops sharing.

The game passphrase stays on the PC, separate from the saved tablet password. It
is not sent in QR codes, URLs or browser/tablet responses. The layout adapts to
window resizing, 21:9 landscape and 9:21 portrait. Small screens scroll vertically.

[Flight and cleaner Reserves](docs/images/21-flight-0.9.png) · [Ultrawide](docs/images/22-ultrawide-0.9.png) · [Portrait](docs/images/23-portrait-0.9.png)

[Explore all screens with images and captions / Veja todas as telas com imagens e legendas](#telas-do-gfd)

### Validation and limits

**96 Python tests**, **56 JavaScript tests**, **60 quantum browser layouts** and
**90 existing-mode layouts** passed. Both packaged editions passed simulated-game
self-tests, including native translation installation and update controls. Web
resource hashes match the tested source; Complete's 251 models were verified.

In an observed LIVE Galaxy jump, travel state, spool, calibration, ETA and distance
were received. **The raw API packet omitted the destination name shown in the HUD.**
GFD displays the name when the API sends it. Full LIVE quantum transitions,
independent Viewer comparison and remaining shield/tablet scenarios are still
pending. Missing data is not replaced by fabricated readings. See the
[validation report](docs/validation-0.9.md) and [release notes](docs/release-0.9.md).

### Credits

Official RSI **sc-5.0.4** SDK, pinned with its original terms/notices;
Three.js (MIT), Draco (Apache-2.0), MakeHuman avatar data (CC0), Segno (BSD-3-Clause),
Python, Tcl/Tk, grpcio and protobuf notices are included. Models/catalog are from
FleetYards/CIG; class references use SCunpacked. See [Rights and permissions](docs/RIGHTS.md).
This public repository contains documentation, images and releases; GFD's own
source is not included here or in the ZIPs. Third-party sources follow their licenses.

## Português (Brasil)

Seu painel de Star Citizen em um segundo monitor ou tablet. Voo, Aproximação,
Salto Quantum, Artilheiro e Jogador/EVA mudam automaticamente. Temas do fabricante,
leituras recebidas e modelo da nave dividem uma interface responsiva, em PT/EN.

### Downloads para Windows — 0.9

| Edição | ZIP | Modelos de nave | Download |
| --- | --- | --- | --- |
| **Leve** | 25.4 MB | Nenhum incluído; baixa os modelos identificados conforme necessário e mantém cache local. | [Baixar Leve](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/Galaxy-Flight-Deck-Leve-Windows.zip) |
| **Completa** | 733.7 MB | 251 GLBs verificados em `Modelos`, junto do EXE. Modelos ausentes podem ser baixados. | [Baixar Completa](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/Galaxy-Flight-Deck-Completa-Windows.zip) |

As duas usam o mesmo EXE Windows 64 bits, sem exigir Python. Avatar genérico,
interface, catálogo e cópia da tradução PT-BR estão incluídos. GLBs de naves ficam
fora do EXE. O 3D exige WebGL. A compilação não tem assinatura digital. O painel
local dispensa administrador; firewall do tablet e escrita em pasta protegida do
jogo podem exigir permissão.

[Release 0.9](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9) · [Hashes SHA256](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/SHA256.txt) · [Lista dos 251 modelos](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9/MODELOS-Completa.json)

### Novidades da 0.9

- **Salto Quantum:** entrada automática ao alinhar ou viajar, medidores de
  preparação, ETA e distância recebidos, e resfriamento. NAV/QDRV isolados não
  acionam a tela. Artilheiro mantém prioridade. A seta acompanha a redução de
  distância desde a primeira leitura do trecho observado; abrir no meio inicia a
  referência naquele ponto. Sem distância a seta fica oculta. Interromper o salto
  não força 100%.
- **Instalar tradução PT-BR:** **Tradução do jogo** instala a cópia local incluída,
  com áudio em inglês, no canal LIVE/PTU/etc. escolhido. Guarda a tradução anterior
  e o user.cfg em backup e preserva as outras opções, comentários, codificação e
  quebras de linha. Não busca atualizações online da tradução.
- **Verificar novas versões do GFD:** o lançador consulta a última release
  estável em segundo plano ao abrir. **Verificar atualizações** repete a consulta;
  **Baixar nova versão** abre a página dos downloads Leve/Completa quando há
  arquivos mais novos. Instalação manual. Falha de rede não impede o painel.
- **Reservas mais limpo:** valores e barras em destaque; avisos de última leitura
  continuam junto aos valores quando aplicáveis.

Permanecem lançador escuro, credenciais de jogo/tablet separadas, armas da estação,
escudos no estilo MFD, temas do fabricante e compartilhamento persistente do tablet.

### Primeira execução — Alpha 5.0

1. Extraia todo o ZIP. Na Completa, mantenha `Modelos` junto de `Galaxy Flight Deck.exe`.
2. No jogo: **Options → Comms, FOIP, VR & Head Tracking**. Configure **Game Telemetry = Yes**, **Local Services Access = Local Only**, **Game Telemetry Actions = No**.
3. No EXE, entre em **Configurações → Passphrase do jogo**, cole a **Game Telemetry Passphrase** do jogo e conecte. Salvar é opcional e usa a proteção do perfil do Windows. Informe essa credencial somente no lançador do PC.
4. Clique em **Abrir painel** ou abra <http://127.0.0.1:8420/>. Use F11 para tela cheia. Mantenha o lançador aberto; Encerrar para o servidor iniciado por ele.

A variável antiga de telemetria não é necessária. Passphrase rejeitada e serviço
indisponível têm estados separados. Informe a nova passphrase quando o jogo a
regenerar. O verificador de versões consulta o aplicativo GFD; a tradução usa a
cópia incluída nessa versão do aplicativo.

### Instalar a cópia PT-BR incluída

Feche Star Citizen, abra **Tradução do jogo**, escolha a pasta do canal que contém
`Data.p4k` e `Bin64` e clique em **Instalar tradução**. Texto em português e áudio
em inglês. Os backups ficam em `GFD-Backups` na pasta do jogo. Uma instalação
idêntica já ativada não é reescrita. A cópia pode conter trechos ainda em inglês;
futuras atualizações do jogo podem precisar de uma tradução revisada.

### Tablet e telas

Conecte PC e tablet à mesma rede de confiança. Escolha **Usar no tablet**, selecione
o adaptador do PC e ative o acesso. Autorize o Firewall do Windows se solicitado.
Leia o QR/abra o endereço exibido e entre com usuário **gfd** e a **Senha do tablet**
mostrada no PC. Fechar o QR mantém o acesso; reabra ou desative pelo lançador.
Encerrar o GFD também para o compartilhamento.

A passphrase do jogo fica no PC, separada da senha salva do tablet; não vai para
QR, URL nem respostas ao navegador/tablet. O layout acompanha a janela, ultrawide
horizontal 21:9 e vertical 9:21. Telas pequenas podem rolar verticalmente.

[Voo e Reservas](docs/images/21-flight-0.9.png) · [Ultrawide](docs/images/22-ultrawide-0.9.png) · [Vertical](docs/images/23-portrait-0.9.png)

### Validação e limites

Passaram **96 testes Python**, **56 JavaScript**, **60 combinações quantum** e
**90 combinações dos modos anteriores** no navegador. Leve e Completa passaram
no autoteste com jogo simulado, incluindo instalador nativo e atualização. Hashes
web coincidem com o fonte testado; os 251 modelos da Completa foram conferidos.

Em salto LIVE observado da Galaxy, foram recebidos estado, carregamento,
calibração, ETA e distância. **O pacote bruto da API omitiu o nome do destino que
aparecia no HUD.** O GFD mostra o nome quando recebido. Transições quantum LIVE
completas, comparação independente com o Viewer e cenários de escudos/tablet
restantes continuam pendentes. Dados ausentes não são substituídos por leituras
inventadas. Veja [validação](docs/validation-0.9.md) e [notas](docs/release-0.9.md).

### Créditos

SDK oficial RSI **sc-5.0.4**, fixado com termos/avisos originais; Three.js (MIT),
Draco (Apache-2.0), avatar MakeHuman (CC0), Segno (BSD-3-Clause), Python, Tcl/Tk,
grpcio e protobuf com avisos incluídos. Modelos/catálogo: FleetYards/CIG; classes:
SCunpacked. Veja [Direitos e permissões](docs/RIGHTS.md). O repositório público tem
documentação, imagens e releases; o código próprio do GFD não integra este
repositório nem os ZIPs. Fontes de terceiros seguem suas respectivas licenças.
