# davidscelic.github.io

Canonical web presence for **Simple Adhan** and related static assets, served via [GitHub Pages](https://pages.github.com/).

## Live site

| Path | URL |
|------|-----|
| Landing page | https://davidscelic.github.io/ |
| Privacy policy | https://davidscelic.github.io/privacy/ |
| Support | https://davidscelic.github.io/support/ |
| Terms of use | https://davidscelic.github.io/terms/ |
| AdMob app-ads.txt | https://davidscelic.github.io/app-ads.txt |

### Legacy redirect

The previous privacy URL is preserved:

- https://davidscelic.github.io/simple-adhan-privacy/ → redirects to `/privacy/`

## Repository structure

```
/
├── index.html              # Landing page
├── app-ads.txt             # Google AdMob verification (root required)
├── assets/
│   ├── css/site.css
│   └── images/app-icon.png
├── privacy/index.html
├── support/index.html
├── terms/index.html
└── simple-adhan-privacy/index.html   # Legacy redirect
```

## Deployment

This repository uses the **`main`** branch as the GitHub Pages source.

1. Edit files locally and commit to `main`.
2. Push to GitHub:
   ```bash
   git push origin main
   ```
3. GitHub Pages publishes automatically (usually within 1–2 minutes).

Settings: **Repository → Settings → Pages → Build and deployment → Branch: `main` / folder: `/ (root)`**.

The `.nojekyll` file disables Jekyll processing so static paths like `app-ads.txt` are served as-is.

## Updating app links

When the privacy URL changes in the Simple Adhan app, update:

- `lib/core/constants/app_constants.dart` → `privacyPolicyUrl`
- App Store Connect privacy URL field

Current canonical privacy URL:

```
https://davidscelic.github.io/privacy/
```

## Local preview

From the repository root:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080/

## Contact

celiclisa@gmail.com
