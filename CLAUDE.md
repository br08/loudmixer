# LoudMixer: regras do projeto

Amplificador de volume para Linux e Windows: até 200%, com soft-clip, por
aplicativo, dispositivo e canal. C++20, Qt 6 e CMake.

## Arquivos de trabalho

Cada arquivo tem uma função só. Em vez de repetir o conteúdo de um no outro,
aponte para ele.

| Arquivo | Função | Quando usar |
|---|---|---|
| [specs/spec.md](specs/spec.md) | O que construir e por quê | Leia antes de mudar um comportamento |
| [tasks/plan.md](tasks/plan.md) | Como construir, em fases | Leia para escolher a tarefa; marque `[x]` ao concluir |
| [RUBRIC.md](RUBRIC.md) | Critérios de aceite, em sim ou não | Responda antes de dar algo como pronto |
| [LIVING_MEMORY.md](LIVING_MEMORY.md) | Tentativas que falharam e por quê | Leia antes de escolher uma abordagem; registre assim que uma falhar |
| `tests/` | Testes automatizados (GoogleTest) | Mudam junto com o comportamento |
| `scratch/` | Rascunhos do agente, fora do Git | Todo arquivo temporário (crie a pasta se ela não existir) |

Para consulta: [docs/DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md) (arquitetura,
compilação, o que foi e o que não foi verificado, release) e
[packaging/windows/README.md](packaging/windows/README.md) (boost e instalador
do Windows). O [PLANO_LOUDMIXER.md](PLANO_LOUDMIXER.md) é o plano original,
guardado como histórico: não o atualize.

## Comandos

```bash
# Linux
cmake --preset linux-debug -DLOUDMIXER_WARNINGS_AS_ERRORS=ON
cmake --build --preset linux-debug
ctest --preset linux-debug

# Windows, a partir do WSL
tools/windows-dev.sh test      # compila e roda os testes
tools/windows-dev.sh           # compila e abre o app

# Interface com dados fictícios, sem áudio
./build-linux-debug/src/loudmixer --backend mock
```

- No WSL, a versão Linux controla só o som dos programas Linux. O volume do
  Windows só muda pela versão Windows.
- O app é de instância única: com um LoudMixer já aberto, a segunda execução
  só repassa o comando a ele e sai.

## Regras de código

- **Camadas:** a interface (`src/ui/`) nunca chama um backend direto; passa pelo
  `AudioSessionManager`. Código de áudio específico de um sistema fica em
  `src/backend/<sistema>/` ou `src/apo/`.
- **Sem Qt** em `src/backend/`, `src/apo/`, `GainProcessor`, `AudioTypes.h` e
  `IAudioBackend.h`: só a STL e a API do sistema.
- **Tempo real:** `GainProcessor::process` e `APOProcess` não alocam memória, não
  usam locks e não fazem I/O nem chamadas ao sistema. O APO (a DLL do boost)
  roda dentro do `audiodg.exe`: um erro ali afeta o áudio do Windows inteiro.
- **Som:** saída sempre dentro de ±1.0 e ganho entre 0 e 2.0. Trate os valores
  lidos da memória compartilhada do APO como não confiáveis.
- **Memória compartilhada:** mudou o layout de `SharedState`, aumente
  `kSharedVersion`.
- **Threads:** o callback de `subscribeToChanges` pode vir de qualquer thread, e
  nenhum dispara depois que `stop()` retorna. `setSystemBoost` bloqueia por
  segundos: chame fora da thread da interface. O contrato completo está em
  [IAudioBackend.h](src/core/IAudioBackend.h).
- **Link estático** na DLL do APO e no `loudmixer-apo-setup`: o `audiodg.exe` não
  encontra as DLLs do MinGW.
- **Versões mínimas:** Qt 6.4 e CMake 3.24 (3.25 para os presets). API mais nova
  só com verificação de versão.
- **Textos da interface:** em inglês no código, com `tr()`, ou
  `LM_TRANSLATE_NOOP` nos backends. A tradução entra no dicionário de
  [fill_pt_BR.py](tools/fill_pt_BR.py), nunca direto no `.ts`.
- **Estilo:** siga o `.clang-format`, mas só nas linhas que mudar. Formatar um
  arquivo inteiro altera linhas sem relação com a tarefa.
- **Idioma:** comentários, documentação, commits e PRs em português;
  identificadores em inglês.

## Só com autorização

- Enviar uma tag `v*`: publica uma release no GitHub.
- Rodar testes com `LOUDMIXER_LIVE_TESTS=1`: eles mudam volumes reais por alguns
  segundos.
- Rodar `loudmixer-apo-setup install` ou `uninstall`, ou instalar e desinstalar o
  app no Windows: altera o registro e interrompe o áudio do sistema.

## Git e documentação

- Uma branch `tipo/descricao` por mudança, com PR e squash na `main`. Títulos no
  formato Conventional Commits, em português: `fix(ui): …`.
- A CI roda em todo push e PR: Linux, instalação do `.deb` em cada distro
  atendida, Linux com ASan e UBSan, Windows, e atualização e desinstalação no
  Windows.
- O [README.md](README.md) é para quem usa o app; o
  [docs/DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md), para quem o desenvolve.
- A documentação descreve o estado atual e precisa fazer sentido para quem não
  acompanhou a conversa que a originou.
- Só escreva que algo foi verificado se foi de fato executado. O resto entra em
  "O que NÃO foi verificado", no docs/DESENVOLVIMENTO.md.
