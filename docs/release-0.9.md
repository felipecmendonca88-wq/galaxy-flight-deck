# Galaxy Flight Deck 0.9

## Português (Brasil)

**Salto Quantum automático**, **tradução PT-BR**, **verificador de versões no lançador** e **Reservas mais limpo**.

- A tela quantum entra ao alinhar ou viajar, acompanha o resfriamento do mesmo
  salto e retorna ao Voo em IDLE/OFF ou ao perder a leitura. NAV ou QDRV ligados
  isoladamente não acionam a tela. Artilheiro mantém prioridade.
- Preparação mostra carregamento e calibração; viagem mostra destino, tempo e
  distância conforme recebidos. A seta avança pela redução da distância a partir
  da primeira leitura do trecho observado. Abrir durante o salto inicia a
  referência nesse ponto. Ausência de distância oculta a seta; interromper o
  salto não força 100%. Respeita movimento reduzido.
- **Tradução do jogo → Instalar tradução** instala a cópia PT-BR incluída,
  sem internet, com áudio em inglês. O usuário escolhe LIVE/PTU/outro canal e
  precisa fechar o Star Citizen. A tradução anterior e o user.cfg têm backup;
  outras configurações, comentários, codificação e quebras de linha são
  preservados. Uma instalação idêntica não reescreve os arquivos. Não há busca
  online de atualizações da tradução.
- O cartão Reservas prioriza valores e barras. Avisos de última leitura
  continuam junto ao valor quando aplicáveis.
- O lançador consulta a última release estável do GitHub em segundo plano ao
  abrir. **Verificar atualizações** repete a consulta; havendo versão mais nova,
  **Baixar nova versão** abre a página com os downloads Leve e Completa. A
  instalação é manual. Falta de rede ou limite do GitHub não impedem o uso do GFD.
- Preserva tablet, escudos, modelo 3D, temas do fabricante, PT/EN e os demais modos.

Leve e Completa usam o mesmo EXE Windows 64 bits. Leve baixa os modelos conforme
necessário; Completa inclui os mesmos 251 GLBs verificados da versão anterior.
Confira `SHA256.txt` e `MODELOS-Completa.json` na release.

**Limitação de destino:** na observação LIVE da Galaxy, o pacote bruto enviou
TRAVELING, carregamento, calibração, ETA e distância, mas omitiu o destino que
aparecia no HUD. O GFD mostra o nome somente quando a API o envia.

96 testes Python e 56 JavaScript passaram. Navegador: 60 combinações quantum e
90 combinações dos outros modos, além de transições e casos de ausência/zero.
Instalação da tradução é testada em pastas de jogo temporárias. Autotestes dos
pacotes usam jogo simulado; não representam uma validação LIVE de todos os campos.

## English

**Automatic quantum travel**, **offline PT-BR installer**, **launcher update checks**, and a
**cleaner Reserves panel**.

- Quantum view enters while aligning or traveling, follows cooldown for that
  trip, and returns to Flight on IDLE/OFF or unavailable readings. NAV/QDRV alone
  do not trigger it. Gunner keeps priority.
- Preparation shows spool and calibration. Travel shows the reported target,
  ETA and remaining distance. The arrow follows decreasing distance from the
  first sample of the observed leg. Opening mid-trip starts a new reference
  there. Missing distance hides the arrow; interrupted travel never forces 100%.
  Reduced motion is respected.
- **Game translation → Install translation** installs the included PT-BR copy
  offline, with English audio. Select LIVE/PTU/another game channel and close
  Star Citizen. The previous translation and user.cfg are backed up; unrelated
  settings, comments, encoding and line endings are preserved. Identical files
  are not rewritten. No online translation updater is included.
- Reserves focuses on readings and meters; applicable last-reading indicators
  remain next to their values. Tablet sharing, shields, 3D, manufacturer themes,
  PT/EN and existing modes are preserved.
- At startup, the launcher checks the latest stable GitHub release in the
  background. **Check for updates** repeats the check. When a newer version is
  ready, **Download new version** opens its Lite/Complete downloads page.
  Installation remains manual. Network and GitHub rate-limit errors do not block GFD.

Lite and Complete use the same 64-bit Windows EXE. Lite downloads models as
needed; Complete keeps the previous verified 251-GLB corpus. See `SHA256.txt`
and `MODELOS-Completa.json` in the release.

**Target limitation:** the observed LIVE Galaxy stream reported travel state,
spool, calibration, ETA and distance but omitted the target shown in the HUD.
GFD displays its name when the API sends it.

96 Python and 56 JavaScript tests passed, with 60 quantum browser layouts and
90 existing-mode layouts plus transition/missing/zero cases. Translation tests
use temporary game folders. Packaged self-tests use a simulated game and do not
constitute LIVE validation of every field.
