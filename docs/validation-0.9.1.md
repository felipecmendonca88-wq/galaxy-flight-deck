# GFD 0.9.1 — Validation / Validação

## English

96 Python tests and 64 JavaScript tests passed. Browser checks passed for 60
quantum and 90 existing-mode layouts. Avatar checks cover 12 combinations of
language/profile/pose, saved browser preference and smaller screens. Front and
both side views were inspected in standing/EVA; skull vertices were checked
against the actual head surface in standing, EVA and rest poses. The female
bust is a surface morph; it is not applied to the skeletal mesh.

Both portable editions passed their frozen executable self-tests using a
simulated gRPC game. They share one EXE; served web hashes match the tested
source. SDK notices match the pinned source. ZIP integrity and all 251 Complete
model hashes were checked; Lite contains no ship GLBs. Private runtime files
are excluded and the source/packages were checked for credential leakage.
The gallery has 32 fresh demonstration images in English and Portuguese.

The official sc-5.0.4 SDK is used over local, read-only gRPC. GFD is an independent
fan project. Profile selection is manual: no sex/gender, appearance or limb
tracking is inferred from telemetry. The avatar is illustrative, not medical.
Packaged/screenshot checks use synthetic data; they do not claim a new LIVE
validation of every field. Earlier observed quantum destination omission and
remaining live shield/tablet validation limits are documented in the 0.9 report.

## Português (Brasil)

Passaram 96 testes Python, 64 JavaScript, 60 combinações quantum e 90 dos modos
existentes. Avatar: 12 combinações de idioma/perfil/pose, escolha preservada no
navegador e telas menores. Conferidas frente e duas laterais de pé/EVA; o crânio
foi comparado à superfície real da cabeça nas poses de pé, EVA e repouso.
O busto feminino altera a superfície, não a malha do esqueleto.

As duas edições passaram nos autotestes do executável empacotado, usando jogo
gRPC simulado. Compartilham o mesmo EXE; hashes web coincidem com o fonte e os
avisos do SDK com a origem fixada. Integridade dos ZIPs e hashes dos 251 modelos
da Completa conferidos; Leve não contém GLBs de nave. Arquivos privados de
execução foram excluídos e fontes/pacotes verificados contra vazamento de
credencial. Galeria com 32 capturas demonstrativas novas em inglês e português.

SDK oficial sc-5.0.4 por gRPC local, somente leitura. O GFD é independente de fã.
Escolha de perfil manual: não infere sexo/gênero, aparência nem posição dos
membros. Avatar ilustrativo, sem interpretação médica. Testes/capturas com dados
sintéticos não afirmam nova validação LIVE de todos os campos. Permanecem as
limitações de destino quantum e de testes LIVE de escudos/tablet da versão 0.9.

[Checksums and package results / Resultados e hashes](validation-0.9.1.json) ·
[Release notes / Notas](release-0.9.1.md) · [Prior validation / Anterior](validation-0.9.md)
