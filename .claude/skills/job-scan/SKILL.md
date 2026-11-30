---
name: job-scan
description: Daily job-search scan. Collects new offers from public job boards (via Firecrawl) and optional LinkedIn/Indeed email alerts (via Gmail), removes duplicates and over-senior roles before spending any scraping credits, audits up to 15 offers against several CV profiles, and writes a ranked daily report to output/veille_du_jour.md. Use when the user asks to run the job scan, the daily job watch, or "veille emploi".
---

# Job Scan — daily job watch

Run the whole pipeline end to end without asking for confirmation between steps.
Write `output/veille_du_jour.md` and append to `config/historique_offres.md` directly.

## Inputs

| File | Role |
|---|---|
| `config/criteres_veille.md` | Target roles, keywords, locations, public job-board URLs, exclusions, **seniority cap**, **report language** |
| `config/profil_competences.md` | Summary of each CV profile (one section per profile name) |
| `config/historique_offres.md` | Registry of every offer already seen (deduplication source of truth) |

If `config/*.md` is missing, tell the user to copy the matching `config/*.example.md` file and stop.

Read these settings from `config/criteres_veille.md` before starting:
- **Seniority cap** (e.g. `< 7 years`): any offer requiring the cap or more is excluded.
- **Report language** (e.g. `French`): language used to write `output/veille_du_jour.md`.
- **Gmail alerts**: `enabled` or `disabled`. When disabled, or when no Gmail tool is available, skip steps 1.3 and 1.4 silently.

## Step 1 — Collection (limited volume)

### 1.0 Firecrawl technical rules (mandatory)
- **Never use `proxy: "stealth"`.** Always standard mode.
- **Rate limiting:** call Firecrawl in **batches of 2 URLs maximum in parallel**, never more than 2 at the same time.
- **Default options:** `onlyMainContent: true`.
- **Board-specific overrides:** apply the per-site settings listed in `config/criteres_veille.md`. Known cases:
  - `jobup.ch`: `onlyMainContent: false` + `waitFor: 5000`, no `actions`. Use the URL from the config **as is** (never change `category`, `term`, `location` parameters).
  - JavaScript-heavy career sites (SmartRecruiters, etc.): `onlyMainContent: true`, `waitFor: 5000`, `actions: [{"type":"wait","milliseconds":3000},{"type":"scroll","direction":"down"},{"type":"wait","milliseconds":2000}]`.
- **Pagination:** page 2 maximum per site (e.g. append `&page=2`).
- **Overwrite the report** with a single write; do not read the previous `output/veille_du_jour.md` first.

### 1.1 Targeted scan of public boards
Scrape only the public URLs listed in `config/criteres_veille.md`. Ignore any offer older than 7 days.

### 1.2 Deduplication filter (MANDATORY, before any detailed scraping)
- Compare every offer with `config/historique_offres.md`.
- Skip the offer if its URL **or** the pair [Company + exact Title] is already there.
- Append every new offer found today (with today's date) to the end of `config/historique_offres.md`, so it is never shown again.

### 1.3 Optional source — LinkedIn alerts via Gmail
- Use the Gmail tool with this strict query only: `from:jobalerts-noreply@linkedin.com newer_than:4d`.
- For each offer in those emails, extract title, company, location, and rebuild the clean public URL `https://www.linkedin.com/jobs/view/<ID>/` from the numeric ID inside the tracking link. **Never keep the tracking link.**
- Apply deduplication (1.2) and the exclusions of `config/criteres_veille.md` **immediately, before spending any Firecrawl credit**.
- Kept offers are appended to `config/historique_offres.md` like the others.

### 1.4 Optional source — Indeed alerts via Gmail
- Strict query: `from:donotreply@jobalert.indeed.com newer_than:4d`.
- For each offer, extract title, company, location and the unique `jk` identifier from the redirect link (`jk=<ID>`), then rebuild the clean URL `https://ch.indeed.com/viewjob?jk=<ID>` (or `fr.indeed.com`, matching the alert's domain).
- Apply deduplication and exclusions **before any Firecrawl call**.
- Kept offers are appended to `config/historique_offres.md`.

## Step 2 — Two-pass relevance audit

### Pass 1 — Quick triage (no scraping)
Discard offers that are outside the target locations, outside the target roles, contain an excluded keyword or sector, or have an over-senior title (`Head of`, `Director`, `VP`, `Senior Manager`, plus any title listed in the config).

### Pass 2 — Recruiter audit
For each remaining offer, compare the full job description with `config/profil_competences.md` (match French and English wording interchangeably).
- **Strict experience filter:** discard any offer requiring the seniority cap or more (from the config), unless it explicitly values entrepreneurial or freelance experience as equivalent.
- **Audit cap:** open in detail **15 relevant offers maximum per run, all sources combined** (public boards + Indeed).
- **LinkedIn offers:** never call Firecrawl on `linkedin.com/jobs/view/` URLs (login wall). Write them directly to the report with their clean URL, a provisional score based on the title, and the note *"Check manually (LinkedIn page not readable via Firecrawl)"*.
- **Anti-authwall guard:** if LinkedIn returns a login page (`authwall`) or blocks reading, **never retry**. Keep the offer with its direct link and the note *"Check manually (LinkedIn login wall)"*.
- **Indeed offers:** open the clean URLs with Firecrawl (`onlyMainContent: true`, no stealth, batches of 2). If Indeed returns an anti-bot check or an empty page, **do not retry**: keep the offer with its direct link and the note *"Check manually"*.
- If no new offer matches, open no detailed page and write only "No relevant new offer today" (in the report language).

## Step 3 — Report `output/veille_du_jour.md`

Write (or overwrite) the report in the configured language, ranked from most to least relevant. Use exactly this structure for each offer:

```markdown
### [Score /10] Job title — Company (Location | Posting language)
- **Direct link:** [exact extracted URL — never invent a link]
- **Interview chances:** High / Medium / Low — **Recommended CV:** `<profile name from profil_competences.md>`
- **Why it matches:** 2 precise points of the candidate's background that answer the need.
- **Watch-out / Blocker:** flag clearly any strict requirement the candidate lacks (e.g. German C1, specific degree).
```

When the report language is French, translate the labels: `Lien direct`, `Chances d'entretien` (Élevées / Moyennes / Faibles), `CV recommandé`, `Pourquoi ça matche`, `Point de vigilance / Bloquant` (see `examples/veille_du_jour.example.md`).

## Guardrails summary
- Deduplicate and filter **before** scraping (credits and tokens are only spent on new, relevant offers).
- Max 2 parallel Firecrawl calls; no stealth proxy; page 2 max.
- Max 15 detailed audits per run.
- Never scrape LinkedIn job pages; never retry a login wall or anti-bot page.
- Never invent a URL; always rebuild clean URLs from IDs, never keep tracking links.
- Never write secrets (API keys, tokens, email addresses) into any Markdown file.
