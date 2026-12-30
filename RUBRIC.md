# Critérios de aceite

Responda **sim** ou **não** a cada critério e guarde a evidência: a saída do
comando, o nome do teste ou o que foi observado.

- A seção **Geral** vale para toda mudança. As outras valem quando a mudança toca
  naquela área.
- Está pronto quando todas as respostas são **sim**.
- O que não foi verificado conta como **não**.
- Para aceitar um **não**, registre-o em "O que NÃO foi verificado"
  ([docs/DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md)) ou numa issue, e cite no PR.

## Geral

| | Critério | Como conferir |
|---|---|---|
| G1 | Compila no Linux sem avisos? | `cmake --preset linux-debug -DLOUDMIXER_WARNINGS_AS_ERRORS=ON` e `cmake --build --preset linux-debug` |
| G2 | Todos os testes passam no Linux? | `ctest --preset linux-debug` (os testes ao vivo aparecem como *Skipped*) |
| G3 | Os testes passam com ASan e UBSan? | Job *linux-sanitizers* da CI ou os comandos no fim desta página |
| G4 | Compila e passa nos testes no Windows? | Job *windows* da CI ou `tools/windows-dev.sh test` |
| G5 | O comportamento novo ou corrigido tem um teste que falha sem a mudança? | Desfaça a mudança e rode o teste |
| G6 | Tudo no diff serve à tarefa? | `git diff main` |
| G7 | O README e o docs/DESENVOLVIMENTO.md descrevem o comportamento atual? | Leitura |
| G8 | As abordagens que falharam estão no [LIVING_MEMORY.md](LIVING_MEMORY.md)? | Leitura |
| G9 | Os rascunhos ficaram só em `scratch/`? | `git status --short` |

## Som

Mudanças no `GainProcessor`, na divisão de ganho ou no caminho do áudio.

| | Critério | Como conferir |
|---|---|---|
| S1 | Em 100%, o áudio sai idêntico, bit a bit? | `GainProcessor.UnityGainIsBitExactPassthrough` |
| S2 | A saída fica dentro de ±1.0, mesmo com entrada acima disso? | `GainProcessor.OutputNeverExceedsFullScale` e `OverRangeInputIsClampedEvenAtUnity` |
| S3 | Com boost, o sinal abaixo de 0,8 continua linear? | `GainProcessor.BoostIsLinearBelowKnee` |
| S4 | Mudar o ganho durante o áudio é gradual, sem degrau? | `GainProcessor.GainChangesAreRampedAcrossTheBlock` |
| S5 | NaN, infinito e ganho negativo nunca geram saída fora de ±1.0? | `GainProcessor.NaNInputBecomesSilence` e, no Windows, `ApoTest.InvalidSharedValuesStayBounded` |
| S6 | `GainProcessor::process` e `APOProcess` seguem sem alocação, lock, I/O e chamada ao sistema? | Leitura do código |
| S7 | Nenhum app toca mais alto que o pedido, nem quando outro app abre? | `ApoRouteMathTest`; à mão, com dois apps tocando e um terceiro abrindo |

## Backends

| | Critério | Como conferir |
|---|---|---|
| B1 | Backends, APO, DSP e contratos seguem sem Qt? | `grep -rnE '#include\s*[<"]Q' src/backend src/apo src/core/GainProcessor.* src/core/AudioTypes.h src/core/IAudioBackend.h` não encontra nada |
| B2 | Uma mudança no `IAudioBackend` chegou ao `MockBackend` e a um teste? | `MockBackendTest` |
| B3 | Mudar o ganho do dispositivo preserva o balanço entre os canais? | `Fixture.DeviceGainPreservesChannelBalance` |
| B4 | Conectar e desconectar um dispositivo atualiza a lista sem reabrir o app? | `Fixture.HotplugDeviceRemovalDropsBoostRoute`; à mão, com um fone |
| B5 | Fechar o app com o Boost DSP ligado devolve o áudio ao dispositivo real? | À mão; depois, `pactl list short modules` não mostra `loudmixer_boost_` |
| B6 | Os testes contra o áudio real passam? (peça autorização) | `LOUDMIXER_LIVE_TESTS=1 ./build-linux-debug/tests/PulseBackendLiveTest` |

