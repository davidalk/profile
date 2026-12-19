# David Al-Kanani Profile Website

This is a website generator project for my personal profile website. This generator uses [Hugo](https://gohugo.io/) with the [hugo-resume](https://themes.gohugo.io/hugo-resume/) theme.

## Project Setup

1. Clone this repo
2. Ensure you have [Hugo](https://gohugo.io/installation/) installed
3. Run `hugo mod tidy` to download theme dependencies

## Develop

Start server using `hugo server -D -M` to run in draft mode with in-memory rendering.

## Deploy

The site is served by GitHub Pages and deployed by the GitHub Actions workflow in `.github/workflows/hugo.yml`. On every push to `master` the workflow builds the site with a pinned Hugo version (extended edition) and publishes it via the Pages artifact flow — no generated files are committed to the repository.

To deploy, just push to `master`. The custom domain (alkanani.dev) is configured in the repository's Settings → Pages, not in a CNAME file.

## Theme Management

The hugo-resume theme is managed as a [Hugo Module](https://gohugo.io/hugo-modules/use-modules/).

### Updating the Theme

To update to the latest version of the theme:
```bash
hugo mod get -u github.com/eddiewebb/hugo-resume
```

To pin to a specific version or commit, see [Hugo Modules](https://gohugo.io/hugo-modules/use-modules/).

## Customizations

This project uses the canonical Hugo approach for theme customizations: overrides in the `layouts/` directory take precedence over the theme. This means the theme remains clean and can be updated without conflicts.

### Where Customizations Exist

| Location | Purpose |
|----------|---------|
| `layouts/_default/baseof.html` | Base template. Differs from the theme's in that it removes the footer section (credit link and git-commit line), pins the devicon stylesheet to a fixed version, and adds the Cloudflare Web Analytics beacon, a canonical link and JSON-LD Person schema. After a theme update, re-copy the theme's version and re-apply those changes |
| `layouts/index.html` | Home page template with dynamic section rendering |
| `layouts/partials/about.html` | About/header section |
| `layouts/partials/portfolio/skills.html` | Skills section with fixed data access |
| `layouts/partials/portfolio/experience.html` | Experience section with bullet-point notes support |
| `layouts/partials/portfolio/education.html` | Education section with bullet-point notes support |
| `static/css/resume-override.css` | Custom styling (blue-green color scheme #3C7A89) |

### Making Customizations

If you need to modify theme behavior:

1. **For layout/template changes**: Find the theme files in Hugo's module cache and copy them to `layouts/`. To locate the theme:
   ```bash
   find ~/Library/Caches/hugo_cache -path "*/eddiewebb/hugo-resume*/layouts/*" -name "*.html"
   ```
   Copy the relevant file to the corresponding location in `layouts/` — your version will override the theme version.

2. **For styling changes**: Add CSS rules to `static/css/resume-override.css`. This file loads after the theme's CSS, so your rules will take precedence.

3. **For data format changes**: The portfolio partials read the JSON files in `data/` through `hugo.Data`. If the theme updates and breaks data access again, modify the templates in `layouts/partials/portfolio/` to match the expected data format.

### Theme Structure Reference

The theme's layouts live in Hugo's module cache (`~/Library/Caches/hugo_cache` on macOS). View the structure with:

```bash
find ~/Library/Caches/hugo_cache -path "*/eddiewebb/hugo-resume*" -type f -not -path "*/.*" | head -30
```

The theme's layout tree mirrors a standard Hugo project:

```
themes/hugo-resume/
├── layouts/
│   ├── _default/      # Base templates (baseof.html)
│   ├── index.html     # Homepage template
│   └── partials/      # Reusable components
│       ├── about.html
│       ├── nav.html
│       └── portfolio/ # Section partials (skills, experience, education)
├── static/
│   └── css/           # Theme stylesheet
└── i18n/              # Internationalization files
```
