# Galaxy Flight Deck 0.9.1

**A project by Hiddan** · Your Star Citizen dashboard on a second monitor or tablet.

[Download](#download) · [English](#english) · [Português (Brasil)](#português-brasil) · [Changelog](CHANGELOG.md) · [Validation / Validação](docs/validation-0.9.1.md)

## Download

**Windows 64-bit · No Python installation required · Version 0.9.1**

| Edition | ZIP | Ship models | Download |
| --- | --- | --- | --- |
| **Lite (Leve)** | **34.9 MB** | Downloads identified ships as needed and keeps a local cache. | **[Download Lite](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/Galaxy-Flight-Deck-Leve-Windows.zip)** |
| **Complete (Completa)** | **743.3 MB** | Includes 251 verified GLBs in `Modelos`, beside the EXE. | **[Download Complete](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/Galaxy-Flight-Deck-Completa-Windows.zip)** |

Both editions use the same executable and include the interface, player avatar,
ship catalog and offline PT-BR translation copy. A WebGL-capable browser is needed
for 3D. Missing ship models can download as needed in either edition.

[Release notes](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9.1) · [SHA256 checksums](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/SHA256.txt) · [251-model manifest](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/MODELOS-Completa.json)

---

## English

GFD brings flight instruments, ship systems, shields, a 3D ship reference and
player vitals to a separate screen. Views change automatically between Flight,
Approach, Gunner, Player/EVA and Quantum travel. Manufacturer themes and the layout
adapt to the identified ship and available screen space.

**Explore:** [Screens](#screens) · [First run](#first-run--alpha-50) · [Validation](docs/validation-0.9.1.md)

### Screens

Follow the GFD screens from the launcher to flight, ground approach and quantum travel. All screenshots below show version 0.9.1 with simulated demonstration data, labeled in each image.

#### 01 — Launcher

Start here: open the dashboard, share it with a tablet, configure game telemetry or install the bundled PT-BR translation. The sidebar also checks for new GFD versions and opens the download page when one is available.

![GFD 0.9.1 launcher with dashboard, tablet, translation and update controls](docs/images/launcher-en-0.9.1.png)

#### 02 — Flight

The main flight view brings speed, altitude, heading, vertical speed, G-force, reserves and assists together. The ship model, shield faces, alerts and reported systems stay beside the instruments.

![Galaxy flight instruments, reserves, shields and systems](docs/images/flight-en-0.9.1.png)

#### 03 — Approach

When descending below 150 m of valid radar height, the interface emphasizes height above the surface, vertical speed and landing gear. It returns to Flight when the approach conditions no longer apply.

![Approach at 128 m radar height with landing gear down](docs/images/approach-en-0.9.1.png)

#### 04 — Gunner

In a gunner seat, the station weapons take priority. Each weapon shows power and readiness, while the ship reference, shields, systems and shared flight readings remain visible. This example uses the Ironclad forward turret.

![Ironclad forward turret with two ready station weapons](docs/images/gunner-en-0.9.1.png)

#### 05 — Player · Male / Female

Outside the ship seat, GFD shows available health, oxygen, nutrition, hydration, heart rate, temperatures, environment and balance. The detailed anatomical avatar has a translucent cyan body. Use the upper-left **Male / Female** button to switch visual profiles; the choice is saved in this browser. The female profile has a modelled bust and distinct shoulder/waist/hip proportions; the male has a flatter chest and wider shoulders. Drag to rotate; double-click to reset. These are generic illustrations: the SDK does not report sex, gender, appearance, equipment or tracked limb positions.

![Male anatomical avatar with a flatter chest, player vitals and environment](docs/images/player-male-en-0.9.1.png)

![Female anatomical avatar with modelled bust and distinct proportions](docs/images/player-female-en-0.9.1.png)

The side view shows the skin and skeleton fitted together.

![Female avatar in profile with the skull and rib cage inside the body](docs/images/profile-female-en-0.9.1.png)

#### 06 — EVA and rest pose

In EVA, the avatar takes a floating pose while personal and environmental readings remain in view. Oxygen and the reported breathable condition help keep the current situation easy to read.

![EVA floating pose, oxygen and environmental readings](docs/images/eva-en-0.9.1.png)

When the game explicitly reports zero health, GFD uses an illustrative side-rest pose; it does not infer injuries by body part.

![Illustrative rest pose for reported zero health](docs/images/rest-en-0.9.1.png)

#### 07 — Quantum preparation

During alignment, separate meters show drive spool and target calibration. The target name appears when the API supplies it, alongside the existing ship and system reference.

![Separate quantum drive spool and target calibration meters](docs/images/preparation-en-0.9.1.png)

#### 08 — Quantum travel

During travel, reported ETA and remaining distance take the main stage. The arrow follows decreasing distance from the first sample of the observed leg; opening mid-trip starts a new reference there. The destination name depends on the API sending it.

![Quantum ETA, remaining distance and 45 percent observed progress](docs/images/quantum-en-0.9.1.png)

#### 09 — Tablet

Open the same dashboard in a tablet browser on the local network. Panels reflow to fit the available width, with vertical scrolling when needed. The launcher manages sharing and QR access.

![Responsive GFD flight view in a tablet browser layout](docs/images/tablet-en-0.9.1.png)

#### 10 — Manufacturer themes

The identified ship manufacturer changes the GFD visual theme while keeping the instruments familiar. These examples show Anvil’s F7A Hornet Mk II and Gatac’s Syulen, using GFD’s visual interpretations.

![Anvil theme on the F7A Hornet Mk II](docs/images/anvil-en-0.9.1.png)

![Gatac theme on the Syulen](docs/images/gatac-en-0.9.1.png)

#### 11 — Landscape and portrait layouts

On wide displays, instruments and the ship sit side by side. Portrait layouts put instruments first and the ship below, using the available screen proportion. Click the portrait preview to open the full image.

![Ultrawide landscape layout](docs/images/ultrawide-en-0.9.1.png)

<a href="docs/images/portrait-en-0.9.1.png"><img src="docs/images/portrait-en-0.9.1.png" alt="Portrait layout" width="380"></a>

### New in 0.9.1

- Detailed anatomical 3D avatar with manually selected Male/Female profiles and a remembered browser preference.
- Modelled female bust, flatter male chest and distinct shoulder/waist/hip proportions, with front and both side views checked.
- Skull, thorax, hands and feet fitted to the body through standing, EVA and illustrative rest poses.
- **OFFICIAL RSI/CIG SDK · LOCAL gRPC** identifies the telemetry connection. GFD remains an independent fan project, without CIG/RSI affiliation or endorsement.
- Updated screenshots and explanations in English and Brazilian Portuguese. Credits and component licences accompany both editions.

### Other included features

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

[Flight and cleaner Reserves](docs/images/flight-en-0.9.1.png) · [Ultrawide](docs/images/ultrawide-en-0.9.1.png) · [Portrait](docs/images/portrait-en-0.9.1.png)

[Back to the screens](#screens)

### Validation and limits

**96 Python tests**, **64 JavaScript tests**, **60 quantum browser layouts** and
**90 existing-mode layouts** passed. Avatar checks covered 12 language/profile/pose combinations, saved preferences and smaller screens; the gallery includes 32 new demonstration captures. Both packaged editions passed simulated-game
self-tests, including native translation installation and update controls. Web
resource hashes match the tested source; Complete's 251 models were verified.

In an observed LIVE Galaxy jump, travel state, spool, calibration, ETA and distance
were received. **The raw API packet omitted the destination name shown in the HUD.**
GFD displays the name when the API sends it. Full LIVE quantum transitions,
independent Viewer comparison and remaining shield/tablet scenarios are still
pending. Missing data is not replaced by fabricated readings. See the
[validation report](docs/validation-0.9.1.md) and [release notes](docs/release-0.9.1.md).

### Credits

Official RSI **sc-5.0.4** SDK, pinned with its original terms/notices;
Three.js (MIT), Draco (Apache-2.0), MakeHuman body/rig/morph data (CC0), BodyParts3D / skeleton-3d adapted skeletal surfaces (CC BY-SA 2.1 Japan), Segno (BSD-3-Clause),
Python, Tcl/Tk, grpcio and protobuf notices are included. Models/catalog are from
FleetYards/CIG; class references use SCunpacked. Avatar attribution and adaptations: [credits](docs/avatar-credits.txt). See [Rights and permissions](docs/RIGHTS.md).
This public repository contains documentation, images and releases; GFD's own
source is not included here or in the ZIPs. Third-party sources follow their licenses.

### Requirements and project information

The local build is unsigned. The PC dashboard does not require administrator
rights; configuring the tablet firewall or writing a protected game folder can
require permission. This is an independently developed fan project, not
affiliated with, sponsored by or endorsed by CIG/RSI. Star Citizen, ships, models
and brands belong to their respective owners.

---

## Português (Brasil)

**Projeto de Hiddan.** O GFD leva instrumentos de voo, sistemas, escudos, modelo
3D da nave e sinais vitais para um segundo monitor ou tablet. As telas mudam
automaticamente entre Voo, Aproximação, Artilheiro, Jogador/EVA e Salto Quantum.
O tema acompanha o fabricante e o layout se adapta ao espaço disponível.

### Downloads

**Windows 64 bits · Não precisa instalar Python · Versão 0.9.1**

| Edição | ZIP | Modelos de nave | Download |
| --- | --- | --- | --- |
| **Leve** | **25,4 MB** | Baixa as naves identificadas conforme necessário e mantém cache local. | **[Baixar Leve](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/Galaxy-Flight-Deck-Leve-Windows.zip)** |
| **Completa** | **733,7 MB** | Inclui 251 GLBs verificados em `Modelos`, junto do EXE. | **[Baixar Completa](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/Galaxy-Flight-Deck-Completa-Windows.zip)** |

As duas usam o mesmo executável e incluem interface, avatar, catálogo e cópia
offline da tradução PT-BR. O 3D exige um navegador com WebGL. Modelos ausentes
podem ser baixados nas duas edições.

[Notas da versão](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9.1) · [Hashes SHA256](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/SHA256.txt) · [Lista dos 251 modelos](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.9.1/MODELOS-Completa.json)

**Explore:** [Telas](#telas) · [Primeira execução](#primeira-execução--alpha-50) · [Validação](docs/validation-0.9.1.md)

### Telas

Conheça as telas do GFD, do lançador ao voo, à aproximação e ao salto quantum. Todas as capturas abaixo são da versão 0.9.1, com dados de demonstração identificados como simulação.

#### 01 — Lançador

Comece por aqui: abra o painel, compartilhe com um tablet, configure a telemetria ou instale a tradução PT-BR incluída. A lateral também verifica novas versões do GFD e abre a página de download quando houver uma disponível.

![Lançador 0.9.1 com Painel, Tablet, Tradução e verificação de atualizações](docs/images/launcher-pt-0.9.1.png)

#### 02 — Voo

A tela principal reúne velocidade, altitude, rumo, velocidade vertical, força G, reservas e assistências. Ao lado dos instrumentos ficam o modelo da nave, as faces dos escudos, os alertas e os sistemas recebidos do jogo.

![Instrumentos de voo, reservas, escudos e sistemas da Galaxy](docs/images/flight-pt-0.9.1.png)

#### 03 — Aproximação

Ao descer abaixo de 150 m de altura de radar válida, a interface destaca a altura em relação à superfície, a velocidade vertical e o trem de pouso. O painel retorna ao Voo quando as condições da aproximação deixam de se aplicar.

![Aproximação a 128 m de altura de radar, com trem baixado](docs/images/approach-pt-0.9.1.png)

#### 04 — Artilheiro

No assento de artilheiro, as armas da estação ganham prioridade. Cada arma mostra alimentação e prontidão, mantendo a referência da nave, os escudos, os sistemas e as leituras de voo compartilhadas. O exemplo usa a torre dianteira da Ironclad.

![Torre dianteira da Ironclad com duas armas prontas](docs/images/gunner-pt-0.9.1.png)

#### 05 — Jogador · Masculino / Feminino

Fora do assento da nave, o GFD mostra saúde, oxigênio, alimentação, hidratação, frequência cardíaca, temperaturas, ambiente e saldo conforme recebidos. O avatar anatômico detalhado tem corpo translúcido ciano. O botão **Masculino / Feminino**, no canto superior esquerdo, troca o perfil visual e salva a escolha neste navegador. O feminino inclui busto modelado e proporções distintas de ombros, cintura e quadril; o masculino tem tórax mais plano e ombros mais largos. Arraste para girar; duplo clique restaura. São ilustrações genéricas: o SDK não informa sexo, gênero, aparência, equipamentos ou posição real dos membros.

![Avatar masculino com tórax mais plano, sinais vitais e ambiente](docs/images/player-male-pt-0.9.1.png)

![Avatar feminino com busto modelado e proporções distintas](docs/images/player-female-pt-0.9.1.png)

A vista lateral mostra o encaixe entre a superfície e o esqueleto.

![Avatar feminino de perfil, com crânio e costelas dentro do corpo](docs/images/profile-female-pt-0.9.1.png)

#### 06 — EVA e pose de repouso

Em EVA, o avatar assume uma pose flutuante e mantém as leituras pessoais e ambientais em destaque. Oxigênio e condição respirável informada pelo jogo ajudam a acompanhar a situação atual.

![Pose flutuante em EVA, oxigênio e leituras do ambiente](docs/images/eva-pt-0.9.1.png)

Quando o jogo informa saúde exatamente igual a zero, o GFD usa uma pose ilustrativa de repouso lateral, sem inferir lesões por parte do corpo.

![Pose ilustrativa de repouso para saúde recebida igual a zero](docs/images/rest-pt-0.9.1.png)

#### 07 — Preparação do salto

Durante o alinhamento, dois medidores mostram separadamente o carregamento do drive e a calibração do alvo. O nome do destino aparece quando enviado pela API, mantendo a referência da nave e dos sistemas ao lado.

![Medidores separados de carregamento do drive e calibração do alvo](docs/images/preparation-pt-0.9.1.png)

#### 08 — Salto Quantum

Durante a viagem, o tempo previsto e a distância restantes ficam em destaque. A seta acompanha a redução da distância desde a primeira leitura do trecho observado; abrir no meio do salto inicia a referência naquele ponto. O nome do destino depende do envio pela API.

![Tempo, distância e 45 por cento de progresso do trecho acompanhado](docs/images/quantum-pt-0.9.1.png)

#### 09 — Tablet

Abra o mesmo painel no navegador de um tablet pela rede local. Os blocos se reorganizam conforme a largura disponível, com rolagem vertical quando necessária. O lançador controla o compartilhamento e o acesso por QR code.

![Painel de voo responsivo no formato de navegador de tablet](docs/images/tablet-pt-0.9.1.png)

#### 10 — Temas por fabricante

O fabricante da nave identificada muda o tema visual do GFD, mantendo os instrumentos familiares. Os exemplos mostram a F7A Hornet Mk II da Anvil e a Syulen da Gatac, com interpretações visuais do GFD.

![Tema Anvil na F7A Hornet Mk II](docs/images/anvil-pt-0.9.1.png)

![Tema Gatac na Syulen](docs/images/gatac-pt-0.9.1.png)

#### 11 — Layouts horizontal e vertical

Em telas largas, instrumentos e nave ficam lado a lado. Na vertical, os instrumentos vêm primeiro e a nave fica abaixo, aproveitando a proporção disponível. Clique na prévia vertical para abrir a imagem completa.

![Layout ultrawide horizontal](docs/images/ultrawide-pt-0.9.1.png)

<a href="docs/images/portrait-pt-0.9.1.png"><img src="docs/images/portrait-pt-0.9.1.png" alt="Layout vertical" width="380"></a>

### Novidades da 0.9.1

- Avatar anatômico 3D detalhado com perfis Masculino/Feminino escolhidos manualmente e salvos no navegador.
- Busto feminino modelado, tórax masculino mais plano e proporções distintas de ombros, cintura e quadril, conferidos de frente e dos dois perfis.
- Crânio, tórax, mãos e pés ajustados ao corpo nas poses de pé, EVA e repouso ilustrativo.
- **SDK OFICIAL RSI/CIG · gRPC LOCAL** identifica a conexão de telemetria. O GFD continua sendo um projeto independente de fã, sem afiliação ou endosso da CIG/RSI.
- Capturas e explicações atualizadas em inglês e português brasileiro. Créditos e licenças acompanham as duas edições.

### Outros recursos incluídos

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

[Voo e Reservas](docs/images/flight-pt-0.9.1.png) · [Ultrawide](docs/images/ultrawide-pt-0.9.1.png) · [Vertical](docs/images/portrait-pt-0.9.1.png)

### Validação e limites

Passaram **96 testes Python**, **64 JavaScript**, **60 combinações quantum** e
**90 combinações dos modos anteriores** no navegador. O avatar foi conferido em 12 combinações de idioma/perfil/pose, com persistência da escolha e telas menores. A galeria contém 32 capturas demonstrativas novas. Leve e Completa passaram
no autoteste com jogo simulado, incluindo instalador nativo e atualização. Hashes
web coincidem com o fonte testado; os 251 modelos da Completa foram conferidos.

Em salto LIVE observado da Galaxy, foram recebidos estado, carregamento,
calibração, ETA e distância. **O pacote bruto da API omitiu o nome do destino que
aparecia no HUD.** O GFD mostra o nome quando recebido. Transições quantum LIVE
completas, comparação independente com o Viewer e cenários de escudos/tablet
restantes continuam pendentes. Dados ausentes não são substituídos por leituras
inventadas. Veja [validação](docs/validation-0.9.1.md) e [notas](docs/release-0.9.1.md).

### Créditos

SDK oficial RSI **sc-5.0.4**, fixado com termos/avisos originais; Three.js (MIT),
Draco (Apache-2.0), corpo/rig/morphs MakeHuman (CC0), esqueleto adaptado BodyParts3D / skeleton-3d (CC BY-SA 2.1 Japan), Segno (BSD-3-Clause), Python, Tcl/Tk,
grpcio e protobuf com avisos incluídos. Modelos/catálogo: FleetYards/CIG; classes:
SCunpacked. Veja [Créditos do avatar](docs/avatar-credits.txt) · [Direitos e permissões](docs/RIGHTS.md). O repositório público tem
documentação, imagens e releases; o código próprio do GFD não integra este
repositório nem os ZIPs. Fontes de terceiros seguem suas respectivas licenças.

### Requisitos e informações do projeto

A compilação não tem assinatura digital. O painel no PC dispensa administrador;
configurar o firewall do tablet ou escrever em uma pasta protegida do jogo pode
exigir permissão. Projeto independente de fã, sem afiliação, patrocínio ou endosso
da CIG/RSI. Star Citizen, naves, modelos e marcas pertencem aos respectivos titulares.
