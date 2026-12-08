# The Job Search Tracker (Google Sheet)

One sheet that the learner, Claude and Zapier all use. Template: `../assets/job-search-tracker.xlsx` (the README also links a Google Sheet to copy).

## Setting it up

1. Easiest: open the "Make a copy" link from the README and click **Make a copy**.
2. Or: Google Drive, New, File upload, choose `job-search-tracker.xlsx`, open it, then File, Save as Google Sheets.
3. Keep the name **Job Search Tracker** and the tab and column names as they are; the Zapier radars look for them.

## Tabs and columns

**Profile**: Field, Value (name, target roles, locations, experience, top skills, deal-breakers, links).

**Dream list**: Company, Why I want it, Careers page, Team I'd join, Priority (1 to 3), Job feed (RSS), Last Radar check.

**People** (filled by the Network Radar, or by Claude or the learner): Company, Name, Role, Type (Hiring manager, Peer, Recruiter), LinkedIn URL, X URL, Latest post or talk, Post link, Found by (Network Radar, Claude, Me), Date found, Stage (To follow, Following, Commented, Connected, Talking, Referred), Next step, Next step date.

**Jobs** (filled by the Job Radar, or the learner): ID, Date found, Company, Role, Link, Source (Job Radar, Alert email, Me), Score, Why it fits, Gaps, Status (New, Shortlisted, Preparing, Applied, Interview, Rejected, Offer), Applied date, Contact person, Notes.

**Messages**: Date, Person, Company, For (Pre-networking, Job #N), Channel (Comment, LinkedIn note, Email, X), Message, Sent? (Yes or No), Reply? (Yes or No).

## Rules when you update it

- Rows from the Job Radar arrive without an ID or Score. Give each new job the next ID in sequence when you score it. Never reuse an ID.
- **"#N" always means the job whose ID column is N**, never its rank in a list or its row number. Before you write to a Jobs row, check that its ID, Company and Role are the job you mean.
- Write dates as YYYY-MM-DD.
- Never delete rows. Change Status instead.
- **"Mark job #N applied"**: Status to Applied, Applied date to today.
- If you can't write to the sheet, show the exact rows to paste, in column order.
