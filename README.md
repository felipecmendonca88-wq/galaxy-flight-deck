# Galaxy Flight Deck

**Projeto de Hiddan.**

> **Projeto de fã não oficial.** O GFD é desenvolvido de forma independente, sem afiliação, patrocínio ou aprovação da Cloud Imperium ou da RSI. Marcas, naves e outros elementos de Star Citizen pertencem aos respectivos titulares. Conheça o [site oficial do Star Citizen](https://robertsspaceindustries.com/).

> **Antes de baixar:** esta é uma versão experimental. A autorização específica para a integração de telemetria e a redistribuição dos modelos da edição Completa permanece pendente de confirmação. Veja [Direitos e permissões](#direitos-e-permissões). Os avisos desta página não substituem as autorizações aplicáveis.

**Seu painel de instrumentos do Star Citizen em uma segunda tela.**

O **Galaxy Flight Deck (GFD)** é um painel local, com interface em português e inglês, que acompanha a telemetria do Star Citizen. Durante o voo, reúne instrumentos, estados dos sistemas e uma visualização 3D da nave. A pé ou em EVA, muda automaticamente para as informações disponíveis do jogador.

Foi pensado para ficar aberto no navegador de um segundo monitor, com os principais números em destaque e uma identidade visual que acompanha o fabricante da nave.

## Downloads para Windows

| Edição | Tamanho do ZIP | Modelos de naves | Download |
| --- | --- | --- | --- |
| **Leve** | **20,3 MB** | **Nenhum incluído.** Baixa no primeiro uso de cada nave e reutiliza o cache. | **[Baixar Leve](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.3/Galaxy-Flight-Deck-Leve-Windows.zip)** |
| **Completa** | **728,6 MB** | **251 modelos** na pasta `Modelos`, ao lado do executável. | **[Baixar Completa](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.3/Galaxy-Flight-Deck-Completa-Windows.zip)** |

Escolha uma edição. As duas usam o mesmo programa, **sem modelos de naves dentro do EXE**. O avatar genérico do jogador, o catálogo, as fontes e a interface acompanham ambas. A Leve também exclui os 12 modelos que estavam incluídos na beta.1.

**[Ver versões e mudanças](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)** · **[Checksums dos ZIPs](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.3/SHA256.txt)** · **[Lista dos 251 modelos e hashes](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.3/MODELOS-Completa.json)**

Versão disponível: **0.1.0-beta.3**, uma versão de testes. O pacote é portátil e não exige instalar Python nem executar como administrador.

![GFD no modo nave: F7A Hornet Mk II, instrumentos, armas, contramedidas e assistências](docs/images/01-painel-anvil.jpg)

*Modo nave com tema Anvil. As quatro imagens deste README são capturas de demonstração com dados simulados, identificados nas próprias imagens. A apresentação pode variar conforme a versão e as fontes disponíveis no computador.*

## Como começar

### O que você precisa

- Um PC com Windows 64 bits e Star Citizen instalado.
- Uma versão do jogo que disponibilize a API local de telemetria.
- Um navegador com WebGL disponível para os modelos 3D.
- Um segundo monitor é recomendado para acompanhar o painel enquanto joga.
- Internet para baixar o programa. Na edição Leve, o primeiro uso de cada modelo de nave exige download; depois, ele é reutilizado do cache. Na Completa, os 251 modelos do catálogo acompanham o pacote.

### Primeira execução

1. Escolha **Leve** ou **Completa** na seção [Downloads para Windows](#downloads-para-windows) e extraia a pasta inteira. Na Completa, mantenha a pasta **Modelos** ao lado de **Galaxy Flight Deck.exe**.
2. Abra **Galaxy Flight Deck.exe**.
3. Na primeira configuração, o lançador habilita a telemetria para o seu usuário do Windows.
4. **Feche completamente o Star Citizen e o RSI Launcher**, incluindo o ícone do launcher próximo ao relógio. Abra o launcher novamente e entre no jogo para aplicar a configuração.
5. O painel abre no navegador. Mova a janela para o segundo monitor e pressione **F11** se quiser usar tela cheia.
6. Mantenha a janela do lançador do GFD aberta durante o uso. O botão **Encerrar** fecha o servidor iniciado por ela.

Se o navegador não abrir automaticamente, acesse **<http://127.0.0.1:8420/>** no mesmo computador.

A configuração inicial corresponde à variável de ambiente `GRPC_CLIENT_SERVER_ENABLED=true`, persistida somente para o usuário do Windows. Depois de aplicada, não é necessário refazer esse passo a cada abertura do painel.

## Idioma do painel

O lançador e o painel acompanham o **idioma de exibição do Windows**: inglês quando o Windows está em inglês, português nos demais casos. Nas configurações (⚙), escolha **Automático (Windows)**, **Português** ou **English**. A escolha manual do painel fica salva neste navegador.

## Como o GFD acompanha você

| Situação no jogo | Comportamento do painel |
| --- | --- |
| Sentado em uma nave identificada | Exibe os instrumentos da nave, sistemas, modelo 3D e tema do fabricante. |
| A pé | Exibe as leituras pessoais disponíveis e o avatar ilustrativo em pé. |
| Em EVA | Mantém o painel pessoal e usa a pose ilustrativa de EVA. |
| Saúde explicitamente igual a zero | Mostra o estado **SAÚDE ZERO** com o avatar deitado. Esse estado não distingue incapacitação de morte permanente. |
| Sem conexão ou sem estado suficiente | Exibe uma tela de espera, sem apresentar dados de demonstração como leituras reais. |

A seleção dos modos é automática. Ao sair do assento ou trocar de nave, o GFD descarta as leituras anteriores conforme o contexto para evitar misturar veículos.

## Instrumentos de voo

O modo nave dá destaque à **velocidade** e à **altitude**. Também apresenta, quando recebidos:

- **Altura de radar**, em um cartão separado da altitude principal, quando recebida.
- **Rumo**, com bússola e direção cardinal.
- **Velocidade vertical**, com indicação de subida ou descida.
- **Força G**.
- **Histórico de velocidade** dos últimos 60 segundos.
- **Reservas de hidrogênio e boost**.
- **Combustível quantum**, quando o jogo envia a leitura.
- Estados de voo disponíveis, como Coupled e trem de pouso.

Hidrogênio e boost mostram **—** antes da primeira leitura. Se o jogo deixar de enviá-los durante o uso da mesma nave, o último valor pode permanecer identificado como **ÚLTIMA LEITURA**. Sair do assento ou mudar de nave limpa essa referência.

O indicador **QDRV** informa o estado recebido do drive quantum. Ele não confirma, sozinho, uma viagem em quantum ou a travessia de um ponto de salto.

Quando a **altura de radar fica abaixo de 100 m** e o trem ainda não está completamente baixado, o indicador do **trem de pouso pisca vermelho**. O aviso cessa quando o trem está totalmente baixado ou a leitura sai dessa faixa. Em 100 m ele não dispara. Sem altura válida ou estado conhecido do trem, não há aviso; a altitude principal não substitui essa leitura.

A regra foi conferida com telemetria simulada. A leitura de radar ainda precisa ser comparada em voo na build instalada.

## Sistemas e assistências

### Sistemas da nave

O GFD apresenta os estados dos **motores, armas, escudos, refrigeração, radar, suporte de vida e drive quantum**. Cada sistema pode aparecer como ligado, desligado ou sem leitura, conforme a informação disponível.

Esta seção acompanha os estados informados pelo jogo. A versão atual não oferece alocação de pips de energia nem comandos para ligar ou desligar esses sistemas pelo painel.

### Assistências de voo

O painel acompanha Coupled, G-safe, ESP, Cruise, limitador de velocidade, assistências de proximidade e pouso, compensação de gravidade, estabilidade, compensação de vento, Core e modo de comando.

| Estado | Significado |
| --- | --- |
| **ATIVO** | O jogo informou o sinal de assistência ativa. |
| **EM ESPERA** | A assistência está habilitada, mas sem o sinal de ativa. |
| **DESATIVADO** | Os sinais recebidos indicam que a assistência está desabilitada e inativa. |
| **SEM LEITURA** | Não há informação suficiente para determinar o estado. |

Esses sinais podem continuar ativos com os motores desligados. Eles não comprovam que uma força esteja sendo aplicada à nave naquele instante.

## Armas, contramedidas e alertas

### Armas identificadas

Acima do modelo 3D, o painel agrupa as armas identificadas pelo nome e pela quantidade. Cada arma tem seu próprio indicador de alimentação, com estado **ON**, **OFF** ou desconhecido conforme a leitura.

Uma arma que deixe de aparecer temporariamente nos pacotes não é considerada destruída. A lista pode manter a identificação e indicar que seu estado atual é desconhecido. A API utilizada não fornece munição, integridade individual nem posição de montagem para essa visualização.

### Contramedidas

As quantidades restantes de **decoys** e **noise** aparecem ao lado do modelo 3D quando recebidas. São contagens, sem uma porcentagem ou capacidade máxima presumida.

### Radar, míssil e impacto

Os indicadores de **radar** e **míssil** aparecem na área 3D e acendem conforme os avisos transmitidos pelo jogo. O alerta de míssil pode ficar fixo ou piscar, de acordo com o estado recebido. Eles não informam identidade ou distância do atacante.

Quando a API transmite uma nova transição do indicador **HIT**, o modelo pode apresentar um breve flash vermelho. Esse efeito sinaliza o evento recebido: não mede o dano nem identifica uma peça atingida. Um impacto que o jogo não transmitir por esse indicador não produzirá o efeito.

## Modelo 3D da nave

O GFD identifica a nave pela classe interna informada pelo jogo, independentemente do nome personalizado que você deu a ela. O catálogo inclui **251 modelos GLB** provenientes do FleetYards / CIG.

Você pode:

- Arrastar o modelo para girá-lo.
- Usar a roda do mouse para aproximar ou afastar.
- Alternar entre as vistas **Perspectiva**, **Superior** e **Popa**.
- Ativar a rotação automática.

A vista superior é o padrão.

- **Leve:** não inclui nenhum arquivo de modelo de nave. Baixa o modelo quando a nave é identificada pela primeira vez e o guarda no cache.
- **Completa:** inclui os **251 modelos deste catálogo** na pasta `Modelos`, ao lado do executável. Esses arquivos são carregados localmente, sem download durante o uso.
- As duas edições reutilizam o cache existente. A Leve não apaga modelos já baixados. Na Completa, a pasta `Modelos` do pacote tem prioridade; se algum arquivo estiver ausente, o programa pode baixá-lo para o cache.
- Os modelos de naves ficam fora do executável nas duas edições. O avatar humano ilustrativo continua incluído.

O modelo é uma referência visual: não acompanha a atitude real da nave e não representa dano por peça. A existência de um modelo no catálogo não significa que ele tenha sido validado em todas as versões do jogo. Quando o arquivo não está disponível, o painel informa o problema e permite tentar carregá-lo novamente.

## Temas por fabricante

A identificação da nave também seleciona automaticamente as cores, os detalhes visuais e os perfis de fontes do painel.

Há temas para **RSI, ARGO, Gatac, Anvil, Aegis, Drake, Crusader, Origin, MISC, Mirai, Banu, Esperia, Tumbril, Consolidated Outland e Aopoa**. Prowler e Prowler Utility têm uma variação vermelha própria; classes desconhecidas usam o tema neutro.

As paletas são interpretações visuais do GFD e permanecem provisórias até validação com capturas de cockpit e identificação da build. As fontes usam alternativas locais quando a família preferida não está instalada. Os temas preservam o significado dos avisos e alertas.

### RSI / Galaxy

![GFD com o tema azul da RSI e modelo 3D da Galaxy](docs/images/02-tema-rsi.jpg)

### Gatac / Syulen

![GFD com o tema roxo da Gatac e modelo 3D da Syulen](docs/images/03-tema-gatac.jpg)

## Modo jogador: a pé e em EVA

Fora do assento da nave, o GFD apresenta as informações pessoais disponíveis:

- **Saúde e oxigênio**.
- **Frequência cardíaca e temperatura corporal**.
- **Alimentação e hidratação**.
- **Saldo em UEC**, quando informado.
- **Temperatura externa e gravidade**.
- **Condição respirável da atmosfera**, quando conhecida.
- **Pressão e radiação**, quando recebidas, com duas casas decimais e indicação de que as unidades ainda não foram validadas.

![GFD no modo jogador, com sinais vitais, avatar humano 3D e informações do ambiente](docs/images/04-modo-jogador.jpg)

O avatar humano 3D é genérico e ilustrativo. Suas poses acompanham os estados a pé, EVA e saúde zero; ele não reproduz a aparência do personagem, a armadura, lesões por membro ou a posição real do corpo. É possível arrastá-lo para girar e usar duplo clique para restaurar a vista.

Ao receber uma **diminuição de saúde**, o avatar pessoal pisca vermelho duas vezes durante um segundo e volta à cor normal. A primeira leitura, cura, pacotes repetidos e retorno após perda de sinal não disparam o efeito. Com movimento reduzido, o vermelho permanece fixo durante esse segundo.

Sem leitura da atmosfera, o painel não presume que o ambiente é respirável. O indicador de intoxicação não está disponível nesta interface, pois a leitura correspondente não foi transmitida na instalação verificada.

## Conexão e compatibilidade

O GFD consulta a **API local de telemetria do Star Citizen** e atualiza a interface automaticamente. A conexão com o jogo é refeita quando necessário.

| Componente | Endereço ou pasta |
| --- | --- |
| Painel no navegador | `http://127.0.0.1:8420/` |
| Telemetria do jogo | `127.0.0.1:2942` |
| Cache dos modelos baixados | `%LOCALAPPDATA%\Galaxy Flight Deck\models` |
| Modelos da edição Completa | Pasta `Modelos`, ao lado de `Galaxy Flight Deck.exe` |

A instalação utilizada na verificação foi a **LIVE, build 4.10.201.48085**. A disponibilidade da API e de cada leitura depende da versão do Star Citizen; atualizações do jogo podem mudar campos ou desativar a telemetria. Essa verificação não garante compatibilidade com todas as builds.

Campos ausentes não significam automaticamente zero, desligado ou ambiente seguro. Dependendo da seção, o GFD oculta a leitura, mostra **SEM LEITURA** ou identifica o último valor conhecido. Dados antigos expiram conforme o tipo de informação e o contexto do jogador.

## Problemas comuns

| Problema | O que verificar |
| --- | --- |
| O painel está aguardando conexão | Confirme que o jogo está aberto e que o Star Citizen e o RSI Launcher foram completamente reiniciados após a primeira configuração. A build também precisa disponibilizar a API. |
| O painel não abriu no navegador | Acesse `http://127.0.0.1:8420/` no mesmo PC e mantenha o lançador do GFD aberto. |
| O modo nave não aparece | Sente-se na nave e aguarde a identificação do assento e do veículo pela telemetria. |
| Um instrumento está ausente ou sem leitura | O jogo pode não estar enviando aquele campo. Isso não confirma um defeito ou valor zero na nave. |
| O modelo 3D não carregou | Na Leve, verifique a internet no primeiro download. Na Completa, confira se a pasta `Modelos` foi extraída ao lado do EXE. Verifique também a disponibilidade do modelo e o suporte a WebGL. Use **Recarregar modelo** quando o botão aparecer. |
| Uma atualização parece mostrar o painel antigo | Encerre a instância anterior do GFD antes de abrir o novo executável. Uma instância já em execução é reutilizada. |

Para relatar um problema, **[abra uma issue](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/issues)** com a versão do GFD, a build do Star Citizen, a nave, o comportamento esperado e uma captura de tela, se possível. Remova informações pessoais antes de anexar arquivos.

## Atualizações

**A atualização é manual nesta versão. O atualizador automático ainda não está implementado.**

Consulte o **[histórico de versões](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)**, feche o GFD anterior e baixe o novo ZIP da edição desejada. Extraia a pasta inteira antes de abrir o executável. Na Completa, mantenha `Modelos` junto ao programa. Os modelos baixados no cache continuam separados do pacote e podem ser reutilizados pelas duas edições.

O arquivo **SHA256.txt**, disponível junto ao download, permite conferir a integridade do ZIP. Ele não substitui uma assinatura digital de editor; o executável atual não possui essa assinatura.

## Funcionamento local e privacidade

O servidor do painel atende somente no próprio computador, em `127.0.0.1`. A versão atual foi preparada para uso local, sem acesso pela rede a partir de outro PC ou celular.

O GFD não captura a tela, não lê memória do processo e não injeta código no jogo. A habilitação da telemetria usa a configuração de ambiente do Windows, sem modificar arquivos do Star Citizen. Não há macros de jogo no painel.

Pacotes de telemetria e logs não são enviados ao FleetYards. Ao baixar um modelo novo, o serviço recebe a solicitação daquele modelo e os metadados normais de uma conexão HTTP. Modelos já incluídos ou em cache podem ser reutilizados sem novo download.

## Como remover

Feche o GFD e apague a pasta extraída. Se desejar, remova também o cache em `%LOCALAPPDATA%\Galaxy Flight Deck\models`.

Para desabilitar a configuração persistida de telemetria, execute no PowerShell:

```powershell
[Environment]::SetEnvironmentVariable('GRPC_CLIENT_SERVER_ENABLED', $null, 'User')
```

Depois, feche completamente o jogo e o RSI Launcher e abra novamente para aplicar a remoção.

## Projeto e créditos

**Autoria e criação do Galaxy Flight Deck: Hiddan.**

O crédito identifica a criação e a organização do painel GFD. Os modelos de naves, marcas, dados e componentes de terceiros conservam seus próprios titulares, créditos e condições de uso.

## Direitos e permissões

Conferência documental em **10 de dezembro de 2026**. As pendências abaixo não constituem uma declaração de infração nem uma certificação de conformidade.

| Item | Situação verificada |
| --- | --- |
| Telemetria do jogo | Não foi localizada autorização oficial específica para esta integração do GFD. A [FAQ de código de fãs da RSI](https://support.robertsspaceindustries.com/hc/en-us/articles/115013196127-Fandom-FAQ-Videos-writing-and-more) informa que ferramentas de fãs não são automaticamente autorizadas e podem estar sujeitas a medidas previstas nos termos. |
| Modelos de naves | Na **0.1.0-beta.3**, o EXE não contém modelos de naves. A Leve não inclui esses arquivos; a Completa distribui **251 GLBs externos ao EXE**. A permissão específica para redistribuir os modelos no GFD permanece não confirmada. A disponibilidade no FleetYards e a separação em outra pasta não comprovam esse direito. Consulte a [política de fãs da RSI](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ). |
| Imagens e identidade visual | As capturas mostram uma interface de fã com dados simulados. Modelos e marcas exibidos continuam pertencendo aos respectivos titulares; as imagens não demonstram endosso da CIG/RSI. A identificação comunitária nas próprias imagens ainda precisa ser revisada conforme a [política de fãs](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ). |

A existência técnica da API, os créditos e a distribuição gratuita não substituem uma permissão quando ela for exigida. O uso deve ser avaliado conforme os [Termos de Serviço](https://robertsspaceindustries.com/en/tos/) e a [EULA](https://robertsspaceindustries.com/en/eula). Esta página não promete ausência de sanções nem garantia jurídica.

## Componentes de terceiros

| Componente ou referência | Crédito, licença e material disponível |
| --- | --- |
| Modelos e catálogo de naves | [FleetYards](https://fleetyards.net/) / CIG e respectivos titulares. A permissão para redistribuir os modelos permanece pendente de confirmação. |
| Visualização 3D | Three.js e seus autores, licença MIT. Aviso em `Terceiros/vendor/THREE-LICENSE.txt` no ZIP. |
| Decodificação dos modelos | Draco e seus autores, licença Apache-2.0, incluída em `Terceiros/vendor/draco/LICENSE`. |
| Esquema de telemetria | [SC Telemetry Deck, de Sokren](https://github.com/Sokren/sc-telemetry-deck), distribuído upstream sob MPL-2.0. O arquivo `sc_extrait.desc` incluído foi conferido como idêntico ao upstream consultado. [Esquema legível](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/schema/sc_extrait.proto), [descritor](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/schema/sc_extrait.desc) e [licença dessa revisão](https://github.com/Sokren/sc-telemetry-deck/blob/2e307429786a830a991cdae64a26bfde86806012/LICENSE). Cópias do descritor e da licença acompanham o ZIP em `Terceiros/vendor`. |
| Avatar humano | Dados CC0 do MakeHuman Community; texto CC0 em `Licencas/MAKEHUMAN-CC0.txt`. |
| Referências de classes | [SCunpacked](https://github.com/StarCitizenWiki/scunpacked-data). |
| Ambiente e bibliotecas do executável | Python, Tcl/Tk, grpcio, protobuf e demais componentes têm seus avisos e licenças na pasta `Licencas` do ZIP. |

A licença MPL-2.0 preserva os direitos sobre as partes cobertas por ela, inclusive o acesso às fontes correspondentes. Isso não torna automaticamente todo o código próprio do GFD aberto. Consulte a [licença MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/) e seus [esclarecimentos](https://www.mozilla.org/en-US/MPL/2.0/FAQ/). Uma licença de software de terceiros também não concede, por si só, direitos sobre conteúdo da CIG.

Este repositório publica os downloads, as imagens, as instruções e o histórico de versões. **O código-fonte próprio do aplicativo GFD não faz parte deste repositório nem do pacote de download atual.** As fontes dos componentes de terceiros seguem suas respectivas licenças.
