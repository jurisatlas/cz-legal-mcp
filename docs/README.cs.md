[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Čeština**

# Oficiální právní rešerše pro vašeho AI asistenta — Česká republika (`cz-legal-mcp`)

Tento bezplatný Model Context Protocol (MCP) server v režimu jen pro čtení propojuje vaši AI aplikaci (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) přímo se systémem e-Sbírka (`e-sbirka.cz`) a databázemi soudních rozhodnutí pro **Česká republika** (`rozhodnuti.justice.cz`, `nsoud.cz`, NSS, ÚS ČR).

**Zdarma & Open Source (MIT) · Pouze pro čtení z oficiálních portálů · Bez API klíčů · Nedotýká se osobních souborů · Odinstalace 1 kliknutím**

---

## Snadná instalace (Bez programování, bez ZIP)

> [!TIP]
> **Instalátor v 1 souboru (Bez rozbalování ZIP):** Stáhněte pouze jeden soubor níže a dvakrát klikněte — automaticky stáhne všechny potřebné soubory z GitHubu na pozadí a otevře vizuální průvodce. Celý ZIP (`<> Code` → `Download ZIP`) zůstává k dispozici volitelně.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/cz-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/cz-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Potřebujete více zemí? Použijte **[Jednotný instalátor pro více zemí (jurisatlas/cli)](https://github.com/jurisatlas/cli)** nebo **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Stáhněte 1 soubor:** Klikněte na odkaz Windows (`.bat`) nebo macOS (`.command`) výše (nebo volitelně na celý ZIP).
2. **Dvakrát klikněte ke spuštění:** Spouštěč automaticky stáhne aktuální soubory z GitHubu na pozadí a otevře průvodce.
3. **Připojení AI aplikací:** Zkontrolujte automaticky rozpoznané AI programy (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klikněte na **Install to Selected AI Clients** a restartujte AI aplikaci.

**Poznámka pro ChatGPT Desktop / Web & Claude Web:** Tyto aplikace využívají vzdálenou HTTPS MCP URL (`--transport streamable-http`, viz níže).

### Připojení přes MCP odkaz nebo JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `cz-legal-mcp` via `https://github.com/jurisatlas/cz-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `cz-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Zobrazilo se upozornění Windows SmartScreen nebo macOS Gatekeeper? (Normální a bezpečné)</b></summary>

- **Windows (SmartScreen):** Klikněte na **Další informace** → **Přesto spustit**.
- **macOS (Gatekeeper / Sequoia):** Otevřete **Nastavení systému → Soukromí a zabezpečení** a klikněte na **Přesto otevřít**.

</details>

**Bezpečnost & odinstalace 1 kliknutím:** Pracuje výhradně v režimu čtení z veřejných oficiálních portálů a nepřistupuje k osobním dokumentům. Pro odebrání znovu spusťte průvodce a klikněte na **Uninstall / Remove**.

---

## Vyzkoušejte hned: 3 ukázkové dotazy

1. > Ověř citaci `ECLI:CZ:NS:2024:21.CDO.123.2023.1 or 89/2012 Sb.` v oficiálních registrech pro Česká republika a shrň hlavní právní závěr.
2. > Vyhledej platnou legislativu a judikaturu pro Česká republika ke konkrétní právní otázce včetně oficiálních odkazů.
3. > Popiš soustavu soudů pro Česká republika ve třech stupních a najdi novější rozhodnutí krajských nebo vrchních soudů.

---

## Soustava soudů a oficiální zdroje

| Soudní stupeň | Zahrnuté soudy |
|:---|:---|
| **1. stupeň (86 Okresních soudů)** | 86 Okresní soudy (District Courts, plus Obvodní soudy in Prague & Městský soud in Brno) |
| **2. stupeň (8 Krajských a 2 Vrchní soudy)** | 8 Krajských soudů (Regional Courts) & 2 Vrchní soudy (High Courts in Prague and Olomouc) |
| **Nejvyšší soud, NSS a Ústavní soud ČR** | Nejvyšší soud (NS), Nejvyšší správní soud (NSS) & Ústavní soud ČR (NALUS) |

- **e-Sbírka Official Electronic Collection of Laws (e-sbirka.cz):** [https://www.e-sbirka.cz](https://www.e-sbirka.cz) (`e-sbirka.cz`, `zakonyprolidi.cz`, `psp.cz`)
- **Databáze rozhodnutí okresních, krajských a vrchních soudů (rozhodnuti.justice.cz) + NS / NSS / NALUS:** [https://rozhodnuti.justice.cz](https://rozhodnuti.justice.cz) (`nsoud.cz`, `nssoud.cz`, `usoud.cz`, `rozhodnuti.justice.cz`)

---

<details>
<summary><b>Technická dokumentace pro vývojáře (6 nástrojů MCP, 3 prompty, uvx, ruční JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Czechia. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Czechia, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Regional & High Courts (Krajské a Vrchní soudy), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Czechia. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Czechia citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/cz-legal-mcp/archive/refs/heads/main.zip cz-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/cz-legal-mcp/archive/refs/heads/main.zip cz-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "cz-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/cz-legal-mcp/archive/refs/heads/main.zip",
        "cz-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "cz-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/cz-legal-mcp/archive/refs/heads/main.zip",
        "cz-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Nejedná se o právní poradenství:** JurisAtlas slouží k právní rešerši. Vždy ověřujte znění předpisů v oficiálních sbírkách. Pouze `VERIFIED_OFFICIAL_RECORD` pochází z oficiálního API. ([MIT License](../LICENSE))
