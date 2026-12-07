# App profile

- App: stylumen.com — the Stylumen company website
- Platforms: web (GitHub Pages, custom domain via CNAME)
- Folders: index.html, support.html, privacy.html, styles.css, fonts/ (self-hosted Spectral and Atkinson Hyperlegible), img/
- Data: no user data collected; no forms, cookies or third-party requests (fonts are self-hosted)
- Build and test: no build step; check pages at phone and desktop widths with Playwright before merging
- Analytics: none
- Content (for content-intake): not used
- App-specific rules: privacy.html is live (since 7 Dec 2026), so keep it accurate for every app; keep light and dark modes following the visitor's system setting; brand assets come from ~/Desktop/Stylumen/Brand

# Working in this repo

- Shared Stylumen agents (`stylumen:web-dev` and the others) are enabled in `.claude/settings.json` from rshanker-paeng/fantastic-goggles.
- Work on feature branches and open pull requests; main is what GitHub Pages publishes.
