# TLMoto Telemetry · Como instalar

App de análise de telemetria da TLMoto, para Windows, macOS e Linux.

**Versão mais recente:** <https://github.com/vascocaetano14/tlmoto-telemetry-releases/releases/latest>

Não precisas de conta no GitHub. Em **Assets**, descarrega o ficheiro do teu sistema:

| Sistema | Ficheiro | Notas |
|---|---|---|
| Windows 10/11 (64 bits) | `tlmoto-<versão>-windows-x64.exe` | Instalador, com atalho no menu Iniciar e no ambiente de trabalho |
| Windows 10/11 (64 bits) | `tlmoto-<versão>-windows-x64.zip` | A mesma app sem instalar (ex.: PC sem permissões de administrador) |
| macOS 13 ou mais recente, Apple Silicon (M1 ou mais recente) | `tlmoto-<versão>-macos-arm64.dmg` | Ainda não há versão para Macs com processador Intel |
| Linux x86_64 | `tlmoto-<versão>-linux-x86_64.AppImage` | Um só ficheiro, sem instalar |

As versões marcadas **Pre-release** (ex.: `v0.3.0-rc1`) são de teste. Para o dia a dia usa a marcada **Latest**.

A app ainda não é assinada com um certificado pago. Por isso o Windows e o macOS avisam na primeira vez que a abres: é esperado, e os passos abaixo mostram como continuar.

## Windows

1. Abre o `.exe` que descarregaste.
2. Se aparecer **"O Windows protegeu o seu PC"** (SmartScreen): clica em **Mais informações** e depois em **Executar mesmo assim**.
3. Segue o instalador. Por omissão instala em `C:\Program Files\TLMoto Telemetry`.
4. Abre a app pelo atalho **TLMoto Telemetry**.

Sem instalar: descompacta o `.zip` para uma pasta à tua escolha e abre `bin\tlmoto.exe`.

Para atualizar, instala a versão nova por cima: o instalador remove a anterior primeiro. Para desinstalar: **Definições > Aplicações > TLMoto Telemetry > Desinstalar**.

Se o PC bloquear a app sem dar a opção **Executar mesmo assim** (ex.: **Smart App Control** ligado no Windows 11), usa o `.zip`. Se também for bloqueado, fala com quem lança as versões.

## macOS

1. Abre o `.dmg` e arrasta **tlmoto** para a pasta **Aplicações**.
2. Na pasta **Aplicações**, clica com o botão direito (ou Control + clique) em **tlmoto** e escolhe **Abrir**.
3. O macOS avisa que não consegue verificar o programador. Clica em **Abrir**.
   - No macOS 15 ou mais recente pode não aparecer o botão **Abrir**. Nesse caso fecha o aviso, vai a **Definições do Sistema > Privacidade e Segurança**, desce até à mensagem sobre o **tlmoto** e clica em **Abrir mesmo assim**.
4. Das vezes seguintes abre-se normalmente.

Se o macOS disser que a app **"está danificada e não pode ser aberta"**, corre isto no Terminal e volta a abrir:

```bash
xattr -dr com.apple.quarantine /Applications/tlmoto.app
```

## Linux

1. Dá permissão de execução ao ficheiro, no terminal:

   ```bash
   chmod +x tlmoto-*-linux-x86_64.AppImage
   ```

   (ou no gestor de ficheiros: botão direito > **Propriedades > Permissões > Permitir executar como programa**).
2. Abre-o com duplo clique ou com `./tlmoto-<versão>-linux-x86_64.AppImage`.

Se aparecer um erro sobre **FUSE**, instala o pacote `libfuse2` (Ubuntu 22.04: `sudo apt install libfuse2`; Ubuntu 24.04: `sudo apt install libfuse2t64`), ou abre sem FUSE:

```bash
./tlmoto-*-linux-x86_64.AppImage --appimage-extract-and-run
```

## Confirmar que o ficheiro chegou inteiro (opcional)

Cada versão traz o `SHA256SUMS.txt`, com a impressão digital de cada ficheiro. Compara-a com a do ficheiro que descarregaste:

| Sistema | Comando |
|---|---|
| Windows (PowerShell) | `Get-FileHash "$HOME\Downloads\tlmoto-<versão>-windows-x64.exe"` |
| macOS | `shasum -a 256 tlmoto-*-macos-arm64.dmg` |
| Linux | `sha256sum -c SHA256SUMS.txt --ignore-missing` |

## Que versão tenho?

Na app: **Ajuda > Sobre**. Mostra a versão instalada e o link para a mais recente.

## Problemas

Diz a quem lança as versões: o sistema e a versão dele, a versão da app e o que aparece no ecrã (uma captura ajuda).
