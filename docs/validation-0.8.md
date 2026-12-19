# GFD 0.8 — Validation / Validação

Date / Data: 2026-12-19 UTC. Target / Alvo: **5.0.0-LIVE.13459838**.
Official SDK / SDK oficial: **sc-5.0.4**, commit `6142464dc436238ea2b69ba714de5605272742ea`.

## Automated checks / Verificações automatizadas

| Check / Verificação | Result / Resultado |
| --- | --- |
| Python `unittest discover -p test_*.py` | 78 passed / passaram |
| JavaScript `node --test tests/*.test.mjs` | 50 passed / passaram |
| Browser responsive suite | 90 combinations: five modes × nine sizes × PT/EN |
| Shield browser checks | 1/2/4 faces, unknown/zero, total only, no model, disconnect, 21:9, 9:21 and simulated tablet |
| Flight layout | No page or internal panel scrollbars at 1425×895, 1366×768 and 1920×1080 with full instruments, six weapons and twelve assist entries |
| Native tablet lifecycle | Close/reopen QR retains session; explicit disable and exit stop it; QR renderer failure retains address/password |
| Leve and Completa frozen self-tests | Passed, with an in-process gRPC simulator; same EXE and matching dashboard asset hashes |
| Complete model corpus | Same 251 GLBs as 0.7.2; every model checked against the previous published manifest and archive checksum |
| Secrets and archives | Game passphrase absent from browser API responses and static assets in simulated tests; no profile, credential files, game logs or GFD source in ZIPs |

Authentication tests distinguish missing/rejected credentials and unavailable service, avoid retrying a rejected passphrase, and exercise reconnection. Protocol tests cover partial packets, session/seat/ship reset, expiry, total independent of faces, all supported face counts, and one face reaching zero then recharging independently.

Os testes distinguem credencial ausente/rejeitada de serviço indisponível, impedem repetição da passphrase rejeitada e exercitam reconexão. Cobrem pacotes parciais, limpeza por sessão/assento/nave, expiração, total independente das faces, as três contagens suportadas e uma face zerando e recarregando sem alterar as demais.

## Real observations / Observações reais

The local LIVE game log identified environment `pub-sc-alpha-500-13459838`, but its header also reported `Build(13468618)` and FileVersion `5.0.205.33738`. This discrepancy remains unresolved; exact target-build certification is pending.

O log LIVE identificou o ambiente `pub-sc-alpha-500-13459838`, mas o cabeçalho também registrou `Build(13468618)` e FileVersion `5.0.205.33738`. A diferença não foi conciliada; a certificação da build alvo exata continua pendente.

- Authenticated connection to local TelemetryStream using the official descriptor was observed on foot and in ship seats. / Conexão autenticada com o descritor oficial foi observada a pé e em assentos de naves.
- F7A Hornet Mk II: one face at confirmed zero with omitted total, then total and face at 100%; deployed gear and speed readings were received. Seat exit cleared the ship view. / Uma face com zero confirmado e total omitido; depois total/face em 100%. Recebidos trem baixado e velocidade. Sair do assento limpou a nave.
- RSI Galaxy: four zero faces, then over 850 frames of slow charging up to at least 25.87962%. All four faces charged equally in that observation. / Quatro faces zeradas, seguidas de mais de 850 quadros de recarga lenta até pelo menos 25,87962%. As quatro tinham cargas iguais nessa observação.
- Zeus Mk II CL: telemetry reported one face with 38.810644%. GFD uses received count without changing it based on a catalog assumption. / A telemetria reportou uma face com 38,810644%. O GFD usa a contagem recebida, sem alterá-la por suposição de catálogo.

The user operated the game; no game-action RPCs were called. These observations were collected during development before the final 0.8 packaging. The final EXEs were tested with simulation, not certified through a new complete LIVE run.

O usuário operou o jogo; nenhum RPC de ação foi chamado. As observações foram coletadas durante o desenvolvimento, antes do empacotamento final 0.8. Os EXEs finais foram testados por simulação, sem uma nova rodada LIVE completa.

## Pending / Pendente

- Independent side-by-side comparison in the [official Viewer Raw Data](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/download/#using-the-telemetry-viewer) for speed, gear transition, seat changes and shield charging. The user reported Viewer reception, but that is not an independent comparison. / Comparação independente de velocidade, transição do trem, assentos e recarga no Raw Data. O usuário relatou recepção no Viewer; isso não equivale à comparação independente.
- Real two-face reception, individual-face discharge/recharge and a full retracted/deployed gear transition. / Recepção real de duas faces, descarga/recarga independente e transição completa do trem.
- A physical tablet, its actual network and elevated Windows Firewall approval. Browser tablet layouts were simulated. / Tablet físico, sua rede e autorização elevada real do firewall. Os layouts de tablet foram simulados no navegador.
- Exact LIVE build reconciliation described above. / Conciliação da identificação da build descrita acima.

Screenshots are labelled simulated telemetry. Schema availability alone is not evidence of LIVE data reception. No hull, new Quantum features or game commands were implemented in this update.

As imagens identificam telemetria simulada. A existência de campos no protocolo não prova recepção LIVE. Esta atualização não implementa casco, novos recursos Quantum nem comandos do jogo.
