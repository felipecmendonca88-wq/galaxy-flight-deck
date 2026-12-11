# Changelog / Histórico de mudanças

[English](#english) · [Português (Brasil)](#português-brasil) · [README](README.md)

## English

### Unreleased — 2026-12-11

Automatic **Approach** implemented as a separate module in development. **Not included in the current 0.1.0-beta.3 downloads.** No release was created and no ZIP was replaced for this update.

- Added automatic entry below 150 m of valid radar height while descending in an identified occupied ship, with hysteresis retaining the module through 180 m inclusive.
- Added return to Flight above 180 m, on unavailable/expired radar, ship changes, seat exit, or disconnection. Reference altitude and previous-ship readings are never substitutes.
- Added the radar-height/vertical-speed instrument pair, full-width gear strip, secondary speed/altitude row, and smaller 3D view with existing controls. The Flight layout is restored on exit.
- Preserved the single independent landing gear warning strictly below 100 m. Known gear that is not fully down stays amber before that threshold; fully down and unknown states do not trigger it.
- Preserved manufacturer themes, active ship warnings, English/Portuguese localization, reduced motion, and responsive layout.
- Passed 39 JavaScript tests, 49 Python tests, and five browser configurations, including 1920×1080, 1366×768, and 390×844. Real-flight comparison remains pending.
- Published bilingual documentation, simulated screenshots, and a [validation report](docs/approach-validation.md).

Published package history remains available in [GitHub Releases](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases).

## Português (Brasil)

### Ainda não publicado em pacote — 11/12/2026

**Aproximação** automática implementada como módulo separado em desenvolvimento. **Ainda não incluída nos downloads atuais da 0.1.0-beta.3.** Nenhuma release foi criada e nenhum ZIP foi substituído nesta atualização.

- Entrada automática abaixo de 150 m de altura de radar válida, em descida, no assento de uma nave identificada; o intervalo de permanência mantém o módulo até 180 m inclusive.
- Retorno ao Voo acima de 180 m, com radar indisponível/expirado, troca de nave, saída do assento ou desconexão. A altitude principal e as leituras da nave anterior nunca são usadas como substitutas.
- Instrumentos grandes de altura de radar e velocidade vertical, faixa de largura inteira do trem, velocidade/altitude em linha secundária e modelo 3D menor com os controles existentes. O layout Voo é restaurado ao sair.
- Preservado o único alerta independente do trem estritamente abaixo de 100 m. Trem conhecido não totalmente baixado fica em âmbar antes desse limite; trem baixado e estado desconhecido não disparam o aviso.
- Preservados temas dos fabricantes, avisos ativos da nave, tradução PT/EN, movimento reduzido e layout responsivo.
- Aprovados 39 testes JavaScript, 49 testes Python e cinco configurações de navegador, incluindo 1920×1080, 1366×768 e 390×844. A comparação em voo real continua pendente.
- Publicados documentação bilíngue, capturas simuladas e [relatório de validação](docs/approach-validation.md).

O histórico dos pacotes publicados permanece em [GitHub Releases](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases).
