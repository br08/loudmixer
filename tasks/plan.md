# Plano de construção

Como construir o que a [spec](../specs/spec.md) pede, em fases.

- Uma tarefa vira `[x]` quando os critérios do [RUBRIC.md](../RUBRIC.md) que se
  aplicam a ela são todos "sim".
- **(manual)** precisa de uma pessoa num computador real.
- **(A2)** a **(A6)** esperam a resposta da questão em aberto de mesmo código na
  [spec](../specs/spec.md#questões-em-aberto).
- Os números com `#` são [issues do GitHub](https://github.com/br08/loudmixer/issues).

## Fases concluídas (v0.1.0)

| Fase | O que entregou |
|---|---|
| 0. Fundação | CMake para os dois sistemas, `IAudioBackend`, `MockBackend` e `GainProcessor` com testes |
| 1. Linux | Ganho por app, dispositivo e canal até 200%; rota Boost DSP; hot-plug |
| 2. Windows | Backend WASAPI, boost por APO próprio, cabo virtual como alternativa e instalador NSIS |
| 3. Experiência de uso | Presets, início com o sistema, LED de clipping, atalhos, português e inglês |
| 4. Estabilidade | Testes com sanitizers, hot-plug simulado e encerramento limpo |

O que ficou sem verificar está em
[docs/DESENVOLVIMENTO.md](../docs/DESENVOLVIMENTO.md#o-que-não-foi-verificado).

## Fase 5: `.deb` que instala onde o README promete

Vem primeiro porque o pacote com defeito já está publicado.

- [x] Definir as distros atendidas (decisão D6 da [spec](../specs/spec.md#decisões)).
- [x] Gerar o `.deb` na mais antiga delas: rodar o job `linux` do
      [ci.yml](../.github/workflows/ci.yml) num contêiner `debian:12`. O
      `release.yml` reaproveita esse job.
- [x] Conferir na CI, num contêiner de cada distro atendida, que
      `apt-get install -s ./loudmixer_*.deb` passa.
- [x] Corrigir o `HOMEPAGE_URL` do [CMakeLists.txt](../CMakeLists.txt): ele apontava
      para um repositório que não existe e aparece nos dados do pacote.
- [x] Atualizar a lista de distros no README, no docs/DESENVOLVIMENTO.md e no
      comentário do CMakeLists.txt, e incluir `file` e `dpkg-dev` nas
      dependências de compilação.
- [x] Publicar a v0.1.1.

**Pronto quando:** P1 a P5 do RUBRIC são "sim" para a v0.1.1.

## Fase 6: validar o boost em hardware real

É a etapa 5 da #1. Todas as tarefas são **(manual)**. Em cada dispositivo: ligar o
boost pelo app, conferir com `loudmixer-apo-setup status` e desligar.

- [x] Alto-falante Realtek com Dolby: a escolha automática deve cair no EFX (#7).
- [ ] No mesmo alto-falante: comparar o som em 100% antes e depois de ligar (#6) e
      conferir que desligar restaura o dispositivo.
- [ ] DAC USB.
- [ ] Saída HDMI.
- [ ] Conteúdo com DRM, no Edge e num app da Microsoft Store (#8).
- [ ] Chamada no Teams ou no Discord: as amostras passam pelo APO? (#3)
- [ ] Atualização de driver: o app avisa, mostra "Boost removido" e religa (#5).
- [x] Reiniciar o Windows com o boost ligado (W6): falhou no alto-falante Realtek,
      que perdeu o LoudMixer da cadeia de efeitos (#5).
- [ ] Suspender e hibernar: o som volta com o mesmo ganho.
- [ ] Horas de áudio contínuo mudando o ganho, sem falhas no som nem reinício do
      `audiodg` no log `Microsoft-Windows-Audio/Operational` (#2).
- [ ] Dois apps com ganhos diferentes, um terceiro abrindo e o LoudMixer fechando:
      nenhum pico de volume (#9).

**Pronto quando:** cada resultado, bom ou ruim, está na issue correspondente e no
docs/DESENVOLVIMENTO.md.

## Fase 7: tornar o boost do Windows mais robusto

- [ ] Manter o boost depois de reiniciar o Windows (#5). Primeiro, descobrir o que
      restaura a cadeia de efeitos do Realtek (por exemplo, com o registro de boot
      do Process Monitor) e se isso se repete em toda reinicialização. Só depois
      escolher a correção: religar exige administrador, então o app não consegue
      fazer isso sozinho no login. Uma opção é uma tarefa agendada que confira a
      cadeia a cada boot. Pronto quando o W6 do RUBRIC é "sim" no Realtek.
- [ ] Avisar quando o boost está ligado, mas sem efeito: há áudio tocando, e o
      `heartbeat` do APO não anda. Hoje o app só olha o registro e mostraria
      "Boost ligado" (#4, #5). Passa por `SystemBoostState`, `WasapiBackend`,
      `MockBackend` e `MixerWindow`.
- [ ] Criar um desligamento de emergência: um valor no registro, lido no
      `Initialize`, que faz o APO passar o áudio sem processar (#2). Passa por
      `ApoShared.h`, `LoudMixerApo.cpp` e `ApoTest.cpp`.
- [ ] Testar o `APOProcess` sob estresse no `ApoTest`: blocos de tamanhos variados,
      de 1 a 32 canais, NaN e infinito na entrada e ganho mudando no meio (#2).
- [ ] Se a Fase 6 confirmar que há apps fora do APO (modos RAW e Comunicações), não
      atenuar esses apps quando outro passa de 100% (#3, #9).
- [ ] Restringir a escrita na memória compartilhada **(A6)** (#11).
- [ ] Esconder o botão de boost nos cabos virtuais **(A4)** (#1).
- [ ] Criar o modo "somente LoudMixer" **(A5)** (#6).

**Pronto quando:** as seções Som e Boost no Windows do RUBRIC são "sim" num
dispositivo EFX e num MFX.

## Fase 8: distribuição

- [x] Manter o *Iniciar com o sistema* ao atualizar no Windows, inclusive a partir
      da 0.1.0 e da 0.1.1, e removê-lo só ao desinstalar. Passa por
      [Packaging.cmake](../cmake/Packaging.cmake) e pelo job `windows-install` do
      [ci.yml](../.github/workflows/ci.yml).
- [ ] Incluir o arquivo de licença e citá-la no README **(A2)**.
- [ ] Comprar o certificado **(manual)** **(A3)** e assinar na CI, com timestamp, o
      instalador, o `loudmixer.exe`, a `loudmixer_apo.dll` e o
      `loudmixer-apo-setup.exe` (#10).
- [ ] Gerar e testar o AppImage
      ([build-appimage.sh](../packaging/linux/build-appimage.sh)).
- [ ] Gerar e testar o Flatpak, com *Iniciar com o sistema* pelo portal Background.

**Pronto quando:** num Windows limpo, o SmartScreen não bloqueia o instalador e o
UAC mostra o nome do editor; no Linux, os dois pacotes abrem e controlam o volume.

## Fase 9: Linux

- [ ] Acabar com os estalos do Boost DSP usando um resampler adaptativo. Hoje, quando
      os relógios do sink virtual e do físico divergem, o excesso é descartado
      (`PulseBoostRoute::onRead`).
- [ ] Testar a reconexão depois de reiniciar o servidor de áudio.
- [ ] Testar o backend PipeWire nativo num servidor real e, com o resultado, decidir
      entre completá-lo (volume de hardware, Boost DSP e reconexão) e mantê-lo
      experimental.

**Pronto quando:** uma hora de áudio pelo Boost DSP toca sem estalos, e a seção
Backends do RUBRIC é "sim" no PulseAudio e no PipeWire.
