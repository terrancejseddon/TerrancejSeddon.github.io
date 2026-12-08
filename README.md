# Terrance Seddon — Portfolio Website

Personal analytics engineering and product data science portfolio built with [Quarto](https://quarto.org/) and deployed via GitHub Pages.

## Local Development

```bash
# Live local preview with hot reload
quarto preview

# Render static site into _site/
quarto render
```

## Publishing

Pushing to `main` triggers `.github/workflows/publish.yml`, which renders the Quarto project and publishes to the `gh-pages` branch automatically.
