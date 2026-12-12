# Gunner validation / Validação do Artilheiro — 0.1.0-beta.5

## English

The implemented Gunner interface is included in both Lite and Complete. This report separates actual API observations from simulated interface tests.

Real API observation: 60 packets reported `ACTOR_CREW_ROLE_GUNNER`, the Ironclad forward manned-turret seat, and two Shredder S3 weapons. The turret-specific message was empty; no ammunition, turret angles, or target data were provided. This does not establish full live validation of every UI transition or turret.

Validation passed: 43 JavaScript tests and 49 Python tests; five Gunner browser configurations (EN/PT at 1920×1080 and 1366×768, plus PT at 390×844) and five Approach regression configurations. Cases include role/seat switches, separate weapon power and readiness, unknown/omitted readings, large loadouts with scrolling, manufacturer changes, reduced-motion missile alerts, Gunner ↔ Approach ↔ Flight restoration, zero health, on-foot mode, disconnection, and a single shared WebGL ship scene.

The rebuilt executable and both packaged editions passed their self-tests against an isolated simulated gRPC server, including the GUNNER role, two weapons, and the new module asset hashes. Lite contains no ship GLBs; Complete contains 251 external GLBs. Both include the same new executable. ZIP integrity and SHA256 checks passed. See [package results](gunner-release-check.json) and [browser results](gunner-browser-results.json).

All images below are actual renders of the implemented UI with **simulated telemetry**, marked in the image. They are not images of live play or the generated design concept. The active missile warning is a separate simulated condition. Live comparisons of turret transitions and additional stations remain pending.

![English Gunner demonstration, 1920×1080](images/11-gunner-en-1920.png)

![English Gunner demonstration, 1366×768](images/13-gunner-en-1366.png)

## Português (Brasil)

A interface de Artilheiro implementada está incluída nas edições Leve e Completa. Este relatório separa observações reais da API dos testes simulados da interface.

Observação real: 60 pacotes informaram `ACTOR_CREW_ROLE_GUNNER`, o assento da turret dianteira tripulada da Ironclad e duas Shredder S3. A mensagem específica da turret estava vazia; não foram fornecidos munição, ângulos da turret ou dados de alvo. Isso não confirma a validação ao vivo de todas as transições ou turrets.

Passaram 43 testes JavaScript e 49 testes Python; cinco configurações de navegador do Artilheiro (PT/EN em 1920×1080 e 1366×768, além de PT em 390×844) e cinco da regressão de Aproximação. Os casos incluem trocas de função/assento, alimentação e prontidão separadas, leituras ausentes/desconhecidas, várias armas com rolagem, mudança de fabricante, alerta de míssil com movimento reduzido, restauração Artilheiro ↔ Aproximação ↔ Voo, saúde zero, modo a pé, desconexão e uma única cena WebGL compartilhada.

O executável recompilado e os dois pacotes passaram nos autotestes contra um servidor gRPC simulado e isolado, incluindo função GUNNER, duas armas e hashes dos novos módulos. A Leve não contém GLBs de nave; a Completa contém 251 GLBs externos. Ambas incluem o mesmo executável novo. Integridade dos ZIPs e SHA256 foram conferidos. Veja [resultados dos pacotes](gunner-release-check.json) e [resultados do navegador](gunner-browser-results.json).

As imagens são renderizações reais da interface implementada com **telemetria simulada**, identificada na captura. Não são capturas de jogo ao vivo nem a imagem conceitual gerada. O aviso ativo de míssil é uma condição simulada independente. A comparação ao vivo das transições entre turrets e de outras estações continua pendente.

![Demonstração do Artilheiro em português, 1920×1080](images/10-artilheiro-pt-1920.png)

![Demonstração do Artilheiro em português, 1366×768](images/12-artilheiro-pt-1366.png)

![Demonstração do Artilheiro em tela estreita](images/14-artilheiro-pt-390.png)
