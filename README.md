# claude-job-scan

**An AI job-search agent built with Claude Code, MCP and plain Markdown.**
Every morning it scans public job boards and LinkedIn/Indeed email alerts, drops duplicates and over-senior roles *before* spending a single scraping credit, audits the best matches against several CV versions, and writes a ranked report you can act on in five minutes.

---

## Why it is interesting

- **Markdown-as-Code.** The whole agent is a single skill file (`.claude/skills/job-scan/SKILL.md`) plus three Markdown config files. No Python, no database, no framework: the business logic is readable, diffable and versioned like code, and any non-developer can change the rules.
- **MCP-native.** Data access goes through Model Context Protocol servers: [Firecrawl](https://www.firecrawl.dev/) for web scraping and Gmail for job alerts. Swap or add sources without touching the logic.
- **Multi-CV routing.** Each offer is scored against several CV profiles (e.g. `Product`, `Project`, `Consultant`, `Sustainability`) and the report tells you which CV to send.
- **FinOps by design.** Tokens and API credits are treated as a budget:
  - deduplication against a history file and seniority filtering happen **before** any scraping;
  - Firecrawl calls run in **batches of 2** (no rate-limit retries);
  - a hard cap of **15 detailed audits** per run;
  - LinkedIn pages behind a login wall are **never scraped** (clean URLs are rebuilt from the alert IDs instead), and blocked pages are never retried.

## Architecture

```mermaid
flowchart LR
    A[Public job boards<br/>jobup.ch, Indeed, career sites] --> C
    B[Gmail alerts<br/>LinkedIn / Indeed] -->|clean URLs rebuilt from IDs| C
    C[Deduplication<br/>& seniority filter] -->|new + relevant only| D
    D[Firecrawl<br/>batches of 2, max 15 audits] --> E
    E[Multi-CV scoring<br/>against profil_competences.md] --> F
    F[Daily report<br/>output/veille_du_jour.md]
    H[(historique_offres.md)] <-->|read / append| C
```

## Repository layout

```
.claude/skills/job-scan/SKILL.md      # the agent: steps, guardrails, output format
config/criteres_veille.example.md     # roles, locations, exclusions, seniority cap, report language
config/profil_competences.example.md  # one section per CV profile
config/historique_offres.example.md   # empty history table (deduplication)
examples/veille_du_jour.example.md    # sample report
output/                               # generated reports (git-ignored)
.mcp.json.example                     # MCP server configuration template
```

Your real `config/*.md`, `output/*.md`, `.mcp.json` and `.env*` files are git-ignored, so personal data and API keys never leave your machine.

## Getting started

**Prerequisites:** [Claude Code](https://docs.claude.com/en/docs/claude-code), Node.js (for `npx`), a [Firecrawl API key](https://www.firecrawl.dev/).

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/claude-job-scan.git
cd claude-job-scan
```

**2. Create your config and connect the MCP servers**

```bash
cp config/criteres_veille.example.md    config/criteres_veille.md
cp config/profil_competences.example.md config/profil_competences.md
cp config/historique_offres.example.md  config/historique_offres.md
cp .mcp.json.example .mcp.json
```

Edit the three `config/*.md` files with your own targets and CV profiles, then put your Firecrawl key in `.mcp.json`.

**Gmail is optional.** You can connect it in either of two ways:
- the native **claude.ai Gmail connector**, available inside Claude Code once enabled on your claude.ai account (then remove the `gmail` block from `.mcp.json`);
- a **local Gmail MCP server** declared in `.mcp.json` (template provided, requires your own Google OAuth credentials).

If you only want to scan public job boards, set `Gmail alerts: disabled` in `config/criteres_veille.md` and remove the `gmail` block.

**3. Run it from Claude Code**

```bash
claude
```

Then ask: *"Run the job scan"*. The report is written to `output/veille_du_jour.md`.

## Configuration highlights

All rules live in `config/criteres_veille.md`:

| Setting | Example | Effect |
|---|---|---|
| Seniority cap | `< 7 years` | Offers asking for 7+ years are excluded |
| Report language | `French` | Language of the generated report |
| Gmail alerts | `enabled` / `disabled` | Turns the email sources on or off |
| Exclusions | banking, `Head of`, `Director` | Filtered out before any scraping |

## Sample output

From [`examples/veille_du_jour.example.md`](examples/veille_du_jour.example.md) (fictional companies, French report):

> ### [8.5/10] Product Owner — Helvetia Mobility Lab (Genève | Anglais)
> - **Lien direct :** https://www.jobup.ch/en/jobs/detail/00000000-0000-0000-0000-000000000001/
> - **Chances d'entretien :** Élevées — **CV recommandé :** `Product`
> - **Pourquoi ça matche :** 3 ans de Product Owner avec gestion de backlog et rituels Scrum ; lancement d'un module B2B multi-pays proche du périmètre décrit.
> - **Point de vigilance / Bloquant :** Allemand « un plus » (pas bloquant) ; expérience mobilité/transport non mentionnée dans le CV.
>
> ### [6/10] AI Operations Analyst — Léman Data Partners (Lausanne | Anglais)
> - **Lien direct :** https://www.linkedin.com/jobs/view/0000000003/
> - **Chances d'entretien :** Moyennes — **CV recommandé :** `Consultant`
> - **Point de vigilance / Bloquant :** À vérifier manuellement (fiche LinkedIn non lisible via Firecrawl).

## Responsible use

The agent only reads **public** job pages and your **own** inbox, respects login walls and anti-bot checks (no bypass, no retries), and keeps request volume low. Check each job board's terms of use before scheduling it.

## License

[MIT](LICENSE)
