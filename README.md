<div align="center">

<img src="assets/linkmover-icon.png" alt="LinkMover Universal Icon" width="112" />

# LinkMover Universal

**Realocação transacional de pastas com links simbólicos — mova dezenas ou centenas de gigabytes entre unidades sem reinstalar nada e com verificação SHA-256 bit-a-bit.**

[![.NET 10 LTS](https://img.shields.io/badge/.NET-10%20LTS-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Avalonia UI 12.1.4](https://img.shields.io/badge/Avalonia%20UI-12.1.4-8B44AC?style=for-the-badge)](https://avaloniaui.net/)
[![xUnit Tests](https://img.shields.io/badge/Tests-xUnit-4EDEA3?style=for-the-badge&logo=xunit&logoColor=0B1326)](tests/LinkMover.Core.Tests/LinkMover.Core.Tests.csproj)
[![GitHub Actions CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](.github/workflows/ci.yml)
[![Cross-Platform](https://img.shields.io/badge/Plataformas-Windows%20%7C%20Linux%20%7C%20macOS-4CD7F6?style=for-the-badge)](scripts/publish-all.ps1)

<br />

<img src="assets/linkmover-banner.png" alt="LinkMover Universal — Symlink Studio" width="100%" />

</div>

---

## O Poder do LinkMover

Quando o SSD principal (`C:\` ou `/`) lota, mover pastas manualmente quebra atalhos, launchers, IDEs, caches e pipelines que dependem de caminhos fixos.

O **LinkMover Universal** resolve isso na raiz do sistema de arquivos usando **Links Simbólicos (Symlinks) atômicos**:

1. **Os arquivos físicos saem do disco lotado** (ex.: seu NVMe principal `C:\`) e vão para uma unidade com espaço de sobra (ex.: `D:\` ou `/mnt/storage`).
2. **O caminho original permanece 100% transparente** para o Windows, Linux, macOS, jogos, compiladores, containers e scripts.
3. **Zero reinstalação, zero reconfiguração:** qualquer aplicativo que lê ou grava no caminho antigo passa a operar diretamente no novo disco sem perceber a mudança.

Aplicativo desktop multiplataforma construído em **.NET 10 LTS** com interface **Avalonia Fluent** (`LinkMover.App`) e núcleo independente de movimentação segura (`LinkMover.Core`).

---

## Casos de Uso Reais & Vantagens Concretas

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎮 Jogos &amp; Launchers</h3>
      <p><strong>Steam, Epic Games, Riot Client, Battle.net</strong></p>
      <p>Libere 80 GB–200 GB do SSD do sistema sem baixar novamente nem refazer configurações de mods e saves:</p>
      <ul>
        <li><strong>Origem:</strong> <code>C:\Program Files (x86)\Steam\steamapps\common\...</code></li>
        <li><strong>Destino:</strong> <code>D:\Games\...</code></li>
      </ul>
      <p>O launcher continua enxergando o jogo exatamente no diretório original, enquanto os dados residem no drive secundário.</p>
    </td>
    <td width="50%" valign="top">
      <h3>💻 Desenvolvimento &amp; Caches Pesados</h3>
      <p><strong>node_modules, .nuget, .gradle, Docker/WSL, Android SDK</strong></p>
      <p>Caches de build e SDKs consomem dezenas de gigabytes em caminhos padrão do usuário. Realoque sem quebrar IDEs ou pipelines locais:</p>
      <ul>
        <li><code>%USERPROFILE%\.nuget\packages</code> → <code>D:\DevCache\.nuget\packages</code></li>
        <li><code>%LOCALAPPDATA%\Android\Sdk</code> → <code>D:\SDKs\Android\Sdk</code></li>
        <li><code>C:\Projetos\App\node_modules</code> → <code>D:\DevCache\App\node_modules</code></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Modelos de IA &amp; Mídia Criativa</h3>
      <p><strong>Ollama, ComfyUI, HuggingFace, DaVinci Resolve, Premiere, Lightroom</strong></p>
      <p>Pesos de LLMs, checkpoints de difusão e caches de renderização 4K/RAW enchem qualquer NVMe rapidamente. Mova bibliotecas inteiras para um SSD/HDD secundário mantendo o caminho exato esperado pelas ferramentas:</p>
      <ul>
        <li><code>%USERPROFILE%\.ollama\models</code> → <code>E:\AI-Models\ollama\models</code></li>
        <li><code>%USERPROFILE%\.cache\huggingface</code> → <code>E:\AI-Models\huggingface</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Segurança Transacional Zero-Perda</h3>
      <p><strong>Pipeline SHA-256 bit-a-bit + Rollback Automático</strong></p>
      <p>Diferente de um simples <code>robocopy</code> ou arrastar-e-soltar manual, o <code>SafeMover</code> só substitui a pasta original após provar matematicamente que cada arquivo e diretório foi copiado sem corrupção — e mantém backup reversível até a validação final do symlink.</p>
    </td>
  </tr>
</table>

---

## Arquitetura de Segurança Transacional

<div align="center">
  <img src="assets/linkmover-architecture.png" alt="Pipeline de Realocação Segura em 5 Etapas do LinkMover" width="100%" />
</div>

### Segurança da operação

O núcleo [`SafeMover`](src/LinkMover.Core/SafeMover.cs) executa um protocolo estrito de 5 camadas antes de concluir qualquer realocação:

1. **Validação prévia de caminhos e bloqueios:** exige que a origem e a pasta pai de destino existam, bloqueando origem que já seja link/reparse point, links ou junções internos, raiz de unidade, destino existente e caminhos sobrepostos.
2. **Inventário e cópia controlada:** gera o inventário completo da origem (diretórios, quantidade, bytes e hashes **SHA-256** de cada arquivo) e copia a árvore para o destino.
3. **Verificação SHA-256 bit-a-bit:** recalcula o inventário do destino e compara caminhos, quantidade, tamanho e hashes SHA-256 contra o baseline original. Se houver qualquer divergência, a origem não é tocada.
4. **Troca atômica com backup reversível:** revalida a origem, permissões e conflitos no limite da transação, renomeia a origem para `.linkmover-backup-<guid>`, cria o link simbólico e valida o destino resolvido (`ResolveLinkTarget`).
5. **Limpeza segura ou rollback automático:** remove o backup somente após confirmar a integridade final do link e do destino; em caso de falha ou cancelamento, remove o symlink criado, restaura o backup para a origem e relata se algum artefato precisou ser preservado.

> [!IMPORTANT]
> - Feche os aplicativos que utilizam a pasta antes de iniciar, mantenha backup dos dados críticos e teste primeiro com pastas descartáveis.
> - A cópia não preserva necessariamente ACLs/permissões avançadas ou metadados específicos de cada plataforma; valide aplicativos críticos antes de usar em produção.
> - **Windows:** se o **Developer Mode** não estiver habilitado, o aplicativo solicita confirmação antes de reiniciar via **UAC** para criar o link simbólico.
> - **Linux / macOS:** permissões de usuário e políticas do filesystem podem restringir a criação de symlinks entre determinados pontos de montagem.

---

## Entregáveis

- `LinkMover.exe` e DLLs nativas de suporte na raiz (Windows x64).
- Pacotes por arquitetura em `releases/`.
- `LinkMover-source.zip` com código-fonte e instruções.
- `releases/SHA256SUMS.txt` com hashes SHA-256 dos pacotes gerados.
- Projeto construído em **.NET 10 LTS** e **Avalonia 12.1.4**.

---

## Estado de validação

- **Build da solução no Windows:** aprovado, zero avisos e zero erros.
- **Inicialização da GUI Windows:** aprovada.
- **Teste de inventário e rollback:** aprovado (coberto pela suíte xUnit em `tests/LinkMover.Core.Tests`).
- **Verificação de dependências vulneráveis do NuGet:** nenhuma vulnerabilidade conhecida nos pacotes atuais.
- **Cross-build Linux/macOS:** os pacotes Linux/macOS são publicados por cross-build no Windows e ainda precisam ser executados e testados em hardware/sistemas-alvo antes de serem considerados releases validados.
- **Assinatura digital:** o executável Windows atual não está assinado (`Authenticode: NotSigned`). Não existe promessa técnica de zero falsos positivos.

---

## Compilar

Neste workspace Windows, execute [`Build-LinkMover.bat`](Build-LinkMover.bat) ou utilize os comandos abaixo com o SDK local:

```powershell
.dotnet/dotnet.exe restore LinkMover.slnx
.dotnet/dotnet.exe build LinkMover.slnx -c Release
.dotnet/dotnet.exe run --project src/LinkMover.App/LinkMover.App.csproj
```

Para executar a suíte de testes:

```powershell
.dotnet/dotnet.exe test -c Release LinkMover.slnx
```

> [!NOTE]
> Em um novo ambiente, instale o **.NET 10 SDK** e utilize o comando `dotnet` normalmente. Os comandos acima não incluem a pasta `.dotnet` no pacote-fonte.

---

## Gerar pacotes

Execute o script PowerShell [`scripts/publish-all.ps1`](scripts/publish-all.ps1):

```powershell
./scripts/publish-all.ps1
```

O script gera pacotes *self-contained* (`PublishSingleFile=true`) para **`win-x64`**, **`linux-x64`**, **`osx-x64`** e **`osx-arm64`** na pasta `releases/` e atualiza automaticamente o arquivo `releases/SHA256SUMS.txt`. Cross-build não substitui teste no sistema-alvo.

---

## Redução de falsos positivos

- **Windows:** assinar cada release com certificado Authenticode válido, aplicar timestamp e manter identidade de editor consistente.
- **macOS:** assinar com Developer ID e notarizar pela Apple.
- **Linux:** distribuir pacotes adequados, checksums e metadados de release assinados.
- **Boas práticas:** manter dependências fixadas, builds rastreáveis, código transparente, sem packers/ofuscação e sem execução de código remoto.
- **Antivírus:** enviar falsos positivos ao fornecedor do antivírus para revisão; nunca contornar mecanismos de detecção.

> Assinatura Windows e notarização Apple dependem de certificados/contas que não foram fornecidos nesta execução.

---

## Governança & Agente Padrão

Este projeto adota oficialmente o [**Agent Master DevSecOps**](AGENT_README.md) (`git@github.com:ContalApps/agent-master-devsecops.git`) como suíte autônoma padrão de orquestração, segurança, QA e conformidade enterprise.

- Instruções ativas do agente: [`AGENTS.md`](AGENTS.md)
- Regras de engenharia: [`docs/ENGINEERING_RULES.md`](docs/ENGINEERING_RULES.md)
- Pipeline CI/CD & SAST: [`.github/workflows/ci.yml`](.github/workflows/ci.yml)
