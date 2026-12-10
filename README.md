# theneetpiqlab.github.io
The Neetpiq Lab main site

Static site built with [Hugo](https://gohugo.io/) and the `pocket-hugo-theme` theme (included in the `themes/` folder).

## Requirements

- **Hugo extended v0.168.0** (the same version used by the GitHub Actions workflow in `.github/workflows/hugo.yaml`).
  Versions older than 0.158 do not work, because the theme uses `.Language.Locale`.

Check the installed version with:

```sh
hugo version
```

> When you upgrade Hugo locally, also update `HUGO_VERSION` in the workflow so the two versions stay in sync.

## Local development

Start the development server from the repository root:

```sh
hugo server
```

The site is available at <http://localhost:1313/> and reloads automatically when you edit files.
In this mode Hugo uses the `development` environment (`config/development/hugo.yaml`).

Useful options:

```sh
# Also show drafts (draft: true) and posts with a future date
hugo server --buildDrafts --buildFuture

# Fully rebuild the site on every change (useful if something does not update)
hugo server --disableFastRender

# Make the server reachable from other devices on the local network
hugo server --bind 0.0.0.0 --baseURL http://<your-pc-ip>:1313/
```

## Production build

```sh
hugo --gc --minify
```

The output is generated in the `public/` folder. The build uses the `production` environment (`config/production/hugo.yaml`).

## Configuration

- `config/_default/`: shared configuration (site, languages, markup, theme parameters)
- `config/development/`: settings used by `hugo server`
- `config/production/`: settings used by the production build

## Deployment

On every push to the `main` branch, the GitHub Actions workflow `.github/workflows/hugo.yaml` builds the site and publishes it to GitHub Pages.
