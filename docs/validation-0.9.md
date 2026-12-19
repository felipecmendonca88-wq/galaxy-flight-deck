# Validation / Validação — Galaxy Flight Deck 0.9

## English

The 0.9 release combines automatic quantum travel, distance-based progress,
the offline PT-BR installer, cleaner Reserves and launcher update checks.

- **96 Python tests** and **56 JavaScript tests** passed.
- Quantum browser checks cover **60 layouts**: three phases, ten sizes and
  PT/EN, with transitions, missing/zero data, long labels, interrupted trips,
  gunner priority and restoration of Flight/Approach.
- Existing-mode browser regression covers **90 layouts**: five modes, nine
  sizes and PT/EN. Missing reserve readings retain their existing last-reading
  indication even though the explanatory paragraph was removed.
- Progress uses the first reported distance of the observed leg as its
  reference. Duplicate packets do not advance it. No distance hides the arrow;
  cooldown preserves the last progress and never forces an interrupted trip to
  100%. A new leg, ship, seat or target resets the reference.
- Translation tests install only into temporary synthetic game folders. They
  cover original-file backups, unrelated settings/comments/encodings/newlines,
  identical installations, running game rejection, damaged bundle, failed
  writes, rollback, concurrent edits and redirected destinations. The included
  copy has **12,379,917 bytes**, SHA256
  `0b448e29d55af25488e8affac744140d97a7ed5b0f60932137a7b49928b73e38`.
- Update-check tests cover numeric version ordering, same/older versions,
  malformed/draft/prerelease entries, missing downloads, network timeout,
  rate-limiting, an unauthenticated public request and click-only opening of the
  fixed repository's release page. Installation remains manual.
- Both packaged EXEs pass simulated-game self-tests, including the native
  translation installation and update controls. Served web resources match the
  tested source. Lite and Complete use the same EXE; Complete reuses the verified
  **251-model** corpus, while Lite contains **zero ship GLBs**.

The [machine-readable summary](validation-0.9.json) records final archive sizes
and hashes. Release assets include `SHA256.txt` and `MODELOS-Completa.json`.
Screenshots labeled simulated telemetry are product examples, not LIVE captures.

### LIVE evidence and limits

During one observed Galaxy jump, the real stream reported TRAVELING, spool and
calibration at 1.0, decreasing ETA and decreasing remaining distance. The raw
packet omitted destination although the user's HUD showed Stanton–Pyro Jump
Point. The game log provided a numeric target ID without its name. GFD does not
invent a name from that ID; it displays the name when the API sends it.

The prior release's one/four-face LIVE shield observations remain documented in
[0.8 validation](validation-0.8.md). Full LIVE quantum transitions, independent
official Viewer comparison, remaining real shield scenarios and a physical
tablet remain pending. The presence of a field in the SDK is not evidence that
every build or ship sends it. The translation is the bundled local copy, with no
online updater or guarantee of compatibility with future game builds.

If rollback is needed, earlier release assets, including
[0.8](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.8),
remain available. The translation installer stores backups in the selected game
folder's `GFD-Backups` directory before changing files.

## Português (Brasil)

A 0.9 reúne Salto Quantum automático, progresso por distância, instalador
offline PT-BR, Reservas mais limpo e verificação de versões no lançador.

- Passaram **96 testes Python** e **56 JavaScript**.
- Quantum: **60 combinações** de navegador — três fases, dez tamanhos, PT/EN —
  com transições, dados ausentes/zerados, nomes longos, interrupção, prioridade
  de Artilheiro e retorno a Voo/Aproximação.
- Regressão dos modos anteriores: **90 combinações**, cinco modos, nove
  tamanhos e PT/EN. A indicação de última leitura permanece junto às reservas
  quando aplicável, mesmo sem o parágrafo explicativo.
- A primeira distância recebida do trecho observado é a referência da seta.
  Pacotes repetidos não a avançam. Ausência de distância oculta a seta;
  resfriamento conserva o último progresso sem forçar uma interrupção a 100%.
  Novo trecho, nave, assento ou alvo reiniciam a referência.
- A tradução é instalada nos testes somente em pastas de jogo sintéticas e
  temporárias. Foram verificados backups, preservação das outras opções,
  comentários/codificações/quebras de linha, instalação idêntica, jogo aberto,
  pacote danificado, falha de escrita, rollback, edição concorrente e destinos
  redirecionados. A cópia incluída tem **12.379.917 bytes**, com o SHA256 acima.
- Verificação de versões cobre comparação numérica, versões iguais/antigas,
  metadados inválidos/draft/prerelease, falta de downloads, timeout, limite do
  GitHub, consulta pública sem autenticação e abertura da página somente por
  clique. A instalação continua manual.
- Os EXEs Leve e Completa passam no autoteste com jogo simulado, incluindo o
  instalador nativo e os controles de atualização. Os recursos web coincidem
  com o fonte testado. As edições usam o mesmo EXE; Completa reutiliza os **251
  modelos** verificados, enquanto Leve contém **zero GLBs de naves**.

O [resumo em JSON](validation-0.9.json) registra os tamanhos e hashes finais.
`SHA256.txt` e `MODELOS-Completa.json` acompanham a release. Imagens identificadas
como telemetria simulada são exemplos da interface.

### Evidência LIVE e limites

Em um salto observado da Galaxy, a API real enviou TRAVELING, carregamento e
calibração 1.0, ETA e distância decrescentes. O pacote bruto omitiu destination,
embora o HUD enviado pelo usuário mostrasse Stanton–Pyro Jump Point. O Game.log
trouxe um ID numérico sem nome. O GFD exibe o nome quando recebido pela API.

As observações LIVE anteriores de escudos de uma/quatro faces permanecem no
[relatório da 0.8](validation-0.8.md). Transições quantum completas em LIVE,
comparação independente com o Viewer oficial, cenários de escudos restantes e
tablet físico ainda são pendentes. Campo existente no SDK não comprova seu
envio por toda build/nave. A tradução é a cópia incluída, sem atualização online
nem garantia para futuras versões do jogo.

Os pacotes anteriores, incluindo a
[0.8](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/tag/v0.8),
continuam disponíveis. Antes de alterar os arquivos, o instalador guarda backups
em `GFD-Backups` na pasta do jogo selecionada.
