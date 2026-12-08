# Changelog

## 0.2.3 (7 Dec 2026)
- New portfolio template, redesigned as a short analytics report: the name and a section index on the left, the best number set large (a before and after shows as a change), each project laid out as Problem, Result and Links with an optional `metric` number beside the title, experience and skills on the same grid, and light and dark mode both designed. Archivo and Source Serif 4, one green accent, no cards, gradients or scroll fades. Works on phones.
- The page is drawn from one `PORTFOLIO` data block. Claude copies the template and edits only that block (no HTML rewriting), so building or tailoring a portfolio uses far fewer messages on the free plan.
- Portfolio Coach ("Prepare job #N") edits only the data block: reorder projects, sharpen the headline or stat, move a skills group.
- GitHub Pages steps updated: Public repo named username.github.io, "uploading an existing file", upload index.html and the resume PDF.

## 0.2.2 (7 Dec 2026)
- "#N" always means the Jobs tab's ID column, never a rank. Claude checks ID, Company and Role before writing a row (fixes results written to the wrong job).
- If a job link can't be opened, Claude asks for the job description instead of scoring a similar listing.
- Dates are written as YYYY-MM-DD.
- Network Radar is now a Zap with an AI by Zapier step (Zapier Agents are moving into Zaps), weekly, with search limits. Tested prompt and task cost are in the Zapier setup.

## 0.2.1 (7 Dec 2026)
- "Set me up" reads the Profile and Dream list tabs first and only asks about what's missing.

## 0.2.0 (7 Dec 2026)
- New team: Network Radar (Zapier Agent), Job Radar (Zap), Resume Tailor, Portfolio Coach, Communication Coach.
- Tracker tabs: Profile, Dream list (with Job feed), People, Jobs, Messages. Follow-up columns removed.
- Pre-networking and job messages merged into the Communication Coach.
- "Why Zapier" and free alternatives added to the Zapier setup.

## 0.1.0 (7 Dec 2026)
- First draft: setup (ATS resume, portfolio, tracker), job scout, application builder, outreach, network, Zapier helpers.
