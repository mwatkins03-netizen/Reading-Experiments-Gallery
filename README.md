# AI Reading Experiments Gallery

A static GitHub Pages-ready gallery for AI-generated reading experiments curated and attributed to Marc Watkins.

## Included

- `index.html` - the interactive gallery page
- `styles.css` - all styling, no build system required
- `.nojekyll` - prevents GitHub Pages from processing the site with Jekyll
- `.github/workflows/deploy-pages.yml` - optional GitHub Actions deployment workflow

## Hosted Activities

- Claude 5 Mythos synthesis chart: `https://mwatkins03-netizen.github.io/Synthesis-Connection-Chart-Claude-5-Mythos-/`
- Codex GPT-5.5 synthesis chart: `https://mwatkins03-netizen.github.io/Synthesis-Connection-Chart-Codex-GPT-5.5-/`
- Gemini 3.1 Pro synthesis chart: `https://mwatkins03-netizen.github.io/Synthesis-Connection-Chart-Gemini-3.1-Pro-/`
- Reading Friction Tracker: `https://mwatkins03-netizen.github.io/Reading-Friction-Tracker/`

## Feedback

The feedback form uses a `mailto:` link addressed to `mwatkinspd@gmail.com`. This works on static hosting because it opens the visitor's email app with a prefilled message. No server or database is required.

## Deploy With GitHub Pages

1. Create a GitHub repository.
2. Add the contents of this folder to the repository root.
3. In the repository settings, open **Pages** and choose **GitHub Actions** as the build and deployment source.
4. Push to the `main` branch. The included workflow publishes the static site.

You can also deploy from a branch by selecting **Deploy from a branch** in GitHub Pages settings and choosing the repository root.

## Local Preview

Open `index.html` in a browser, or run a local server from this folder:

```bash
python3 -m http.server 8765
```

Then visit `http://127.0.0.1:8765`.

## AI Disclosure

This gallery and its explanatory copy were produced with generative AI assistance under Marc Watkins's direction, revision, and review. The activities are presented as AI-generated reading artifacts for exploratory use, critique, and adaptation.
