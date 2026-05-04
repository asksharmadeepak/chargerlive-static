# Charger Live Static Site

Standalone landing and legal pages for Charger Live, deployable to Netlify.

## Contents

- `index.html` — Landing page
- `privacy-policy.html` — Direct privacy policy URL (Play Console)
- `legal/privacy.html` — Privacy policy (legal path)
- `legal/terms.html` — Terms of Service
- `help/support.html` — Support page
- `account/delete-account.html` — Account deletion instructions
- `images/` — App screenshots (replace `placeholder.svg` references with PNGs)

## Local preview

```bash
cd chargerlive-static
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Netlify deploy

- Import this repository in Netlify, or drag-drop the folder.
- `netlify.toml` is configured for static publishing.

Primary URLs:

- `/` (landing)
- `/privacy-policy.html`
- `/legal/privacy.html`
- `/account/delete-account.html`
- `/help/support.html`
