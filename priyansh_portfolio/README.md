# Priyanshu Das — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and JavaScript.

## Files

- `index.html` — page structure and content
- `style.css` — gradient visual design, responsive layout and animations
- `script.js` — mobile navigation, reveal animations and current year
- `assets/` — place your resume and other static assets here

The portfolio includes an IT Operations Management System project, Java Core internship experience at Seeree, and the certifications listed in the supplied resume.

## Run locally

No build tools or package installation are required.

1. Extract the ZIP file.
2. Open the `priyansh_portfolio` folder.
3. Double-click `index.html` to open it in your browser.

For a local development server, open a terminal in the project folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Personalize before publishing

Search `index.html` and update:

- `Priyansh` if you prefer a different display name.
- Education details and current study year/semester.
- Skills to reflect your current proficiency.
- GitHub project links (the current links are placeholders).
- LinkedIn and email links if they change.
- Project descriptions and project status.
- Add a resume file at `assets/resume.pdf`, then add a link such as:
  `<a href="assets/resume.pdf" download>Download resume</a>`

Do not publish personal phone numbers or other private details unless you intentionally want them public.

## Free deployment with GitHub Pages

1. Sign in to GitHub and create a new **public** repository, for example `priyansh-portfolio`.
2. Upload `index.html`, `style.css`, `script.js`, `README.md`, and the `assets` folder to the repository root. Do not upload only the ZIP file.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your website URL will be shown in the Pages settings. For a repository named `priyansh-portfolio`, it will usually look like:
   `https://YOUR-GITHUB-USERNAME.github.io/priyansh-portfolio/`

Every time you push changes to the selected branch, GitHub Pages republishes the site.

## Notes

- Google Fonts are loaded from Google Fonts; if unavailable, fallback fonts are used.
- This is a static website. The contact link opens the visitor's email app; it does not store or send form submissions.
- Replace all placeholder repository URLs with the actual public project URLs before sharing the portfolio.
