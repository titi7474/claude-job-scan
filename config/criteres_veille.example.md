# Job search criteria (example)

> Copy this file to `config/criteres_veille.md` and adapt it. The real file is ignored by Git.

## Settings
- **Seniority cap:** `< 7 years` — exclude any offer requiring **7 years or more** of experience.
- **Report language:** `French` (change to `English`, `German`, … if you prefer).
- **Gmail alerts:** `enabled` (set to `disabled` to scan public job boards only).

## Target roles
- Product Manager / Product Owner (junior to mid-level)
- Project Coordinator / Project Manager
- Business Analyst / Operations Analyst
- AI Operations / Automation Specialist

## Keywords (French and English)
- product, produit, roadmap, backlog, go-to-market, GTM
- project coordination, gestion de projet, PMO
- analyst, analyse, reporting, process improvement
- automation, IA, AI operations, no-code

## Locations
- Geneva (GE) and canton of Vaud (VD), Switzerland
- Annecy and Haute-Savoie (74), France
- Remote or hybrid accepted if the employer is based in these regions

## Exclusions
- **Sectors:** banking, private banking, trading
- **Titles:** Head of, Director, VP, Senior Manager, Chief
- **Contract types:** internship, unpaid volunteer roles
- **Languages:** offers requiring German C1 or higher

## Public job-board URLs
| Board | URL | Site-specific settings |
|---|---|---|
| jobup.ch | `https://www.jobup.ch/en/jobs/?term=product%20manager&location=geneva` | `onlyMainContent: false`, `waitFor: 5000`, URL used as is |
| Indeed CH | `https://ch.indeed.com/jobs?q=project+coordinator&l=Gen%C3%A8ve` | default |
| Indeed FR | `https://fr.indeed.com/emplois?q=chef+de+projet&l=Annecy` | default |
| Example career site | `https://careers.example.com/jobs?location=geneva` | JS site: `waitFor: 5000` + scroll actions |
