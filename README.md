# Galaxy Flight Deck

Painel de instrumentos do Star Citizen para usar em um segundo monitor do PC.

## Download para Windows

**[Baixar Galaxy Flight Deck — Windows 64 bits](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases/download/v0.1.0-beta.1/Galaxy-Flight-Deck-Windows.zip)**

Versão de testes: **0.1.0-beta.1** · [Histórico e arquivos de verificação](https://github.com/felipecmendonca88-wq/galaxy-flight-deck/releases)

## Como usar

1. Baixe o ZIP e extraia a pasta **Galaxy Flight Deck**.
2. Abra **Galaxy Flight Deck.exe**. Não precisa instalar Python nem executar como administrador.
3. Na primeira configuração, o GFD habilita a telemetria no usuário do Windows. Feche completamente o Star Citizen e o RSI Launcher e abra novamente para aplicá-la.
4. O painel abre no navegador. Mova-o para o segundo monitor e pressione **F11**.
5. Mantenha a janela do GFD aberta durante o uso. O botão **Encerrar** fecha o servidor iniciado por ela.

Ao trocar de versão, feche primeiro o GFD antigo. Uma instância já em execução é reutilizada, então abrir outro EXE sem encerrá-la mantém o painel anterior.

## O que o painel mostra

- Instrumentos de voo e estados dos sistemas recebidos pela API local.
- Identificação automática da nave, modelo 3D e tema por fabricante.
- Fontes diferentes para números e rótulos, com alternativas locais.
- Assistências de voo, contramedidas e estados de armas conforme disponíveis.
- Painel pessoal a pé ou em EVA, com as leituras disponíveis do jogador.

## Disponibilidade das leituras

A API depende da build do jogo. Campos ausentes não significam zero nem desligado. O painel não lê a tela nem inventa munição, dano por peça ou intoxicação sem leitura. As paletas dos fabricantes são interpretações do GFD e estão marcadas como provisórias até validação com cockpit e build identificados. As poses e modelos são ilustrativos.

## Atualizações

**Nesta versão, o download e a troca são manuais. O atualizador automático ainda será implementado.** As próximas versões e suas mudanças aparecerão nesta página. Configurações e modelos em cache ficam separados do executável.

## Conexão local

O painel usa `http://127.0.0.1:8420/` e a telemetria do jogo em `127.0.0.1:2942`. Modelos adicionais são baixados do FleetYards e guardados em `%LOCALAPPDATA%\Galaxy Flight Deck\models`. Pacotes de telemetria e logs não são enviados ao FleetYards.

## Projeto e componentes

Projeto independente de fã, sem afiliação com a Cloud Imperium Games. Marcas e geometria pertencem aos respectivos titulares. Licenças e componentes de terceiros acompanham o ZIP. Este repositório distribui o programa e sua documentação; não contém o código-fonte do aplicativo GFD. O executável atual não possui assinatura digital de editor.