## Boost no Windows

De W3 em diante, só num Windows real e com autorização. A exceção é o job
*windows-install* da CI, que instala numa máquina descartável.

| | Critério | Como conferir |
|---|---|---|
| W1 | Se o layout de `SharedState` mudou, `kSharedVersion` aumentou? | Diff de [ApoShared.h](src/apo/ApoShared.h) |
| W2 | `loudmixer_apo.dll` e `loudmixer-apo-setup.exe` dependem só de DLLs do Windows? | `objdump -p <arquivo> \| grep "DLL Name"` |
| W3 | Com o boost ligado, o áudio passa pelo APO? | `loudmixer-apo-setup status default`, com som tocando |
| W4 | Desligar o boost devolve o dispositivo ao estado original? | `loudmixer-apo-setup list` igual antes de ligar e depois de desligar |
| W5 | Se nenhum estágio funciona no dispositivo, o `install` sai com o código 3 e o restaura? | `loudmixer-apo-setup install` num dispositivo assim |
| W6 | O ganho continua valendo com o app fechado e depois de reiniciar o Windows? | À mão, com *Iniciar > Reiniciar* (desligar e ligar com a Inicialização Rápida não conta). Depois do login, `loudmixer-apo-setup list` ainda mostra `LoudMixer` na cadeia, e o `status`, com som tocando, mostra o ganho de antes |
| W7 | O app avisa quando o boost cai por fora? | Desligue os aprimoramentos de áudio nas configurações do Windows |
| W8 | Atualizar mantém o boost e o *Iniciar com o sistema* ligados, e desinstalar restaura os dispositivos e remove a entrada de início, sem sobras? | *Iniciar com o sistema*: job *windows-install* da CI. Boost: instalador gerado, por cima da versão anterior |
| W9 | O teste contra o áudio real passa? | `WasapiApoLiveTest` com `LOUDMIXER_LIVE_TESTS=1` e o boost ligado |

## Interface

| | Critério | Como conferir |
|---|---|---|
| U1 | Todo texto novo tem tradução para o português? | `cmake --build --preset linux-debug --target loudmixer_lupdate` e `python3 tools/fill_pt_BR.py`, que termina com "0 pendentes" |
| U2 | A tela alterada foi conferida em português e em inglês? | App aberto com `--backend mock` |
| U3 | Nenhuma ação trava a janela? | O que leva segundos, como ligar o boost, roda fora da thread da interface |

## Publicação

| | Critério | Como conferir |
|---|---|---|
| P1 | A CI passou em todos os jobs no commit da tag? | `gh run list --branch main` |
| P2 | A tag é igual à versão do `project()` no CMakeLists.txt? | O `release.yml` falha se não for |
| P3 | O `.deb` instala em todas as distros prometidas no README? | Jobs *linux-install* da CI, com a mesma lista do README |
| P4 | O instalador do Windows funciona numa máquina sem o MSYS2? | À mão |
| P5 | As limitações conhecidas no README estão em dia? | Leitura |

## Rodar com ASan e UBSan (G3)

```bash
cmake -S . -B build-asan -G Ninja -DCMAKE_BUILD_TYPE=Debug -DLOUDMIXER_BUILD_APP=OFF \
    -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -fno-sanitize-recover=undefined" \
    -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
setarch -R cmake --build build-asan
setarch -R ctest --test-dir build-asan --output-on-failure
```

O `setarch -R` contorna uma falha do ASan ao iniciar; o motivo está no
[LIVING_MEMORY.md](LIVING_MEMORY.md).
