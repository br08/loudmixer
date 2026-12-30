# Memória viva: o que falhou e por quê

Leia a seção da área em que vai mexer antes de escolher uma abordagem. Quando
uma tentativa falhar, registre-a aqui antes de partir para a próxima.

- **Entra:** abordagem que parecia certa e falhou, com a causa.
- **Não entra:** tarefa pendente ([tasks/plan.md](tasks/plan.md)), decisão de
  produto ([specs/spec.md](specs/spec.md)) ou erro de digitação.
- Causa não confirmada é "causa provável".
- Se uma entrada deixar de valer, corrija ou apague.
- Dentro de cada seção, a mais recente vem primeiro.

```markdown
### O que não funciona (AAAA-MM-DD)

- **Resultado:** o que aconteceu, com a mensagem de erro
- **Por quê:** a causa
- **Use:** o que funciona no lugar
- **Fonte:** commit, issue ou comando que reproduz
```

As entradas de novembro de 2026 foram reconstruídas do histórico do Git, das
issues e dos comentários do código.

## Ambiente e compilação

### Rodar os testes com ASan no WSL sem desligar o ASLR (2026-12-28)

- **Resultado:** a compilação trava ao listar os testes, repetindo
  `AddressSanitizer:DEADLYSIGNAL` sem parar. É intermitente: 8 de 20 execuções do
  mesmo binário falharam.
- **Por quê:** o ASan do GCC 12 falha ao iniciar, dependendo dos endereços de
  memória que o kernel sorteia (ASLR). O código do projeto não tem culpa: sem o
  sorteio, 20 de 20 execuções passaram.
- **Use:** `setarch -R` antes do `cmake --build` e do `ctest`, como no
  [RUBRIC.md](RUBRIC.md) (G3).
- **Fonte:** Debian 12, GCC 12.2, kernel 6.18 do WSL2. A CI não é afetada.

### Compilar a versão Windows dentro de uma pasta do WSL (2026-11-12)

- **Resultado:** a compilação falha com a pasta de build em `\\wsl.localhost\...`.
- **Por quê:** esse compartilhamento não suporta *file locking*, que o `rcc` do Qt
  usa, e o `cmd.exe` não aceita um caminho de rede como pasta atual.
- **Use:** código no WSL e build em `%LOCALAPPDATA%\loudmixer-build`, como fazem
  os presets `windows-*`.
- **Fonte:** commit 2f88896 e
  [packaging/windows/README.md](packaging/windows/README.md).

## Empacotamento

### Ligar o auto-start por script para testar a atualização no Windows (2026-12-28)

- **Resultado:** o Microsoft Defender acusou `Behavior:Win32/Persistence.A!ml` no
  `loudmixer.exe` e pôs em quarentena o executável, o atalho, a entrada de
  auto-start e a chave de desinstalação. O instalador repôs tudo, menos a entrada.
