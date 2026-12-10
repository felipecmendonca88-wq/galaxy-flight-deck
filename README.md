# Galaxy Flight Deck

**Projeto de Hiddan.**

**Seu painel de instrumentos do Star Citizen em uma segunda tela.**

O **Galaxy Flight Deck (GFD)** é um painel local, com interface em português, que acompanha a telemetria do Star Citizen. Durante o voo, reúne instrumentos, estados dos sistemas e uma visualização 3D da nave. A pé ou em EVA, muda automaticamente para as informações disponíveis do jogador.

Foi pensado para ficar aberto no navegador de um segundo monitor, com os principais números em destaque e uma identidade visual que acompanha o fabricante da nave.

**[Baixar para Windows 64 bits](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.1/Galaxy-Flight-Deck-Windows.zip)** · **[Ver versões e mudanças](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)**

Versão disponível: **0.1.0-beta.1**, uma versão de testes. O pacote é portátil e não exige instalar Python nem executar como administrador.

![GFD no modo nave: F7A Hornet Mk II, instrumentos, armas, contramedidas e assistências](docs/images/01-painel-anvil.jpg)

*Modo nave com tema Anvil. As quatro imagens deste README são capturas de demonstração com dados simulados, identificados nas próprias imagens. A apresentação pode variar conforme a versão e as fontes disponíveis no computador.*

## Como começar

### O que você precisa

- Um PC com Windows 64 bits e Star Citizen instalado.
- Uma versão do jogo que disponibilize a API local de telemetria.
- Um navegador com WebGL disponível para os modelos 3D.
- Um segundo monitor é recomendado para acompanhar o painel enquanto joga.
- Internet para baixar o programa e os modelos de nave que ainda não estejam incluídos ou em cache.

### Primeira execução

1. **[Baixe o ZIP do GFD](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.1/Galaxy-Flight-Deck-Windows.zip)** e extraia a pasta **Galaxy Flight Deck** para o computador.
2. Abra **Galaxy Flight Deck.exe**.
3. Na primeira configuração, o lançador habilita a telemetria para o seu usuário do Windows.
4. **Feche completamente o Star Citizen e o RSI Launcher**, incluindo o ícone do launcher próximo ao relógio. Abra o launcher novamente e entre no jogo para aplicar a configuração.
5. O painel abre no navegador. Mova a janela para o segundo monitor e pressione **F11** se quiser usar tela cheia.
6. Mantenha a janela do lançador do GFD aberta durante o uso. O botão **Encerrar** fecha o servidor iniciado por ela.

Se o navegador não abrir automaticamente, acesse **<http://127.0.0.1:8420/>** no mesmo computador.

A configuração inicial corresponde à variável de ambiente `GRPC_CLIENT_SERVER_ENABLED=true`, persistida somente para o usuário do Windows. Depois de aplicada, não é necessário refazer esse passo a cada abertura do painel.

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

- **Rumo**, com bússola e direção cardinal.
- **Velocidade vertical**, com indicação de subida ou descida.
- **Força G**.
- **Histórico de velocidade** dos últimos 60 segundos.
- **Reservas de hidrogênio e boost**.
- **Combustível quantum**, quando o jogo envia a leitura.
- Estados de voo disponíveis, como Coupled e trem de pouso.

Hidrogênio e boost mostram **—** antes da primeira leitura. Se o jogo deixar de enviá-los durante o uso da mesma nave, o último valor pode permanecer identificado como **ÚLTIMA LEITURA**. Sair do assento ou mudar de nave limpa essa referência.

O indicador **QDRV** informa o estado recebido do drive quantum. Ele não confirma, sozinho, uma viagem em quantum ou a travessia de um ponto de salto.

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

A vista superior é o padrão. Alguns modelos acompanham o pacote; os demais são baixados no primeiro acesso e reutilizados pelo cache local.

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

Sem leitura da atmosfera, o painel não presume que o ambiente é respirável. O indicador de intoxicação não está disponível nesta interface, pois a leitura correspondente não foi transmitida na instalação verificada.

## Conexão e compatibilidade

O GFD consulta a **API local de telemetria do Star Citizen** e atualiza a interface automaticamente. A conexão com o jogo é refeita quando necessário.

| Componente | Endereço ou pasta |
| --- | --- |
| Painel no navegador | `http://127.0.0.1:8420/` |
| Telemetria do jogo | `127.0.0.1:2942` |
| Cache dos modelos adicionais | `%LOCALAPPDATA%\Galaxy Flight Deck\models` |

A instalação utilizada na verificação foi a **LIVE, build 4.10.201.48085**. A disponibilidade da API e de cada leitura depende da versão do Star Citizen; atualizações do jogo podem mudar campos ou desativar a telemetria. Essa verificação não garante compatibilidade com todas as builds.

Campos ausentes não significam automaticamente zero, desligado ou ambiente seguro. Dependendo da seção, o GFD oculta a leitura, mostra **SEM LEITURA** ou identifica o último valor conhecido. Dados antigos expiram conforme o tipo de informação e o contexto do jogador.

## Problemas comuns

| Problema | O que verificar |
| --- | --- |
| O painel está aguardando conexão | Confirme que o jogo está aberto e que o Star Citizen e o RSI Launcher foram completamente reiniciados após a primeira configuração. A build também precisa disponibilizar a API. |
| O painel não abriu no navegador | Acesse `http://127.0.0.1:8420/` no mesmo PC e mantenha o lançador do GFD aberto. |
| O modo nave não aparece | Sente-se na nave e aguarde a identificação do assento e do veículo pela telemetria. |
| Um instrumento está ausente ou sem leitura | O jogo pode não estar enviando aquele campo. Isso não confirma um defeito ou valor zero na nave. |
| O modelo 3D não carregou | Verifique a internet no primeiro download, a disponibilidade do modelo e o suporte a WebGL. Use **Recarregar modelo** quando o botão aparecer. |
| Uma atualização parece mostrar o painel antigo | Encerre a instância anterior do GFD antes de abrir o novo executável. Uma instância já em execução é reutilizada. |

Para relatar um problema, **[abra uma issue](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/issues)** com a versão do GFD, a build do Star Citizen, a nave, o comportamento esperado e uma captura de tela, se possível. Remova informações pessoais antes de anexar arquivos.

## Atualizações

**A atualização é manual nesta versão. O atualizador automático ainda não está implementado.**

Consulte o **[histórico de versões](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)**, feche o GFD anterior, baixe o novo ZIP e extraia o pacote antes de abrir o novo executável. Os modelos adicionais em cache ficam separados do programa.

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

O Galaxy Flight Deck é um **projeto independente de fã, sem afiliação com a Cloud Imperium Games**. Geometria, marcas e nomes pertencem aos respectivos titulares.

O projeto utiliza componentes e referências da comunidade, incluindo **FleetYards / CIG** para os modelos de naves, **Three.js** para a visualização 3D, **SC Telemetry Deck** para o esquema de telemetria, **SCunpacked** para referências de classes e **MakeHuman Community** para os dados CC0 do avatar humano. As licenças e os componentes de terceiros acompanham o ZIP, nas pastas **Licencas** e **Terceiros**.

Este repositório publica os downloads, as imagens, as instruções e o histórico de versões. **O código-fonte do aplicativo GFD não faz parte deste repositório nem do pacote de download atual.**

