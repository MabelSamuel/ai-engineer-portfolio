# Mabel Samuel — AI Engineering Portfolio

A responsive, single-page portfolio built with plain HTML, CSS, and vanilla JavaScript. No build step, no dependencies.

**Live site:** [mabelsamuel.github.io/ai-engineer-portfolio](https://mabelsamuel.github.io/ai-engineer-portfolio/)

## What's on the page
- **Hero**: introduction, portrait, and GitHub / LinkedIn links
- **About Me**: software engineering background and the current move into AI engineering
- **Skills & Learning**: software engineering, AI engineering, and responsible AI
- **Projects**
  - **DocuChat**: a RAG backend for asking questions about your own documents ([repo](https://github.com/MabelSamuel/docuchat))
  - **AI-Powered Task Management**: a team concept that turns natural-language requests into structured tasks ([repo](https://github.com/MabelSamuel/tasklume))
- **Principles**: how I approach building with AI
- **Contact**: GitHub, LinkedIn, and a downloadable CV

## Files
| File | Purpose |
| --- | --- |
| `index.html` | Page content and structure |
| `style.css` | Responsive styling |
| `script.js` | Mobile navigation, footer year, and external links |
| `Mabel_Samuel_AI_Backend_Engineer.pdf` | CV linked from the contact section |
| `mabel-potrait.jpg` | Hero portrait |
| `favicon*.png`, `favicon.ico`, `apple-touch-icon.png` | Browser and device icons |

## Updating links
All external links live in the `PORTFOLIO_LINKS` object at the top of `script.js`:

```js
const PORTFOLIO_LINKS = {
  github: "https://github.com/MabelSamuel",
  linkedin: "https://www.linkedin.com/in/mabel-samuel-2bb9b42a9/",
  cv: "Mabel_Samuel_AI_Backend_Engineer.pdf",
  docuchat: "https://github.com/MabelSamuel/docuchat",
  groupProject: "https://github.com/MabelSamuel/tasklume"
};
```

Elements with a `data-link` or `data-repo` attribute pick up their URL from this object. If a value is left empty, the link is disabled rather than pointing somewhere broken.

To replace the CV, add the new PDF to the project folder and update the `cv` value.

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy
### GitHub Pages
1. Push to the `main` branch of this repository.
2. In **Settings → Pages**, choose **Deploy from a branch**, then select `main` and the `/ (root)` folder.
3. Save and wait for the published URL.