- **Por quê:** causa provável: um script do PowerShell pôs um executável sem
  assinatura ([#10](https://github.com/br08/loudmixer/issues/10)) para abrir com o
  Windows. A detecção veio segundos depois.
- **Use:** ligue a opção pelo app. Assim, no mesmo computador, ligar e atualizar não
  geraram alerta. Confira os eventos 1116 e 1117 do Defender antes de concluir que o
  instalador perdeu a entrada.
- **Fonte:** log `Microsoft-Windows-Windows Defender/Operational`, Windows 11.

### Gerar o `.deb` num contêiner sem o `dpkg-dev` (2026-12-28)

- **Resultado:** o `cpack -G DEB` termina com sucesso, mas o pacote sai sem o campo
  `Depends`. Ele passaria no `apt-get install -s` de qualquer distro, e o app não
  abriria por falta do Qt. O único sinal é o aviso `Using only user-provided
  dependencies because dpkg-shlibdeps is not found`.
- **Por quê:** o `dpkg-shlibdeps`, que descobre as dependências, vem no `dpkg-dev`.
  A imagem `debian:12` não o traz, e o `g++` instalado com
  `--no-install-recommends` também não.
- **Use:** instale o `dpkg-dev` e confira o resultado com
  `dpkg-deb -f <pacote> Depends`, como faz o job `linux` do
  [ci.yml](.github/workflows/ci.yml).
- **Fonte:** contêiner `debian:12`, CMake 3.25.1.

### Gerar o `.deb` no Ubuntu 24.04 para distros mais antigas (2026-12-28)

- **Resultado:** o pacote da v0.1.0 não instala no Debian 12. Ele pede
  `libc6 (>= 2.38)`, `libqt6core6t64` e `libpipewire-0.3-0t64`, que não existem
  lá.
- **Por quê:** o CPack tira os nomes e as versões das dependências do sistema onde
  o pacote é gerado, e a CI usava o `ubuntu-24.04`.
- **Use:** gere o pacote na distro mais antiga que ele deve atender. Gerado no
  Debian 12, ele pede `libc6 (>= 2.34)` e instala no Debian 12 e 13 e no Ubuntu
  24.04 e 26.04.
- **Fonte:** `dpkg-deb -f loudmixer_0.1.0_amd64.deb Depends` e
  `apt-get install -s ./loudmixer_0.1.0_amd64.deb`.

### Gerar o `.deb` sem o utilitário `file` (2026-12-28)

- **Resultado:** o `cpack -G DEB` para com `CPackDeb: file utility is not available`.
- **Por quê:** o CPack usa o `file` para descobrir as dependências
  (`CPACK_DEBIAN_PACKAGE_SHLIBDEPS`), e nem todo Debian o traz instalado.
- **Use:** `sudo apt install file`.
- **Fonte:** Debian 12 sem o pacote `file`.

### Comentário com `;` em comandos NSIS dentro do CMake (2026-11-13)

- **Resultado:** o comando chega quebrado ao NSIS.
- **Por quê:** no CMake, `;` separa itens de lista.
- **Use:** comentários com `#`. O `CPACK_VERBATIM_VARIABLES ON` faz as barras
  invertidas e o `$` passarem sem alteração.
- **Fonte:** commit cba5033 e [Packaging.cmake](cmake/Packaging.cmake).

### Montar o instalador do Windows só com o `windeployqt` (2026-11-12)

- **Resultado:** o app instalado só abre em máquinas com o MSYS2 no PATH.
- **Por quê:** o `windeployqt` copia o Qt e o runtime do GCC, mas não as outras
  DLLs de que o Qt do MSYS2 depende (ICU, zstd, harfbuzz, freetype).
- **Use:** o passo com `file(GET_RUNTIME_DEPENDENCIES)`, procurando em `bin/` antes
  da pasta do MSYS2; na ordem inversa, o CMake acusa conflito.
- **Fonte:** commit 2f88896 e [Packaging.cmake](cmake/Packaging.cmake).

### `FILENAME_VARIABLE` em `qt_generate_deploy_app_script` (2026-11-12)

- **Resultado:** o Qt 6.12 não aceita mais o parâmetro.
- **Por quê:** ele foi trocado por `OUTPUT_SCRIPT` no Qt 6.5 e removido depois.
- **Use:** `OUTPUT_SCRIPT` a partir do Qt 6.5 e `FILENAME_VARIABLE` só no 6.4.
- **Fonte:** commit 2f88896 e [Packaging.cmake](cmake/Packaging.cmake).

## Boost no Windows

### Contar com a cadeia de efeitos do Realtek depois de reiniciar (2026-12-30)

- **Resultado:** depois de *Iniciar > Reiniciar*, o valor do EFX em `FxProperties`
  voltou ao original do fabricante, sem o LoudMixer. O app mostra "Boost removido",
  embora o APO tenha sido carregado e processado o som com o ganho salvo. O boost
  sumiu em duas de duas reinicializações.
- **Por quê:** não foi o `uninstall`, que apagaria o backup, e o backup continua no
  registro. Causa provável: o driver ou um serviço do fabricante restaura a cadeia
  ao iniciar o Windows, depois de o Windows já a ter lido.
- **Use:** ainda sem solução. Para testar, use *Reiniciar*: desligar e ligar com a
  Inicialização Rápida retoma o mesmo `audiodg.exe` e não reproduz a falha. A data
  de alteração da `FxProperties` não indica quando o LoudMixer saiu, porque a chave
  também é regravada quando um som começa ou para.
- **Fonte:** [issue #5](https://github.com/br08/loudmixer/issues/5).

### Reaproveitar objetos COM depois que o áudio reinicia (2026-11-13)

- **Resultado:** as chamadas ao enumerador e aos objetos de volume passam a falhar.
- **Por quê:** ligar ou desligar o boost reinicia os serviços de áudio do Windows,
  e os objetos criados antes disso ficam inválidos.
- **Use:** recrie-os, como fazem `resetDeviceCom` e a varredura do
  [WasapiBackend.cpp](src/backend/windows/WasapiBackend.cpp).
- **Fonte:** commit cba5033.

### Verificar o estágio logo depois de reiniciar o áudio (2026-11-13)

- **Resultado:** o MFX, que funcionava, foi reprovado, e o SFX foi escolhido.
- **Por quê:** depois do reinício, o dispositivo aparece antes de aceitar streams.
- **Use:** espere o stream abrir (até 10 s) e só reprove o estágio depois de 4 s de
  stream rodando sem o APO processar (`verifyProcessing`, em
  [ApoSetup.cpp](src/apo/ApoSetup.cpp)).
- **Fonte:** commit cba5033.

### Instalar o APO no estágio EFX de um fone Bluetooth (2026-11-12)

- **Resultado:** o boost não funciona, e nenhum erro aparece. O Windows cria só uma
  instância de descoberta (`InitializeForDiscoveryOnly=1`) e nunca monta o EFX
  durante a reprodução.
- **Por quê:** o estágio montado varia por dispositivo e driver, e nenhuma API diz
  qual será. Causa provável no fone testado: o driver Bluetooth não declara
  suporte ao EFX.
- **Use:** `loudmixer-apo-setup install --stage auto`, que tenta EFX, MFX e SFX e
  confere cada um com um stream silencioso.
- **Fonte:** [issue #7](https://github.com/br08/loudmixer/issues/7).

## Interface

### Botão com o texto "Boost 200%" (2026-11-13)

- **Resultado:** parecia que o boost já estava ligado, quando era o convite para
  ligar.
- **Por quê:** o texto não dizia se era uma ação ou um estado.
- **Use:** "Ligar boost" para a ação e "Boost ligado" para o estado.
- **Fonte:** commit cba5033.
