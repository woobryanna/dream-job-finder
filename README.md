# Dream Job Finder

A lightweight job-search dashboard for product managers. Set role, location, compensation, and focus, then use the generated Codex prompt to turn recruiting email into an application pipeline. The demo includes fictional examples you can replace with a JSON import.

## Try it locally

Open `index.html` in your browser. Enter your search preferences and copy the generated prompt into Codex with your own Gmail connected. Paste the returned JSON into **Import results**. After the first pipeline import, the welcome section collapses into **Adjust your job search**. Future prompts can refresh the job shortlist while keeping the existing pipeline.

The static app stores preferences, imports, and reminders in browser storage. The app has no built-in Gmail login or scheduled notifications. The prompt invokes Gmail through your own connected Codex session.

## Publish with GitHub Pages

1. Create a repository named `dream-job-finder` on GitHub.
2. Upload this folder's `index.html` and `README.md` to the root of the repository's `main` branch.
3. In the repository, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/(root)**. Save.
4. Open the site link that appears on the Pages settings screen after deployment.

Publish these sample source files only. Keep personal Gmail exports, résumés, and application history in your own browser or private storage.
