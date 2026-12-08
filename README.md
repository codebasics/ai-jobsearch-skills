# AI Job Search Team (by Codebasics)

Build your own team of 5 job search agents in a day, 100% free.

⭐ **Star this repo** to get updates. It is our gift to learners, and it keeps improving.

## What you get

| | What | Runs on |
|---|---|---|
| Kit | **Job Search Tracker** Google Sheet + this **skill** | Google Sheets, Claude (or any AI) |
| Setup | An **ATS-friendly resume** and a **one-page HTML portfolio** | The skill + GitHub Pages |
| Agent 1 | **Network Radar**: finds the right people at your dream companies | Zapier (AI by Zapier step) |
| Agent 2 | **Job Radar**: catches new jobs from your job feeds | Zapier (two-step Zap) |
| Agent 3 | **Resume Tailor**: matches jobs and tailors your resume | Claude + this skill (free) |
| Agent 4 | **Portfolio Coach**: tunes your portfolio for each job | Claude + this skill (free) |
| Agent 5 | **Communication Coach**: pre-networking and job messages | Claude + this skill (free) |

**You stay in charge.** Nothing is sent without you. No scraping, no auto-messaging, only your real experience.

**Why a one-page HTML portfolio?** It is neater than a PDF, every project has live links, it opens on any phone, and you share it with one link.

## Quick start

1. **Copy the sheet**: [Job Search Tracker, Make a copy](https://docs.google.com/spreadsheets/d/1_CCENV6FSwT7RWcacIIYhMzCA1q-JNabymhPSrj5a_M/copy). Or import `skills/ai-job-search-team/assets/job-search-tracker.xlsx` into Google Sheets.
2. **Add the skill**:
   - **Claude app** (free plan works): download `ai-job-search-team-plugin.zip` from [Releases](../../releases), then in Claude go to Customize → Plugins → Add → Upload plugin, and choose the ZIP. Turn on the Google Sheets (or Google Drive) and Gmail connectors.
   - **Claude Code**: `/plugin marketplace add codebasics-all/ai-jobsearch-skills`, then `/plugin install ai-job-search-team@codebasics-job-search`.
   - **Other coding agents** (Copilot, Cursor, Codex, Gemini CLI and more): `gh skill install codebasics-all/ai-jobsearch-skills` (GitHub CLI 2.90 or later). `gh skill update` keeps it current.
   - **Any other AI chat**: paste `skills/ai-job-search-team/SKILL.md` and the files it mentions as instructions.
3. In Claude, say **"Set me up"**. It walks you through your profile, ATS resume, portfolio, dream list and the two Zapier radars.
4. Every day, say **"What should I do today?"**

## Why Zapier?

Claude can run tasks on a schedule only on its paid plans (Pro and up). Zapier does it on the free plan, on its own servers all day: on the free plan it checks your feeds every 15 minutes and writes people and jobs straight into your Google Sheet, laptop on or off. You set it up by describing it in plain English, RSS feeds are built in, and AI by Zapier steps can search the web. It is one of the easiest free options today, not the only one: the skill shows the free alternatives (Claude on its own, Make, n8n, Google Apps Script).

Free plan limits change, so check [zapier.com/pricing](https://zapier.com/pricing).

## Updates

The skill checks this repo's `VERSION` file and tells you when a new version is out. Claude app users: download the new plugin ZIP from Releases and upload it again. Coding agents: `gh skill update` or `/plugin update`.

## Repo layout

```
skills/ai-job-search-team/     the skill (SKILL.md, references/, assets/)
.claude-plugin/                Claude Code plugin and marketplace files
.github/workflows/release.yml  builds the ZIP for each release tag
VERSION, CHANGELOG.md
```

## Contributing (Codebasics team)

Change files under `skills/ai-job-search-team/`, bump `VERSION`, the version line in `SKILL.md` and `.claude-plugin/plugin.json`, add a line to `CHANGELOG.md`, then tag a release (`git tag v0.2.1 && git push --tags`) to publish a new ZIP.
