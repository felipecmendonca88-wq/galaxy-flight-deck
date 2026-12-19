# Galaxy Flight Deck 0.8

[English](#english) · [Português (Brasil)](#português-brasil) · [Changelog](CHANGELOG.md) · [Validation / Validação](docs/validation-0.8.md)

**A project by Hiddan · Projeto de Hiddan**

> Unofficial fan project, independently developed. Not affiliated with, sponsored by or endorsed by CIG/RSI. Star Citizen, ships, models and brands belong to their respective owners.
>
> Projeto independente de fã, sem afiliação, patrocínio ou endosso da CIG/RSI. Star Citizen, naves, modelos e marcas pertencem aos respectivos titulares.

![GFD 0.8: reorganized flight instruments and Galaxy shield faces, simulated telemetry](docs/images/21-flight-0.8.png)

*Current 0.8 interface with simulated telemetry, marked in the image. / Interface atual da 0.8 com telemetria simulada, identificada na imagem.*

## English

Your Star Citizen dashboard on a second monitor or tablet. Flight instruments, station weapons, manufacturer themes and a ship model share the screen. On foot or in EVA, the panel switches to available player readings. English and Brazilian Portuguese are supported.

### Windows downloads — 0.8

| Edition | ZIP | Ship models | Download |
| --- | --- | --- | --- |
| **Lite (Leve)** | 22.7 MB | None included; downloads a model on first identification and keeps a local cache. | [Download Lite](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/Galaxy-Flight-Deck-Leve-Windows.zip) |
| **Complete (Completa)** | 731.0 MB | 251 GLBs in `Modelos`, beside the EXE. Local files are used first; missing models may require internet. | [Download Complete](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/Galaxy-Flight-Deck-Completa-Windows.zip) |

Both run on 64-bit Windows without installing Python and use the same executable. A WebGL-capable browser is needed for 3D. No ship models are embedded in the EXE. The generic player avatar, interface and catalog are included in both editions. The local PC dashboard does not need administrator rights; enabling tablet access may prompt for Windows Firewall approval. The local build is unsigned.

[Release 0.8](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.8) · [SHA256 checksums](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/SHA256.txt) · [251-model manifest](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/MODELOS-Completa.json)

### What changed

- Official RSI **sc-5.0.4** telemetry schema for Alpha 5.0, pinned with original terms and notices. The existing collector connects to the local authenticated stream in read-only mode.
- Dark native launcher with Dashboard, Tablet and Settings, real connection states, and separate **Game passphrase** and **Tablet password**.
- Thin MFD-style shield surfaces follow the model. One face has one number; two or four have percentages on each face. Confirmed zero hides that surface and retains “0%”; missing data is “—”. Total charge is received separately, without averaging faces. Face count follows telemetry, not ship catalog assumptions.
- Larger ship view: the ship name is the heading, shield total and radar/missile alerts sit above the model on the left, countermeasures on the right. Systems sit under the model; flight assists move beside the reserves. Internal scrollbars were removed at the tested monitor sizes. Small screens can scroll vertically.
- Preserves 0.7.2 tablet sharing: close the QR window while staying connected; reopen the QR or disable sharing from the launcher. The saved tablet password remains unchanged.

### First run — Alpha 5.0

1. Extract the entire ZIP. In Complete, keep `Modelos` beside `Galaxy Flight Deck.exe`.
2. In Star Citizen, open **Options → Comms, FOIP, VR & Head Tracking**. Set **Game Telemetry = Yes**, **Local Services Access = Local Only**, **Game Telemetry Actions = No**.
3. Open the EXE. In the PC launcher, choose **Settings → Game passphrase**, paste the **Game Telemetry Passphrase**, then connect. Optional saving uses Windows profile protection. Do not enter the game passphrase in a browser.
4. Open **Dashboard** or visit <http://127.0.0.1:8420/> on the PC. Enter a ship seat to see ship instruments. Use F11 for full screen. Keep the GFD launcher open; exiting it stops its local server.

No legacy telemetry environment variable is required. If the passphrase is missing or rejected, the launcher requests it. When the game regenerates it, supply the new value; the rejected value is not retried in a loop. An unavailable telemetry service has a separate status.

### Tablet mode

1. Connect the tablet and PC to the same trusted local network.
2. Choose **Use on tablet**, select the PC network adapter, then **Enable access**. Approve the firewall prompt if requested. A Public network requires your explicit trust confirmation.
3. Scan the QR or open the displayed `http://` address. Sign in with user **gfd** and the **Tablet password** displayed on the PC.
4. Closing the QR window keeps sharing active. Use **Reopen QR Code**, **Disable tablet**, or **Disable access**. Exiting GFD also stops sharing.

The game passphrase stays on the PC and is never included in QR codes, URLs, browser responses or tablet data. Its optional protected file is separate from the existing tablet password file. The tablet receives a read-only local HTTP dashboard; use a trusted network. Guest-network isolation and managed firewall policies may prevent access.

![Current GFD 0.8 tablet layout, simulated telemetry](docs/images/24-tablet-0.8.png)

### Screens and readings

The layout adapts to resizable windows, 21:9 landscape and 9:21 portrait. Instruments and the model share wide screens; tall screens put the instruments first. [21:9 screenshot](docs/images/22-ultrawide-0.8.png) · [9:21 screenshot](docs/images/23-portrait-0.8.png). All new images use simulated data.

Automatic flight, approach, gunner, on-foot and EVA views remain available. Gunner mode prioritizes the station's reported weapons, power and readiness; approach mode emphasizes radar height, vertical speed and landing gear. Weapon power is not damage or ammunition. Ship orientation on screen is a visual reference, not live attitude. Shield charge is separate from shield-generator power. Missing sections retain a valid shield reading briefly; ship/seat changes, disconnects and expiry clear it. Hull, new Quantum features and game commands are outside this update.

### Validation and limits

78 Python tests and 50 JavaScript tests passed. Browser checks covered five modes, nine sizes and two languages, plus 1/2/4 shield faces, zero/recharge and the reorganized monitor layout. Both packaged EXEs passed their simulated self-tests; Complete's 251 model hashes were checked.

An authenticated real connection and one/four-face shield readings were observed on LIVE. The target is **5.0.0-LIVE.13459838**, using [official SDK sc-5.0.4](https://github.com/cig-oss/starcitizen-sdk/releases/tag/sc-5.0.4). The game log identified environment `pub-sc-alpha-500-13459838` but also `Build(13468618)`; exact build identification remains pending. Independent comparison with the official Viewer Raw Data, real two-face readings, individual-face discharge/recharge and a physical tablet remain pending. Fields appearing in a schema do not prove their reception. See [the validation report](docs/validation-0.8.md).

### Credits and terms

SDK protocols and developer terms are preserved under `Terceiros/sc-sdk-5.0.4` in each ZIP. Three.js (MIT), Draco (Apache-2.0), MakeHuman avatar data (CC0), Segno (BSD-3-Clause), Python, Tcl/Tk, grpcio and protobuf notices are included. Ship models/catalog are from FleetYards/CIG; class references use SCunpacked. Existing questions about specific redistribution permissions remain documented in [Rights and permissions](docs/RIGHTS.md). SDK terms do not grant rights to unrelated content.

This public repository contains documentation, images and releases. GFD's own source is not included here or in the downloadable ZIPs. See [Star Citizen](https://robertsspaceindustries.com/), [FleetYards](https://fleetyards.net/) and the bundled notices.

## Português (Brasil)

Seu painel de Star Citizen em um segundo monitor ou tablet. Instrumentos, armas da estação, temas do fabricante e modelo da nave dividem a tela. A pé ou em EVA, o painel troca para as leituras pessoais disponíveis. Interface em português e inglês.

### Downloads para Windows — 0.8

| Edição | ZIP | Modelos de nave | Download |
| --- | --- | --- | --- |
| **Leve** | 22.7 MB | Nenhum incluído; baixa o modelo na primeira identificação e guarda em cache local. | [Baixar Leve](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/Galaxy-Flight-Deck-Leve-Windows.zip) |
| **Completa** | 731.0 MB | 251 GLBs em `Modelos`, ao lado do EXE. Prioriza arquivos locais; modelos ausentes podem exigir internet. | [Baixar Completa](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/Galaxy-Flight-Deck-Completa-Windows.zip) |

As duas usam o mesmo executável, para Windows 64 bits, sem instalar Python. O navegador precisa suportar WebGL para o 3D. Não há modelos de nave embutidos no EXE; avatar genérico, interface e catálogo estão nas duas edições. O painel no próprio PC dispensa administrador; o acesso pelo tablet pode pedir autorização do Firewall do Windows. A compilação local não tem assinatura digital.

[Release 0.8](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.8) · [Hashes SHA256](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/SHA256.txt) · [Lista dos 251 modelos](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.8/MODELOS-Completa.json)

### Novidades

- Esquema oficial RSI **sc-5.0.4** para a Alpha 5.0, fixado com termos e avisos originais. O coletor existente conecta ao fluxo local autenticado, somente para leitura.
- Lançador escuro com Painel, Tablet e Configurações, estados reais da conexão e separação clara entre **Passphrase do jogo** e **Senha do tablet**.
- Escudos no estilo MFD, com faixas finas acompanhando o modelo. Uma face tem um número; duas ou quatro têm percentual em cada face. Zero confirmado esconde só aquela superfície, mantendo “0%”; ausência é “—”. O total é recebido separadamente, sem média. A quantidade de faces vem da telemetria, sem inferência pelo catálogo.
- 3D maior: nome da nave no título, total dos escudos e alertas radar/míssil acima à esquerda, contramedidas à direita. Sistemas ficam sob o modelo e Assistências ao lado das reservas. Corrigida a rolagem interna nos tamanhos de monitor testados; telas menores podem rolar verticalmente.
- Compartilhamento da 0.7.2 preservado: fechar o QR mantém o tablet conectado; reabra o QR ou desative pelo lançador. A senha já salva do tablet continua a mesma.

### Primeira execução — Alpha 5.0

1. Extraia todo o ZIP. Na Completa, mantenha `Modelos` junto de `Galaxy Flight Deck.exe`.
2. No jogo, abra **Options → Comms, FOIP, VR & Head Tracking**. Configure **Game Telemetry = Yes**, **Local Services Access = Local Only**, **Game Telemetry Actions = No**.
3. Abra o EXE. No lançador do PC, entre em **Configurações → Passphrase do jogo**, cole a **Game Telemetry Passphrase** e conecte. Salvar é opcional e usa a proteção do perfil do Windows. Não digite essa passphrase no navegador.
4. Clique em **Abrir painel** ou visite <http://127.0.0.1:8420/> no PC. Sente numa nave para ver seus instrumentos. F11 preenche o monitor. Mantenha o lançador aberto; Encerrar para o servidor iniciado por ele.

A variável antiga de telemetria não é necessária. O lançador distingue passphrase ausente/rejeitada de serviço indisponível. Se o jogo regenerar a passphrase, informe a nova; o GFD não fica tentando em loop a que foi rejeitada.

### Usar no tablet

1. Conecte tablet e PC à mesma rede local de confiança.
2. Escolha **Usar no tablet**, selecione o adaptador do PC e clique em **Ativar acesso**. Autorize o firewall se solicitado. Uma rede Pública exige confirmação explícita de confiança.
3. Leia o QR ou abra o endereço `http://` exibido. Entre com usuário **gfd** e a **Senha do tablet** mostrada no PC.
4. Fechar a janela do QR mantém o acesso ativo. Use **Reabrir QR Code**, **Desativar tablet** ou **Desativar acesso**. Encerrar o GFD também para o compartilhamento.

A passphrase do jogo fica no PC: não vai para QR, URL, respostas do navegador nem dados do tablet. Seu arquivo protegido opcional é separado da senha já salva do tablet. O tablet recebe o painel HTTP local somente para leitura; use uma rede de confiança. Isolamento de rede de convidados e políticas de firewall podem impedir acesso.

### Telas e leituras

O layout se adapta à janela, ao ultrawide horizontal 21:9 e ao vertical 9:21. No horizontal, instrumentos e modelo ficam lado a lado; na vertical, instrumentos vêm primeiro. [Imagem 21:9](docs/images/22-ultrawide-0.8.png) · [Imagem 9:21](docs/images/23-portrait-0.8.png). Todas as novas imagens usam dados simulados.

Permanecem os modos automáticos Voo, Aproximação, Artilheiro, a pé e EVA. Artilheiro prioriza armas, alimentação e prontidão da estação; Aproximação destaca altura de radar, velocidade vertical e trem. Alimentação das armas não é dano ou munição. O modelo é referência visual e não a atitude real da nave. Carga dos escudos é separada da alimentação dos geradores. Pacote parcial conserva a leitura de escudos por um curto prazo; troca de nave/assento, desconexão e expiração limpam os valores. Casco, novos recursos Quantum e comandos estão fora desta atualização.

### Validação e pendências

Passaram 78 testes Python e 50 JavaScript. As verificações de navegador cobriram cinco modos, nove tamanhos e dois idiomas, além de 1/2/4 faces, zero/recarga e o novo layout de monitor. Os executáveis das duas edições passaram no autoteste simulado; os 251 hashes dos modelos da Completa foram conferidos.

Houve conexão real autenticada e recepção de escudos com uma e quatro faces na instalação LIVE. Alvo **5.0.0-LIVE.13459838**, com o [SDK oficial sc-5.0.4](https://github.com/cig-oss/starcitizen-sdk/releases/tag/sc-5.0.4). O log identificou o ambiente `pub-sc-alpha-500-13459838`, mas também `Build(13468618)`; confirmar a build exata continua pendente. Também faltam a comparação independente com o Raw Data do Viewer oficial, duas faces reais, descarga/recarga independente de uma face e tablet físico. Um campo constar no protocolo não comprova recepção. Veja o [relatório de validação](docs/validation-0.8.md).

### Créditos e termos

Protocolos e termos do SDK estão preservados em `Terceiros/sc-sdk-5.0.4` nos dois ZIPs. Incluem-se os avisos de Three.js (MIT), Draco (Apache-2.0), dados do avatar MakeHuman (CC0), Segno (BSD-3-Clause), Python, Tcl/Tk, grpcio e protobuf. Modelos/catálogo são do FleetYards/CIG; referências de classes usam SCunpacked. As pendências anteriores sobre permissões específicas de redistribuição permanecem em [Direitos e permissões](docs/RIGHTS.md). Termos do SDK não concedem direitos sobre outros conteúdos.

Este repositório público reúne documentação, imagens e releases. O código próprio do GFD não acompanha este repositório nem os ZIPs. Consulte [Star Citizen](https://robertsspaceindustries.com/), [FleetYards](https://fleetyards.net/) e os avisos incluídos.
