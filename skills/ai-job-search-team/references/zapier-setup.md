# Zapier setup: the Network Radar and the Job Radar (free plan)

## Why Zapier (explain this to the learner)

- **It works when you don't, for free.** Claude can run tasks on a schedule only on its paid plans (Pro and up). Zapier runs on its own servers all day; on the free plan it checks for new data every 15 minutes, laptop on or off.
- **It writes straight into the Google Sheet**, so people and jobs are waiting as rows when the learner opens Claude.
- **No code, no server.** Describe a Zap in plain English and Zapier builds it. RSS is built in: one trigger can watch up to 10 feeds.
- **Free AI agents that can search the web**, which is how the Network Radar finds people.
- **Honest take**: it is one of the easiest free options today, not the only one (alternatives at the end).

Free plan limits at the time of writing (check zapier.com/pricing): Zaps have 100 tasks a month and two steps (one trigger, one action). Zapier Agents have a separate free allowance of 400 activities a month, up to 10 per run.

Prerequisite: the Job Search Tracker Google Sheet with its tab and column names unchanged.

## 1. Network Radar (Zapier Agent)

Once a day it takes one company from the Dream list (the one checked longest ago), finds 2 people there, and adds them to the People tab. Ten companies are checked about every 10 days.

1. Go to agents.zapier.com and create an agent called **Network Radar**.
2. Give it access to the **Job Search Tracker** sheet (find rows, create rows, update rows) and turn on web search.
3. Trigger: a schedule, once a day.
4. Paste these instructions:

```
You research one dream company per run for a job seeker and record the right people.
Stay within 10 activities per run. Use only public, professional information.
Never look for personal contact details. Never message, follow or comment on anyone.

1. In the "Dream list" tab, pick the company with the oldest (or empty) "Last Radar check".
2. Read the target roles from the "Profile" tab.
3. Do one web search for people at that company in teams that hire those roles:
   hiring managers, team leads, recent hires, tech recruiters, with public LinkedIn
   or X profiles, blog posts or talks. Prefer people active in the last 60 days.
4. Add up to 2 new people to the "People" tab: Company, Name, Role, Type,
   LinkedIn URL, X URL, Latest post or talk, Post link, Found by = "Network Radar",
   Date found = today, Stage = "To follow". Skip anyone already in the tab.
5. Set "Last Radar check" for that company to today.
```

5. Run it once and check the rows. Watch the activity count on the first few runs; if runs use too many, switch the schedule to every other day.

## 2. Job Radar (two-step Zap, built with Next Gen Zaps)

Watches up to 10 job feeds and adds each new job to the Jobs tab.

1. Collect feeds: for each dream company, a Google Alert for "<company> <target role>" with "Deliver to: RSS feed" (copy the feed link into the Dream list's "Job feed (RSS)" column). Add job boards that offer RSS feeds for a search, if any.
2. In Zapier, create a Zap by describing it:
   "When there is a new item in any of these RSS feeds, add a row to the Jobs tab of my Job Search Tracker Google Sheet with Date found, Company, Role and Link from the item, Source = Job Radar and Status = New."
3. Check the trigger: RSS by Zapier, **New Items in Multiple Feeds**, with the feed links.
4. Check the action: Google Sheets, **Create Spreadsheet Row**, worksheet Jobs.
5. Test with one item, then turn it on. Each new job uses 1 task; if 100 tasks a month runs out, remove the noisiest feed.

## Without Zapier (also free)

- **Network Radar**: once a week, ask Claude "Build my dream list" for companies not checked recently (`network.md`). Or build the same flow in Make or n8n.
- **Job Radar**: ask Claude each morning to read the portal alert emails in Gmail ("Pick my best jobs"); or a free RSS reader; or Google Apps Script (needs code); or n8n (free if hosted on a computer that is always on); or Make (free plan, more setup).
