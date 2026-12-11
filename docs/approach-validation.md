# Approach validation / Validação da Aproximação

[English](#english) · [Português (Brasil)](#português-brasil) · [README](../README.md) · [Changelog](../CHANGELOG.md)

## English

Validation of release 0.1.0-beta.4 completed on 2026-12-11 using synthetic telemetry and local dashboard assets in Chrome. No real-game connection was used for these tests. The module is included in both [beta.4 ZIP downloads](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.1.0-beta.4). GFD's own source remains private under the existing publication policy.

| Command in the development workspace | Result |
| --- | --- |
| `node --test tests/*.test.mjs` | 39 passed, 0 failed |
| `python -m unittest discover -p 'test_*.py'` | 49 passed, 0 failed |
| `python tools/check_approach_ui.py` | 5 browser configurations passed |
| `node --check dashboard/app.js` | Passed |
| `node --check dashboard/approach-view.js` | Passed |
| `node --check dashboard/flight-state.js` | Passed |

The browser check requires Playwright and an installed Chrome. Test-only dependencies were installed with `python -m pip install --target .cache/approach-deps playwright`; they do not change application dependencies.

| Language | Viewport | Reduced motion | Result / screenshot |
| --- | --- | --- | --- |
| Portuguese | 1920×1080 | Off | [Passed](images/05-aproximacao-pt-1920.png) |
| English | 1920×1080 | Off | [Passed](images/06-approach-en-1920.png) |
| Portuguese | 1366×768 | On | [Passed](images/07-aproximacao-pt-1366.png) |
| English | 1366×768 | On | [Passed](images/08-approach-en-1366.png) |
| Portuguese | 390×844 | On | [Passed](images/09-aproximacao-pt-390.png) |

The desktop layouts fit within the requested viewports. Narrow screens reflow vertically without horizontal clipping. Browser cases also checked long values and a switch from Anvil to RSI while preserving semantic gear colors. See the [browser results](approach-browser-results.json).

Covered behavior: entry strictly below 150 m only with valid descent, no entry at 150 m, no entry with zero/upward/missing vertical speed, retention from 150 through 180 m after activation, retention when leveling or losing only vertical speed, exit above 180 m, missing/expired radar, primary-altitude non-substitution, ship-instance/class changes, seat exit, and disconnection. The original Flight instruments return to their slots after Approach exits.

The mockup scenario uses 128 m, −4.2 m/s, and retracted gear: Approach active, amber gear, gear warning off. Gear warning checks cover exactly 100 m and just below, retracted/deploying/retracting/down/unknown states, and blinking versus static reduced-motion rendering. Existing RADAR/MISSILE warnings remain visible; these red warnings are independent of landing gear. Zero vertical speed is level, and unavailable speed has no directional arrow or climb/descent claim.

Packaged verification: PyInstaller generated the new EXE from the tested workspace. Its self-test and the self-tests run from the Lite and Complete folders passed against simulated gRPC. Every served dashboard asset hash matched the local tested file, including `approach-view.js`, `flight-state.js`, `app.js`, and translations. Both ZIPs passed integrity checks, contain the same EXE, and have 0/251 ship GLBs respectively; the EXE embeds no ship GLBs. Lite used the persistent cache and Complete used its local `Modelos` folder. [Package hashes and results](approach-release-check.json).

**Pending real-flight validation:** compare radar height and the sign of vertical speed with the cockpit on the installed game build; confirm gear transitions and section freshness; observe automatic entry/exit and ship/seat/disconnection resets during flight. Simulated results do not establish real-game validation.

## Português (Brasil)

Validação da versão 0.1.0-beta.4 concluída em 11/12/2026 com telemetria sintética e recursos locais do painel no Chrome. Os testes não se conectaram ao jogo real. O módulo está incluído nos dois [ZIPs da beta.4](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.1.0-beta.4). O código próprio do GFD permanece privado, conforme a política de publicação existente.

| Comando no ambiente de desenvolvimento | Resultado |
| --- | --- |
| `node --test tests/*.test.mjs` | 39 aprovados, 0 falhas |
| `python -m unittest discover -p 'test_*.py'` | 49 aprovados, 0 falhas |
| `python tools/check_approach_ui.py` | 5 configurações de navegador aprovadas |
| `node --check dashboard/app.js` | Aprovado |
| `node --check dashboard/approach-view.js` | Aprovado |
| `node --check dashboard/flight-state.js` | Aprovado |

A conferência de navegador requer Playwright e Chrome instalado. As dependências exclusivas do teste foram instaladas com `python -m pip install --target .cache/approach-deps playwright`, sem alterar as dependências do aplicativo.

| Idioma | Resolução | Movimento reduzido | Resultado / captura |
| --- | --- | --- | --- |
| Português | 1920×1080 | Desativado | [Aprovado](images/05-aproximacao-pt-1920.png) |
| Inglês | 1920×1080 | Desativado | [Aprovado](images/06-approach-en-1920.png) |
| Português | 1366×768 | Ativado | [Aprovado](images/07-aproximacao-pt-1366.png) |
| Inglês | 1366×768 | Ativado | [Aprovado](images/08-approach-en-1366.png) |
| Português | 390×844 | Ativado | [Aprovado](images/09-aproximacao-pt-390.png) |

Os layouts de desktop cabem nas resoluções solicitadas. Em telas estreitas, os blocos se reorganizam verticalmente sem corte horizontal. Os casos de navegador também conferiram valores longos e a troca de Anvil para RSI, preservando as cores semânticas do trem. Veja os [resultados do navegador](approach-browser-results.json).

Comportamento coberto: entrada estritamente abaixo de 150 m somente com descida válida; nenhuma entrada em 150 m nem com velocidade vertical zero, positiva ou ausente; permanência de 150 a 180 m inclusive após ativar; permanência ao nivelar ou perder apenas a velocidade vertical; saída acima de 180 m; radar ausente/expirado; proibição de substituir pela altitude principal; troca de instância/classe da nave; saída do assento e desconexão. Os instrumentos do Voo retornam às posições originais quando a Aproximação termina.

O cenário do mockup usa 128 m, −4,2 m/s e trem recolhido: Aproximação ativa, trem em âmbar e alerta do trem desligado. A verificação do alerta cobre 100 m exatos e logo abaixo, trem recolhido/baixando/recolhendo/baixado/desconhecido e a diferença entre piscar e permanecer estático com movimento reduzido. Avisos RADAR/MÍSSIL existentes continuam visíveis; esses avisos vermelhos são independentes do trem. Velocidade vertical zero indica nivelado; sem leitura, não há seta direcional nem afirmação de subida/descida.

Verificação dos pacotes: o PyInstaller gerou o novo EXE a partir do ambiente testado. O autoteste dele e os autotestes nas pastas Leve e Completa passaram contra gRPC simulado. Os hashes de todos os recursos do painel servidos coincidiram com os arquivos testados, incluindo `approach-view.js`, `flight-state.js`, `app.js` e traduções. Os dois ZIPs passaram na integridade, contêm o mesmo EXE e têm 0/251 GLBs de naves, respectivamente; o EXE não embute esses GLBs. A Leve usou o cache persistente e a Completa usou sua pasta local `Modelos`. [Hashes e resultados dos pacotes](approach-release-check.json).

**Pendente em voo real:** comparar a altura de radar e o sinal da velocidade vertical com o cockpit na build instalada; confirmar transições do trem e expiração das seções; observar entrada/saída automática e reinicialização ao trocar de nave, sair do assento ou desconectar. Resultados simulados não comprovam validação no jogo real.
