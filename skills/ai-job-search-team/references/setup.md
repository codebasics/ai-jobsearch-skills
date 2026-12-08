# First-time setup

Run these in order. Finish each step, show the result, then ask "Ready for the next step?". Most learners finish in about an hour.

## Step 1: The sheet (5 minutes)

The learner copies the **Job Search Tracker** Google Sheet from the link in the GitHub README ("Make a copy"), or imports `../assets/job-search-tracker.xlsx` into Google Sheets (see `tracker.md`). Ask them to turn on the Google Sheets or Google Drive connector in Claude so you can read and update it.

## Step 2: Profile (5 minutes)

**Read the sheet first.** Most learners fill the **Profile** and **Dream list** tabs before they talk to you (the sheet asks them to). Open the sheet with the connector, or ask them to paste the two tabs if no connector is on.

- If the Profile tab is filled: confirm it in 3 lines ("Here is what I have: ...") and ask **only** about fields that are empty or unclear. Do not ask questions the sheet already answers.
- If the Dream list tab is filled: use it in Step 5 and skip asking for companies.
- If both are empty: ask the questions below.

This saves the learner's time and their free-plan messages.

Ask these in one message (only the ones the sheet doesn't answer):

1. Target roles (up to 3), for example Data Analyst, Business Analyst, Analytics Engineer.
2. Locations, and whether remote or hybrid is fine.
3. Years of experience, and current or last role.
4. Top 8 skills and tools they can prove (projects, work, certificates).
5. Deal-breakers: notice period, company types to avoid, relocation.
6. Links: LinkedIn, GitHub, portfolio (if any).

Write the answers into the **Profile** tab (or give rows to paste).

## Step 3: ATS resume

Ask for their current resume (upload, paste or Google Doc). Follow `ats-resume.md`. The result is the **master resume**; every tailored resume starts from it.

## Step 4: Portfolio

If they have a portfolio link, review it with `portfolio.md` and suggest the top 3 fixes. If not, build one from `../assets/portfolio-template.html`. If they have no projects yet, say so kindly and point them to Codebasics' free portfolio webinar and free projects first; one real project beats a beautiful empty page.

## Step 5: Dream list

If the Dream list tab already has companies, use those. Otherwise ask for 5 to 10 companies they really want to work for, and why, and add them to the **Dream list** tab. For each, help them create a Google Alert for "<company> <target role>" delivered as an RSS feed and paste the feed link into the "Job feed (RSS)" column; the Job Radar watches these.

## Step 6: Zapier (the two radars)

Follow `zapier-setup.md`: the Network Radar finds people at the dream companies, the Job Radar catches new jobs. Both on Zapier's free plan. If the learner doesn't want Zapier, show the free alternatives at the end of that file.

## Finish

Summarise in 5 lines what is ready, and give them their first plan from `daily-routine.md`.
