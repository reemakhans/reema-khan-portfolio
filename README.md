# Reema Khan S – Portfolio

Static, responsive portfolio (HTML, CSS, JavaScript) with dark mode. No build step or dependencies.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit http://localhost:8000.

## Deploy on GitHub Pages
1. Create a repository (e.g. `reema-portfolio`, or `<username>.github.io` for a root URL).
2. Push these files:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. In the repo go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then Save.
4. Your site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

## Customise
- Edit text in `index.html`, colours in the `:root` variables at the top of `style.css`.
- Put your resume PDF in this folder as `Reema_Khan_Resume.pdf` (the Download button links to it).
