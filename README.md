# Pablo Aguilar Pérez — research website

An editable Quarto website intended for **https://paguilarperez.github.io**.

## Preview and edit

For RStudio, double-click `paguilarperez.Rproj` in this folder, then open `index.qmd` and click **Render** to preview the home page. To preview the whole website, run `quarto preview` in RStudio’s Terminal tab. You can also use VS Code or another editor. Quarto is the only build dependency; these pages do not require R, Python or package installation.

```sh
quarto preview
```

Edit `.qmd` files, save, and preview the changes. Build the complete static site with:

```sh
quarto render
```

The generated website goes in `_site/` (ignored by Git). Do not edit generated HTML.

| File | Purpose |
| --- | --- |
| `index.qmd` | Portrait, biography and contact links |
| `research.qmd` | Publications, paper links and ongoing research |
| `data.qmd` | Central bank figures, inflation app and other resources |
| `writing.qmd` | Writing and policy notes |
| `about.qmd` | Affiliation, methods, languages and contact |
| `_quarto.yml` | Navigation, site address and Quarto settings |
| `styles.css` | Layout, colors and typography |
| `assets/` | Original portrait, figures and favicon |

## GitHub Desktop and first publication

1. Add this existing repository in **GitHub Desktop → File → Add Local Repository**.
2. Sign in to the GitHub account or organization **paguilarperez** and publish the repository as **paguilarperez.github.io**. A user site needs the repository name to match its owner. A repository owned by `pabloapx` would not produce the requested address.
3. For the first deployment, from this repository's terminal run:

   ```sh
   quarto publish gh-pages
   ```

   This initializes the `gh-pages` branch. Follow Quarto's authentication prompts if needed.
4. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select **gh-pages**, directory **/ (root)**, and save.
5. Subsequent commits pushed to `main` are rendered and published automatically by `.github/workflows/publish.yml`. Review progress under **Actions → Quarto Publish**.

If the first push triggers the workflow before `gh-pages` exists, complete step 3 and rerun the workflow. No personal token needs to be committed: the workflow uses GitHub's built-in `GITHUB_TOKEN`.

The site has been built locally; a local build does not mean GitHub Pages has been published.

## Add a CV

No CV file was supplied, so there is no placeholder download. To add one, save your PDF as `assets/cv.pdf` and add a navbar entry in `_quarto.yml`:

```yaml
      - href: assets/cv.pdf
        text: CV
```

## Sources and design references

- Content, portrait and figures migrated from [Pablo's original website](https://sites.google.com/view/pabloaguilarperez/home).
- Publication dates for the remittance and insurance papers follow the journal records: [Review of World Economics](https://doi.org/10.1007/s10290-025-00600-9) and [The Geneva Papers](https://doi.org/10.1057/s41288-026-00377-4). The remittance article appeared online in 2025 and in the 2026 volume.
- Ongoing projects are listed as work in progress rather than repeating the original site's time-sensitive “forthcoming in 2026” labels. Confirm their current status before publication.
- The original site contains two spellings of A. Chenard; this site uses the spelling in its figure credits. Confirm the spelling before publication.
- The macroeconomist's research organization draws inspiration from [Pauline Wibaux](https://pwibaux.github.io/).
- The portrait and biography layout draws inspiration from [Catalina Albury](https://alburycatalina.github.io/). The project and `gh-pages` workflow follow [her Quarto and GitHub Pages tutorial](https://github.com/alburycatalina/Personal-Research-Website), with guidance from [Quarto's official documentation](https://quarto.org/docs/publishing/github-pages.html). This is an original implementation, not a copy of her site's source.

This website does not include analytics, tracking scripts or embedded external apps. The existing Shiny application and Google Site writing are linked directly. Central bank figures are existing images; no underlying dataset or download has been invented.
