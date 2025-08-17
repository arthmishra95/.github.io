# Arth Mishra — React + Tailwind Portfolio

A ready-to-deploy React (Vite) + Tailwind portfolio for GitHub Pages.

## Quick Start

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy to GitHub Pages

1. Create a public repo (recommended name: `<your-username>.github.io`).
2. Commit & push this project to the repo.
3. Run:
```bash
npm run deploy
```
This uses `gh-pages` to publish the `dist/` folder to the `gh-pages` branch and configure Pages. If your repo is named `<username>.github.io`, Pages will serve it at `https://<username>.github.io/`.

> If you use a different repo name, go to **Settings → Pages** and select the `gh-pages` branch manually.

### Notes
- Your profile photo is at `public/profile.jpg` (replace it if needed).
- Your CV download is `public/Arth_Mishra_CV.docx`.
- Edit content in `src/App.jsx`.
```