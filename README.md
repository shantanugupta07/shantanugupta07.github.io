# Shantanu Gupta — Personal Website

A clean, editorial personal portfolio built with semantic HTML, modern CSS, and lightweight vanilla JavaScript — zero build steps required and ready for **GitHub Pages**.

## Deploying to GitHub Pages

### Option 1: Personal User Site (`https://shantanugupta07.github.io`)
1. Create a public GitHub repository named `shantanugupta07.github.io`.
2. Push these files to the `main` branch:
   ```bash
   git init
   git add index.html styles.css script.js .nojekyll README.md
   git commit -m "Initial personal website"
   git branch -M main
   git remote add origin https://github.com/shantanugupta07/shantanugupta07.github.io.git
   git push -u origin main
   ```
3. In your repository on GitHub, go to **Settings → Pages**, ensure **Source** is set to **Deploy from a branch** (`main` / `/ (root)`), and save.
4. Your site will be live at `https://shantanugupta07.github.io` within a minute or two.

### Option 2: Project Site (`https://shantanugupta07.github.io/<repo-name>`)
1. Push the files to any repository's `main` branch.
2. Enable GitHub Pages under **Settings → Pages** → **Deploy from a branch** (`main` / `/ (root)`).

## Local Preview

Open `index.html` directly in a browser, or run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
