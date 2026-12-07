# One-page portfolio

A single HTML page is enough. Recruiters spend under a minute on it, so it must show proof fast.

## What goes on the page (top to bottom)

1. **Hero**: name, target role, one line of proof ("I build dashboards that sales teams actually use"), buttons for Resume, LinkedIn, GitHub, Email.
2. **Featured projects** (3 max, best first). For each: title, the business problem in one line, tools, the result with a number, and links (live dashboard, GitHub, short video).
3. **Skills**: grouped, only what the projects prove.
4. **Experience**: short, 1 line per role.
5. **Contact**: email and LinkedIn.

## Building it

1. Start from `../assets/portfolio-template.html`. Replace every `{{PLACEHOLDER}}` with the learner's real details. Delete any section they have nothing for.
2. Keep it one self-contained file (no frameworks, no build step), light theme, fast on mobile.
3. If file creation is available, create `index.html`. Otherwise give the full HTML in one code block.

## Hosting it free on GitHub Pages (walk them through it)

1. Create a free GitHub account if needed.
2. Create a new public repository named `<username>.github.io`.
3. Upload `index.html` (Add file, Upload files), then Commit.
4. Wait a minute, then open `https://<username>.github.io`.
5. Add the link to the resume, LinkedIn and every outreach message.

## Updating it

When the learner finishes a new project, they say "add this project to my portfolio". Produce the updated `index.html`; they upload it to the same repository, replacing the old file.

## Tailoring for a job ("Prepare job #N")

Don't rebuild the page per job. Suggest 3 specific edits: which project to move to the top, what proof or number to add, which words from the job description to use (only where true).
