# Changelog / Histórico de mudanças

[English](#english) · [Português (Brasil)](#português-brasil) · [README](README.md)

## English

### 0.9.1 — 2026-12-20

- Detailed anatomical avatar, translucent body, manually selected Male/Female profiles and browser-persisted preference.
- Modelled female bust, flatter male chest, distinct proportions and a fit checked from the front and both sides.
- Skull, thorax, hands and feet registered to the body; standing, EVA and rest poses retained.
- Clear official SDK / local gRPC footer, updated EN/PT-BR presentation and 32 new demonstration captures.
- Component credits/licences included in Lite and Complete. [Release notes](docs/release-0.9.1.md) · [Validation](docs/validation-0.9.1.md).

### 0.9 — 2026-12-19

- Automatic Quantum view: preparation, reported ETA/distance, distance-based arrow and cooldown, with gunner priority and data expiry.
- Offline PT-BR installer in the native launcher, English audio, original-file backups, preserved user.cfg settings and rollback on failure.
- Background/manual checks for the latest stable GFD release; click to open its downloads, manual installation and nonblocking network errors.
- Cleaner Reserves with applicable last-reading indicators retained.
- 96 Python / 56 JavaScript tests, 60 quantum / 90 existing-mode browser layouts, packaged Lite/Complete self-tests and verified 0/251 model counts.
- LIVE Galaxy state/spool/calibration/ETA/distance observed; target name was absent from the raw API. [Validation](docs/validation-0.9.md) · [Release](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9).

### 0.8 — 2026-12-19

- The existing collector now uses the pinned official RSI **sc-5.0.4** SDK and authenticated local TelemetryStream. Read-only; no game actions.
- Dark native launcher with sidebar, live status cards and local **Game passphrase** settings. Optional storage uses Windows profile protection. The existing **Tablet password** is separate and preserved.
- Preserves 0.7.2 tablet behavior: closing the QR window keeps sharing active; the launcher offers **Reopen QR Code** and **Disable tablet**. QR rendering failure leaves the address and tablet credentials available.
- Thin MFD-style shield surfaces follow the model. One face has one number; two or four have per-face percentages. Confirmed zero hides only that surface while keeping its number; unavailable data is “—”. Total charge uses `shields.level` directly.
- Reorganized flight layout and larger ship view. Verified monitor sizes no longer have internal scrollbars. Lite contains no ship models; Complete retains the same 251 verified models. Both editions use the same EXE and include SDK terms and third-party notices.

**Alpha 5.0 setup:** Options → Comms, FOIP, VR & Head Tracking → **Game Telemetry = Yes**, **Local Services Access = Local Only**, **Game Telemetry Actions = No**. Enter the game passphrase in the PC launcher's **Settings**. Replace it if rejected; keep the existing tablet password. No legacy environment variable is required.

**Validation:** 78 Python tests, 50 JavaScript tests, browser checks including 21:9, 9:21 and tablet sizes, and both packaged self-tests. Authenticated LIVE connection and one/four-face readings were observed. Target **5.0.0-LIVE.13459838**; the same log also recorded `Build(13468618)`, so exact build identification remains unresolved. Independent Viewer Raw Data comparison, real two-face behavior, individual-face discharge and a physical tablet remain pending. New screenshots use simulated telemetry. See the included validation report.

### 0.7.2-beta — 2026-12-18

- The tablet window now resizes after network discovery and activation so **Enable access**, the address and QR code stay visible. A high-contrast block highlights the username and password.
- Closing the sharing window keeps the current tablet session active. The main launcher now offers **Reopen QR code** and **Disable tablet**. Exiting GFD stops sharing.
- The launcher now indicates where to find the password instead of showing an incorrect setup status. If QR rendering fails, the address and credentials remain available.

### 0.7.1-beta — 2026-12-18

- Redesigned the Windows launcher for Lite and Complete. The sidebar shows the app version and gives quick access to **Dashboard**, **Tablet**, and **Settings**.
- Added status cards for telemetry and tablet access. **Settings** displays the local dashboard address and instructions for enabling telemetry.
- Known issue: the **Passphrase** card stays at **Not configured**. Use the password shown in **Use on tablet**.
- Passed 60 Python tests, 43 JavaScript tests and both packaged self-tests. Verified the launcher window and local service on Windows, identical EXEs in both ZIPs, and all 251 model hashes in Complete.

### 0.7.0-beta — 2026-12-15

- The dashboard reflows automatically as the browser window changes size. Wide and ultrawide landscape screens place the instruments alongside the ship model; tall screens, including 9:21 portrait ultrawide, place primary readings above it.
- Compact windows fit more instrumentation near the top. In portrait and compact Gunner layouts, shared readings appear above the ship model. Player vitals come first on small screens, and large balances stay within the panel.
- Added [windowed use instructions](README.md#responsive-layout-and-windowed-use), including pinning the browser window with Microsoft PowerToys.
- Verified Flight, Approach, Gunner, Player, and the waiting screen in nine viewport sizes and both languages with simulated telemetry. In-game overlay testing is pending.

### 0.6.1 — 2026-12-15

- Saves the tablet password in the current Windows profile on first activation and reuses it after restarting GFD.
- Shows the app version in the Windows launcher title.
- Embeds the three PT-BR tablet setup screenshots in the [English manual](README.md#tablet-mode), with English descriptions.
- Passed 60 Python tests, 43 JavaScript tests, and frozen self-tests for both editions. The same password authenticated a tablet request after the server was restarted in a separate process. Physical tablet testing remains pending.

### 0.1.0-beta.6 — 2026-12-15

- Added [tablet mode](README.md#tablet-mode) to Lite and Complete. The local dashboard provides read-only telemetry with a temporary password.
- Added Windows adapter selection, a QR code with the selected IP address, and a scoped Windows Firewall rule with elevation when required.
- Increased touch target sizes for dashboard and 3D controls.
- Added bilingual instructions and [screenshots of the launcher, QR code and tablet dashboard](README.md#usar-no-tablet).
- Verified 56 Python tests, 43 JavaScript tests, four emulated tablet configurations, and both packaged self-tests. Verified identical EXEs, ZIP checksums and 0/251 ship model files. The elevated firewall write was simulated. Physical-device testing remains pending.

### 0.1.0-beta.5 — 2026-12-11

- Added automatic Gunner mode for the confirmed seated GUNNER role in an identified ship, with separate power/readiness indicators, a dynamic ready count, and friendly names for recognized stations.
- Scoped weapon lists by ship, role, and seat; missing readings stay unknown and previous-station weapons are cleared.
- Reused the actual 3D ship view, alerts, systems, manufacturer themes, localization, and instruments. Flight and Approach restore their layout on return to the pilot seat; Approach does not replace Gunner.
- Published [English and Portuguese demonstration screenshots](docs/gunner-validation.md) from the implemented interface, explicitly marked as simulated telemetry.
- Passed 43 JavaScript tests, 49 Python tests, five Gunner and five Approach browser configurations, and frozen-executable checks for Lite and Complete. Checked matching dashboard hashes, identical EXEs, ZIP integrity, and 0/251 ship models.
- Both [beta.5 downloads](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.1.0-beta.5) include the update. The real API role/seat observation is distinguished from simulated UI validation; no ammo estimates, target data, turret angles, or firing controls are claimed.

### 0.1.0-beta.4 — 2026-12-11

Automatic **Approach** is included as a separate module in both [0.1.0-beta.4 ZIP downloads](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.1.0-beta.4). Lite and Complete contain the same updated EXE. Previous release files remain unchanged.

- Added automatic entry below 150 m of valid radar height while descending in an identified occupied ship, with hysteresis retaining the module through 180 m inclusive.
- Added return to Flight above 180 m, on unavailable/expired radar, ship changes, seat exit, or disconnection. Reference altitude and previous-ship readings are never substitutes.
- Added the radar-height/vertical-speed instrument pair, full-width gear strip, secondary speed/altitude row, and smaller 3D view with existing controls. The Flight layout is restored on exit.
- Preserved the single independent landing gear warning strictly below 100 m. Known gear that is not fully down stays amber before that threshold; fully down and unknown states do not trigger it.
- Preserved manufacturer themes, active ship warnings, English/Portuguese localization, reduced motion, and responsive layout.
- Passed 39 JavaScript tests, 49 Python tests, and five browser configurations, including 1920×1080, 1366×768, and 390×844. Real-flight comparison remains pending.
- Packaged and verified both editions: same updated EXE, no embedded ship GLBs, simulated-gRPC self-tests, dashboard hashes matching tested source, ZIP integrity, and 0/251 ship models. ZIP hashes are published in `SHA256.txt`.
- Published bilingual documentation, simulated screenshots, and a [validation report](docs/approach-validation.md).

Published package history remains available in [GitHub Releases](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases).

## Português (Brasil)

### 0.9.1 — 20/12/2026

- Avatar anatômico detalhado, corpo translúcido, perfis Masculino/Feminino manuais e escolha salva no navegador.
- Busto feminino modelado, tórax masculino mais plano, proporções distintas e encaixe conferido de frente e dos dois perfis.
- Crânio, tórax, mãos e pés ajustados ao corpo; mantidas poses de pé, EVA e repouso.
- Rodapé identifica SDK oficial / gRPC local; apresentação EN/PT-BR e 32 capturas demonstrativas novas.
- Créditos/licenças incluídos em Leve e Completa. [Notas](docs/release-0.9.1.md) · [Validação](docs/validation-0.9.1.md).

### 0.9 — 2026-12-19

- Tela Quantum automática: preparação, ETA/distância recebidos, seta por distância e resfriamento, com prioridade de Artilheiro e expiração.
- Instalador offline PT-BR no lançador, áudio em inglês, backups, preservação das outras opções do user.cfg e rollback em falha.
- Consulta automática/manual da última release estável do GFD; download por clique, instalação manual e falhas de rede sem bloquear o painel.
- Reservas sem o parágrafo explicativo, mantendo os avisos de última leitura aplicáveis.
- 96 testes Python / 56 JavaScript, 60 combinações quantum / 90 dos outros modos, autotestes Leve/Completa e contagem 0/251 modelos verificada.
- Estado/carregamento/calibração/ETA/distância da Galaxy observados em LIVE; nome do destino ausente no pacote bruto. [Validação](docs/validation-0.9.md) · [Release](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.9).

### 0.8 — 2026-12-19

- Integração do coletor existente com o SDK oficial RSI **sc-5.0.4**, fixado no commit `6142464dc436238ea2b69ba714de5605272742ea`. Conexão autenticada ao TelemetryStream local; somente leitura, sem ações do jogo.
- Lançador escuro com barra lateral, cartões de estado reais e Configurações para a **Passphrase do jogo**. Ela fica somente no PC; salvar usa a proteção do perfil do Windows. A **Senha do tablet** continua separada e é preservada.
- Mantidos os recursos da 0.7.2: fechar o QR mantém o tablet ativo; **Reabrir QR Code** e **Desativar tablet** ficam no lançador. Falha no QR não esconde endereço nem credenciais do tablet.
- Escudos no estilo MFD, com superfícies finas acompanhando o modelo: uma face tem um número; duas ou quatro mostram percentuais por face. Zero confirmado oculta apenas a superfície correspondente; ausência aparece como “—”. O total vem de `shields.level`, sem média das faces.
- Voo reorganizado: nome da nave no título, escudo total e alertas acima à esquerda do 3D, contramedidas à direita, Sistemas sob o modelo e Assistências ao lado das reservas. Corrigida a rolagem interna nos tamanhos de monitor verificados.
- Leve sem modelos de nave; Completa com os mesmos 251 modelos da 0.7.2, conferidos pelos hashes. Ambas usam o mesmo executável e incluem avisos, licenças e termos do SDK.

**Configuração Alpha 5.0:** Options → Comms, FOIP, VR & Head Tracking → **Game Telemetry = Yes**, **Local Services Access = Local Only**, **Game Telemetry Actions = No**. Informe a passphrase em **Configurações** no lançador do PC. Se rejeitada, informe a nova; não é preciso alterar a senha do tablet. Esta integração não depende da variável antiga `GRPC_CLIENT_SERVER_ENABLED`.

**Validação:** 78 testes Python, 50 JavaScript, verificações de navegador em 21:9, 9:21 e tablet e autotestes dos dois pacotes. Conexão autenticada real e leituras de uma e quatro faces foram observadas na instalação LIVE. Alvo **5.0.0-LIVE.13459838**; o log também registrou `Build(13468618)`, portanto a identificação exata ainda precisa ser conciliada. Comparação independente no Raw Data do Viewer, duas faces reais, descarga independente de uma face e tablet físico seguem pendentes. As novas imagens usam telemetria simulada. Consulte o relatório de validação incluído.

### 0.7.2-beta — 18/12/2026

- A janela do tablet se ajusta após detectar a rede e ativar o acesso para manter o botão **Ativar acesso**, o endereço e o QR Code visíveis. O usuário e a senha aparecem em destaque, com alto contraste.
- Fechar a janela de compartilhamento mantém a sessão ativa. A tela principal ganhou **Reabrir QR Code** e **Desativar tablet**. Encerrar o GFD desliga o compartilhamento.
- O lançador agora indica onde consultar a senha e deixou de exibir o estado incorreto de configuração. Se a geração do QR Code falhar, o endereço e as credenciais continuam disponíveis.

### 0.7.1-beta — 18/12/2026

- Novo lançador para Windows nas edições Leve e Completa. A barra lateral mostra a versão do aplicativo e dá acesso a **Painel**, **Tablet** e **Configurações**.
- Novos cartões mostram o estado da telemetria e do acesso pelo tablet. **Configurações** exibe o endereço local do painel e as instruções para habilitar a telemetria.
- Limitação conhecida: o cartão **Passphrase** permanece em **Não configurada**. Use a senha exibida em **Usar no tablet**.
- Passaram 60 testes Python, 43 testes JavaScript e os autotestes das duas edições. Foram verificados a janela e o serviço local no Windows, o EXE idêntico nos dois ZIPs e os hashes dos 251 modelos da Completa.

### 0.7.0-beta — 15/12/2026

- O painel se reorganiza ao redimensionar o navegador. Em wide e ultrawide horizontal, os instrumentos ficam ao lado do modelo da nave. Em telas altas, incluindo 9:21, as leituras principais vêm primeiro e o 3D fica abaixo.
- Janelas compactas mostram mais instrumentos no início. No Artilheiro em telas altas ou janelas pequenas, as leituras compartilhadas aparecem antes do 3D. Os sinais vitais vêm primeiro em telas pequenas e os saldos longos cabem no cartão.
- Incluídas [instruções de uso em janela](README.md#layout-responsivo-e-uso-em-janela), com opção de fixar o navegador via Microsoft PowerToys.
- Voo, Aproximação, Artilheiro, Jogador e tela de espera foram verificados em nove tamanhos, em português e inglês, com telemetria simulada. O teste de sobreposição dentro do jogo está pendente.

### 0.6.1 — 15/12/2026

- Guarda a senha do tablet na primeira ativação e reutiliza a mesma depois de reabrir o GFD com o mesmo usuário do Windows.
- Mostra a versão do aplicativo no título do lançador.
- Inclui as três capturas em PT-BR no [manual em inglês](README.md#tablet-mode), com descrições em inglês.
- Passaram 60 testes Python, 43 testes JavaScript e os autotestes dos dois executáveis empacotados. A mesma senha autenticou uma conexão depois que o servidor foi reiniciado em outro processo. O teste em um tablet físico segue pendente.

### 0.1.0-beta.6 — 15/12/2026

- Incluído o [modo tablet](README.md#usar-no-tablet) na Leve e na Completa. O painel compartilha a telemetria local em modo somente leitura com senha temporária.
- Adicionadas seleção do adaptador de rede, geração de QR code com o endereço do PC e regra limitada do Firewall do Windows, com autorização quando necessária.
- Ampliadas as áreas de toque dos controles do painel e do modelo 3D.
- Publicadas [instruções e capturas da escolha da rede, do QR code e do painel no tablet](README.md#usar-no-tablet).
- Verificados 56 testes Python, 43 testes JavaScript, quatro configurações emuladas de tablet e os autotestes dos dois pacotes. Conferidos EXEs idênticos, checksums dos ZIPs e 0/251 modelos. A criação da regra elevada foi simulada. O teste em um tablet físico segue pendente.

### 0.1.0-beta.5 — 11/12/2026

- Adicionado modo Artilheiro automático para função GUNNER confirmada, sentado em nave identificada, com alimentação/prontidão separadas, contagem dinâmica de armas prontas e nomes amigáveis para estações reconhecidas.
- Separadas as listas de armas por nave, função e assento; leituras ausentes permanecem desconhecidas e armas da estação anterior são descartadas.
- Reutilizados o modelo 3D real, alertas, sistemas, temas dos fabricantes, tradução e instrumentos. Voo e Aproximação recuperam o layout ao voltar ao piloto; Aproximação não substitui Artilheiro.
- Publicadas [capturas de demonstração em português e inglês](docs/gunner-validation.md) da interface implementada, identificadas como telemetria simulada.
- Passaram 43 testes JavaScript, 49 testes Python, cinco configurações de navegador do Artilheiro e cinco da Aproximação, além das verificações do executável nas edições Leve e Completa. Conferidos hashes do painel, EXEs iguais, integridade dos ZIPs e 0/251 modelos.
- Os dois [downloads da beta.5](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.1.0-beta.5) incluem a atualização. A observação real da função/assento é distinguida da validação simulada da interface; não há estimativa de munição, dados de alvo, ângulos de turret ou comandos de disparo.

### 0.1.0-beta.4 — 11/12/2026

**Aproximação** automática incluída como módulo separado nos dois [ZIPs da 0.1.0-beta.4](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.1.0-beta.4). Leve e Completa contêm o mesmo EXE atualizado. Os arquivos das versões anteriores permanecem intactos.

- Entrada automática abaixo de 150 m de altura de radar válida, em descida, no assento de uma nave identificada; o intervalo de permanência mantém o módulo até 180 m inclusive.
- Retorno ao Voo acima de 180 m, com radar indisponível/expirado, troca de nave, saída do assento ou desconexão. A altitude principal e as leituras da nave anterior nunca são usadas como substitutas.
- Instrumentos grandes de altura de radar e velocidade vertical, faixa de largura inteira do trem, velocidade/altitude em linha secundária e modelo 3D menor com os controles existentes. O layout Voo é restaurado ao sair.
- Preservado o único alerta independente do trem estritamente abaixo de 100 m. Trem conhecido não totalmente baixado fica em âmbar antes desse limite; trem baixado e estado desconhecido não disparam o aviso.
- Preservados temas dos fabricantes, avisos ativos da nave, tradução PT/EN, movimento reduzido e layout responsivo.
- Aprovados 39 testes JavaScript, 49 testes Python e cinco configurações de navegador, incluindo 1920×1080, 1366×768 e 390×844. A comparação em voo real continua pendente.
- Empacotadas e verificadas as duas edições: mesmo EXE atualizado, nenhum GLB de nave embutido, autotestes com gRPC simulado, hashes do painel iguais às fontes testadas, integridade dos ZIPs e 0/251 modelos. Hashes dos ZIPs publicados no `SHA256.txt`.
- Publicados documentação bilíngue, capturas simuladas e [relatório de validação](docs/approach-validation.md).

O histórico dos pacotes publicados permanece em [GitHub Releases](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases).
