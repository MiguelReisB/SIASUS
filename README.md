<!-- atualizado: 09/12/2026 - 19:27:12 -->

<h1 align="center">📊 DATASUS - SIASUS</h1>

<p align="center">
  <a href="https://github.com/MiguelReisB/SIASUS-DATASUS/actions/workflows/sync-datasus.yml"><img alt="GitHub Actions" src="https://img.shields.io/github/actions/workflow/status/MiguelReisB/SIASUS-DATASUS/sync-datasus.yml?label=GitHub%20Actions&amp;logo=githubactions&amp;style=for-the-badge&amp;logoColor=white"></a>
  <img alt="Última atualização" src="https://img.shields.io/static/v1?label=%C3%9Altima%20atualiza%C3%A7%C3%A3o&amp;message=09%2F12%2F2026%20-%2019%3A27%3A12&amp;style=for-the-badge&amp;color=blue">
</p>

Espelho **não oficial** dos arquivos do **Sistema de Informações Ambulatoriais do SUS (SIA)**, atualizado automaticamente todos os dias.

Evolução do [RenatoKR/SIASUS](https://github.com/RenatoKR/SIASUS), de onde vêm a ideia e a base do projeto, com duas diferenças:

- **Mais completo:** além do BPA e do BDSIA, traz também **FPO**, **APAC** e **RAAS**.
- **Mais leve:** os arquivos ficam nas [Releases](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/tag/arquivos), fora do histórico do Git, então clonar o repositório é rápido.

Fonte oficial: `ftp://ftp.datasus.gov.br/siasus/`

## Como baixar

**Um arquivo:** clique no nome nas tabelas abaixo ou abra o [Release](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/tag/arquivos).

> Os itens *Source code* do Release **não** contêm os arquivos do DATASUS. Pode desconsiderar.

**Tudo de uma vez, no Windows (PowerShell):**

```powershell
mkdir DATASUS; cd DATASUS
$ProgressPreference = 'SilentlyContinue'
$r = irm https://api.github.com/repos/MiguelReisB/SIASUS-DATASUS/releases/tags/arquivos
irm "$($r.assets_url)?per_page=100" | ForEach-Object { iwr $_.browser_download_url -OutFile $_.name -UseBasicParsing }
```

**Linux ou Mac:**

```bash
mkdir DATASUS && cd DATASUS
url=$(curl -s https://api.github.com/repos/MiguelReisB/SIASUS-DATASUS/releases/tags/arquivos | grep -o '"assets_url": *"[^"]*"' | cut -d'"' -f4)
curl -s "$url?per_page=100" | grep -o '"browser_download_url": *"[^"]*"' | cut -d'"' -f4 | xargs -n1 curl -LO
```

**Com o [GitHub CLI](https://cli.github.com) (após `gh auth login`):**

```bash
gh release download arquivos --repo MiguelReisB/SIASUS-DATASUS --dir DATASUS
```

## 🖥️ SIA - Sistema de Informações Ambulatoriais

Primeira instalação: rode o `INSTSIA` e depois o `SIA` mais recente.

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [SIA0610.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/SIA0610.exe) | 7.2 MB | 01/12/2026 |
| [INSTSIA0200.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/INSTSIA0200.exe) | 2.0 MB | 12/12/2019 |
| [versaominima.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/versaominima.txt) | 2 KB | 31/03/2023 |
| [procedimentosAjustesHabilitacoes160126.xls](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/procedimentosAjustesHabilitacoes160126.xls) | 84 KB | 20/01/2026 |
| [INSTALA.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/INSTALA.TXT) | 5 KB | 13/07/2020 |

## 📦 BPA - Boletim de Produção Ambulatorial

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [BPAMAG0501.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BPAMAG0501.exe) | 7.4 MB | 25/11/2026 |
| [BPA_LEIAME.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BPA_LEIAME.txt) | 67 KB | 25/11/2026 |

## 🗃️ BDSIA - Tabelas Nacionais

Nome do arquivo: `BDSIA` + AAAAMM + revisão (a, b, c...).

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [BDSIA202611a.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202611a.exe) | 9.7 MB | 12/11/2026 |
| [BDSIA202610b.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202610b.exe) | 9.9 MB | 12/11/2026 |
| [BDSIA202609c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202609c.exe) | 9.7 MB | 06/11/2026 |
| [BDSIA202608c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202608c.exe) | 9.3 MB | 06/11/2026 |
| [BDSIA202607c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202607c.exe) | 9.4 MB | 06/11/2026 |
| [BDSIA202606c.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDSIA202606c.exe) | 9.1 MB | 06/11/2026 |
| [bdsia_LERNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/bdsia_LERNOTAS.TXT) | 178 KB | 25/11/2026 |
| [BDNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/BDNOTAS.TXT) | 61 KB | 11/11/2026 |

## 💰 FPO - Programação Físico-Orçamentária

Primeira instalação: rode o `Instalador` e depois o `Atualiza` mais recente.

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [FPOMAG_Instalador_0100.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/FPOMAG_Instalador_0100.exe) | 6.1 MB | 10/06/2008 |
| [FPOMAG_Atualiza_0308.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/FPOMAG_Atualiza_0308.exe) | 3.5 MB | 21/11/2026 |
| [FPO_Leiame.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/FPO_Leiame.txt) | 72 KB | 21/11/2026 |

## 📋 APAC - Autorização de Procedimentos de Alta Complexidade

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [APACMAG_0404.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/APACMAG_0404.exe) | 2.0 MB | 23/11/2026 |
| [layout_Exportacao_APAC.pdf](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/layout_Exportacao_APAC.pdf) | 416 KB | 09/07/2026 |
| [apac_LERNOTAS.TXT](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/apac_LERNOTAS.TXT) | 97 KB | 23/11/2026 |

## 🏥 RAAS - Registro das Ações Ambulatoriais de Saúde

Primeira instalação: rode o `SETUP` e depois o `ATUALIZA` mais recente.

| Arquivo | Tamanho | Data no DATASUS |
|---|---|---|
| [RAAS3_SETUP_0300.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/RAAS3_SETUP_0300.exe) | 31.5 MB | 05/11/2026 |
| [RAAS3_ATUALIZA_0303.exe](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/RAAS3_ATUALIZA_0303.exe) | 4.4 MB | 11/11/2026 |
| [raas_lerNotas.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/raas_lerNotas.txt) | 21 KB | 08/05/2026 |
| [raas_leiame.txt](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/raas_leiame.txt) | 6 KB | 11/11/2026 |
| [Layout_Exportacao_RAAS.pdf](https://github.com/MiguelReisB/SIASUS-DATASUS/releases/download/arquivos/Layout_Exportacao_RAAS.pdf) | 67 KB | 05/11/2026 |

> Arquivos com o nome do sistema na frente (ex.: `APAC_LERNOTAS.TXT`) foram renomeados porque o DATASUS usa o mesmo nome em mais de um sistema.

## Créditos

- Ideia e base do projeto: [RenatoKR/SIASUS](https://github.com/RenatoKR/SIASUS).
- Tabela Unificada de Procedimentos: [RenatoKR/SIGTAP](https://github.com/RenatoKR/SIGTAP), outro espelho não oficial.
- Arquivos: Ministério da Saúde / DATASUS.

## Dados públicos

Os arquivos são públicos e mantidos pelo Ministério da Saúde. Este repositório apenas facilita o acesso para download.

---

Última atualização dos arquivos: **09/12/2026 - 19:27:12** (Brasília)
