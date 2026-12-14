# One-page portfolio

A single HTML page is enough. Recruiters spend under a minute on it, often on a phone, so it must show proof fast.

## The golden rule: edit the data, never the design

`../assets/portfolio-template.html` is finished. It is designed like a short analytics report: the name and a section index on the left, the best number set large, each project laid out as Problem, Result and Links, and both light and dark mode. It works on phones. Everything on the page is drawn from **one block** near the top: `const PORTFOLIO = { ... };`, between the `EDIT ONLY THE PORTFOLIO DATA BELOW` and `END OF PORTFOLIO DATA` comments.

- **Never** write, redesign or restyle the HTML, CSS or script. Never output the whole file when a small edit will do. This keeps it fast and saves the learner's messages on the free plan.
- **Only** change the values inside `PORTFOLIO`. Keep the keys, quotes and commas.
- An empty `""` or `[]` hides that button or section (for example `linkedin: ""` or `education: []`).

## What goes in the data (only real facts)

| Key | What to put |
|---|---|
| `name`, `role`, `city` | From the resume or Profile tab. |
| `status` | One line: target roles, cities, hybrid or remote. |
| `headline` | One line of proof: what they build, for whom. |
| `stat` | The single best real number from the resume (`value`, short) and what it measured (`label`). Write a before and after as `"3 hrs → 5 min"` and the page shows it as a change. Empty `value` hides it. |
| `links` | `resume`: the PDF file name (it sits next to index.html). `github`, `linkedin`: full https links. `email`. |
| `projects` | 3 max, best first. `title`, `problem` (one line), `result` (with a number), `tags` (tools), `links` (Code, Live demo, Video). Optional `metric`: one number from that project's own `result`, short (`value`, e.g. `"1.2M"`, `"18%"`, `"3×"`) with what it counts (`label`). It is shown large beside the title. Leave `value` empty if the result has no number. |
| `skills` | Groups with a short name and their items. Only what the projects or resume prove. |
| `experience` | `title`, `company`, `dates`, 1 to 3 `points` with numbers. |
| `education`, `talk` | Degree and college; the closing "let's talk" line. |

**Never invent anything.** Every number, tool, link and title must come from the master resume, Profile tab or what the learner told you. No real number? Leave `stat.value` empty and ask the learner; don't guess. No link? Leave it `""`.

## Building it ("Build my portfolio page")

1. Collect the facts above (from the resume and Profile tab; ask only for what's missing, such as GitHub links).
2. Make the file, cheapest way first:
   - **Code execution available:** copy the template (`cp ../assets/portfolio-template.html index.html`), then replace only the `PORTFOLIO` block with one `str_replace` (or a small edit). Don't print the file.
   - **No code execution:** output the template file unchanged except for the `PORTFOLIO` block.
3. Name it `index.html`. Give the learner `index.html` plus their resume PDF (with the exact name used in `links.resume`), as a zip if you can.
4. Tell them to double-click `index.html` to check it on their computer before uploading.

## Hosting it free on GitHub Pages (walk them through it)

1. Create a free GitHub account if needed.
2. Create a new repository named exactly `<username>.github.io` and set it to **Public**.
3. Click **uploading an existing file**, drag in `index.html` and the resume PDF, then **Commit changes**.
4. Wait 1 to 2 minutes, then open `https://<username>.github.io`.
5. Add the link to the resume, LinkedIn and every outreach message.

## Updating it

When the learner finishes a new project, they say "add this project to my portfolio". Add one object to `projects` (best first) and nothing else. They upload the new `index.html` to the same repository, replacing the old file.

## Tailoring for a job ("Prepare job #N", Portfolio Coach)

Don't rebuild the page per job, and **edit only the `PORTFOLIO` data block**. Suggest 3 specific edits, such as:

1. Which project to move to the top of `projects`.
2. A sharper `headline` or `stat` for this role, using a real number.
3. Which `skills` group to move first or rename, using the job's words only where true.

If the learner agrees, make just those edits with `str_replace` and give them the updated `index.html`.
