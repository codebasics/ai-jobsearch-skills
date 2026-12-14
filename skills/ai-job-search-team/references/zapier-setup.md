# Zapier setup: the Network Radar and the Job Radar (free plan)

## Why Zapier (explain this to the learner)

- **It works when you don't, for free.** Claude can run tasks on a schedule only on its paid plans (Pro and up). Zapier runs on its own servers all day; on the free plan it checks for new data every 15 minutes, laptop on or off.
- **It writes straight into the Google Sheet**, so people and jobs are waiting as rows when the learner opens Claude.
- **No code, no server.** Describe a Zap in plain English and Zapier builds it. RSS is built in: one trigger can watch up to 10 feeds.
- **AI steps that can search the web** (AI by Zapier), which is how the Network Radar finds people.
- **Honest take**: it is one of the easiest free options today, not the only one (alternatives at the end).

Limits at the time of writing (check zapier.com/pricing): the Free plan has 100 tasks a month and two-step Zaps. New accounts often start with a Pro trial, a good time to build and test everything. Zapier Agents are being folded into Zaps as "AI by Zapier" steps, billed in tasks, so build the Network Radar as a Zap.

Prerequisite: the Job Search Tracker Google Sheet with its tab and column names unchanged.

## 1. Network Radar (a Zap with an AI by Zapier step)

Once a week it takes one company from the Dream list, finds 2 real people there, and adds them to the People tab.

1. On the Zapier home page, describe it in plain English (change the sheet name and time zone to yours):

```
Every Monday at 8 am (my time zone), use an AI by Zapier step to find people at one of my dream companies.
Read the Dream list tab of my Google Sheet "Job Search Tracker". Pick one company, starting with priority 1, and skip any company already searched in the last 7 days (check Date found in the People tab).
Search the web for up to 2 real people at that company: a hiring manager in my target field, a recruiter, or someone recently hired in my target role.
Limit each run to 3 web searches and 3 page reads, and stop once you have 2 verified people. Skip anyone already in the People tab.
For each person, add a row to the People tab: Company, Name, Role, Type, LinkedIn URL, X URL, Latest post or talk, Post link, Found by = "Network Radar", Date found = today (YYYY-MM-DD).
Use only public information. If you can't find something, leave it blank. Never invent names or links. Never message or contact anyone.
Keep it to two steps: Schedule by Zapier and one AI by Zapier step.
```

2. Approve Zapier's plan. Start without the schedule, click **Run** once, and check the new rows (a run takes 2 to 5 minutes).
3. Check the task count on the run page. In our tests one run used about 50 tasks with the limits above (about 145 without them). Then add the weekly schedule. On the Free plan (100 tasks a month), run it once a month, or switch the schedule off and click Run when you want new people.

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
