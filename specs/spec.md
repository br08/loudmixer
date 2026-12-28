# Especificação do LoudMixer

O que o LoudMixer precisa fazer e por quê. Como e quando construir está em
[tasks/plan.md](../tasks/plan.md). Os códigos (R1, Q1, D1, A1) servem para citar
um item no plano, em issues e em PRs.

## Problema

Áudio gravado ou transmitido baixo continua baixo com o volume em 100%.

- **No Windows**, o volume para em 100%. Passar disso exigia instalar um cabo de
  áudio virtual de terceiros e trocar a saída padrão do sistema.
- **No Linux**, dá para passar de 100%, mas os picos são cortados secos e
  distorcem.

## Objetivo

Instalar o LoudMixer e aumentar o volume até 200%, só onde for preciso (um
aplicativo, um dispositivo ou um canal), sem programa de terceiros e sem
distorção agressiva.

## Requisitos

| | O app precisa | Por quê |
|---|---|---|
| R1 | Ajustar o ganho de 0 a 200% por aplicativo, por dispositivo de saída e por canal. A escala é de amplitude linear: 100% = 0 dB, 200% = +6 dB | É a função central: o som baixo quase nunca está em tudo ao mesmo tempo |
| R2 | Segurar os picos com soft-clip acima de 100% e acender um LED quando isso acontece. No Linux, vale para a rota Boost DSP | Sem soft-clip, o boost distorce; o LED mostra que o volume chegou ao limite |
| R3 | Ligar o boost do Windows com um botão por dispositivo. O ganho continua valendo com o app fechado | O volume do Windows não passa de 100% |
| R4 | Avisar, antes de ligar o boost, sobre a permissão de administrador, a pausa no áudio e os efeitos do fabricante que ligam junto | O som muda além do volume, e isso não pode parecer um defeito |
| R5 | Avisar quando o boost cai por fora do app e oferecer religar | Uma atualização de driver ou uma opção do Windows o desliga, e o controle continuaria em 200% sem efeito |
| R6 | Ficar na bandeja: fechar a janela só a esconde. O menu dá acesso a presets, *Silenciar tudo*, *Resetar ganhos*, *Iniciar com o sistema*, configurações e sair | Volume é um ajuste rápido, feito no meio de outra coisa |
| R7 | Salvar e aplicar presets com os ganhos de apps (pelo nome), dispositivos e canais | Situações que se repetem pedem os mesmos ajustes |
| R8 | Mudar volume e mudo sem abrir a janela: atalhos globais no Windows, comandos de terminal no Linux | O Wayland não permite atalho global; o comando pode ser associado a uma tecla no ambiente gráfico |
| R9 | Mostrar dispositivos e apps que aparecem ou somem sem precisar ser reaberto | Fones e apps entram e saem o tempo todo |
| R10 | Ter interface em português e em inglês | |
| R11 | Ser instalado por instalador ou ZIP no Windows e por `.deb` no Linux. Atualizar mantém o boost ligado; desinstalar devolve o áudio ao estado original | |

## Qualidade

| | Exigência | Por quê |
|---|---|---|
| Q1 | Nada toca mais alto que o pedido. O total por dispositivo para em 200%, e a saída nunca passa de ±1.0 | Volume alto inesperado é o pior erro possível aqui |
| Q2 | Em 100%, o processamento não altera o áudio | Quem não usa o boost não pode perder qualidade |
| Q3 | O LoudMixer nunca deixa o usuário sem som: fechar desfaz as rotas, abrir limpa o que sobrou de uma queda, e um dispositivo em que o boost não funciona volta a ser como era | No Windows, o boost roda dentro do processo que toca o áudio de todos os apps |
| Q4 | O caminho principal não soma latência. O Boost DSP do Linux, opcional, soma cerca de 40 ms | Atraso aparece em vídeos e jogos |
| Q5 | Só ligar e desligar o boost pede administrador; ajustar o ganho, nunca | O ajuste é feito várias vezes por dia |

## Decisões

| | Decisão | Motivo |
|---|---|---|
| D1 | No Windows, o boost é um efeito de sistema (APO) próprio. O cabo virtual fica como opção avançada | Dispensa programa de terceiros e troca da saída padrão. O cabo atende os dispositivos em que o APO não funciona |
| D2 | O boost é ligado por dispositivo, no app, e não em todos pelo instalador | Ligá-lo ativa também os efeitos do fabricante e muda o som ([#6](https://github.com/br08/loudmixer/issues/6)) |
| D3 | Para um app passar de 100%, o APO sobe até o maior ganho pedido, e os outros apps são atenuados para compensar | O APO aplica um ganho só à mistura do dispositivo ([#9](https://github.com/br08/loudmixer/issues/9)) |
| D4 | Um app que abre começa no volume que já tinha no Windows | Garante Q1 quando outro app está acima de 100% |
| D5 | No Linux, a libpulse é o backend padrão, e o PipeWire nativo é experimental | A libpulse atende PulseAudio e PipeWire (via `pipewire-pulse`) |

As decisões técnicas de compilação e bibliotecas estão em
[Desvios em relação ao plano](../docs/DESENVOLVIMENTO.md#desvios-em-relação-ao-plano).

## Fora de escopo

- macOS.
- Equalizador e efeitos além de ganho (reverb, compressor).
- Controle remoto, pela rede ou pelo celular.
- Plugins VST ou LV2.

## Questões em aberto

Esperam uma decisão de quem mantém o projeto.

| | Questão | O que se sabe |
|---|---|---|
| A1 | Quais distros o `.deb` atende? | O README promete Debian 12 e Ubuntu 22.04. O pacote da v0.1.0 não instala em nenhum dos dois, e o Ubuntu 22.04 traz Qt 6.2 e CMake 3.22, abaixo dos mínimos do projeto. **Recomendação:** gerar o pacote no Debian 12 e trocar o Ubuntu 22.04 pelo 24.04 no README |
| A2 | Qual licença o projeto usa? | O repositório é público e não tem licença. O Qt é usado sob LGPL, com link dinâmico |
| A3 | Qual certificado assina os binários do Windows, OV ou EV? | Assinar já está decidido; falta escolher e comprar ([#10](https://github.com/br08/loudmixer/issues/10)) |
| A4 | O botão de boost deve sumir nos dispositivos de cabo virtual? | Ele aparece, mas não tem utilidade neles ([#1](https://github.com/br08/loudmixer/issues/1)) |
| A5 | Vale oferecer um modo "somente LoudMixer", sem os efeitos do fabricante? | Evitaria a mudança de som ao ligar o boost, mas mexe na cadeia do driver e não foi testado ([#6](https://github.com/br08/loudmixer/issues/6)) |
| A6 | Quem pode escrever na memória compartilhada do APO? | Hoje, qualquer usuário autenticado do computador. A alternativa é só quem ligou o boost ([#11](https://github.com/br08/loudmixer/issues/11)) |
