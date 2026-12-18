# BioC2027

Website of the Bioconductor Conference 2027 (June 14-16, 2027, Boston, MA).

The site is built with [Quarto](https://quarto.org) and R, hosted on GitHub Pages,
and published at <https://bioc2027.bioconductor.org/>. The layout comes from
[EuroBioC2026](https://github.com/Bioconductor/EuroBioC2026).

## Run the website locally

1. Install [R](https://cloud.r-project.org/) (4.3 or later) and
   [Quarto](https://quarto.org/docs/get-started/) (the site is tested with 1.9.36).

2. Get the code:

   ```shell
   git clone https://github.com/Bioconductor/BioC2027.git
   cd BioC2027
   ```

3. Install the R packages:

   ```shell
   Rscript -e 'install.packages(c("dplyr", "htmltools", "kableExtra", "knitr", "lubridate", "readr", "rmarkdown", "stringr", "yaml", "magick"), repos = "https://cloud.r-project.org")'
   ```

4. Start the website:

   ```shell
   quarto preview
   ```

   It opens in your browser, and updates when you save a page. Press `Ctrl+C` to stop.

   Changes in `data/` and `R/` are not detected. To see them, save the page that
   uses them again (for example, `pages/schedule.qmd`).

## Before you commit: update `_freeze`

The GitHub Pages workflow does not run R. R code runs on your computer, its
results are saved in `_freeze/`, and the workflow builds the site from them. If
you changed anything in `data/` or `R/`, or a page with R code, run:

```shell
rm -rf _freeze && quarto render
```

Then commit your changes **together with `_freeze/`**.

Do not skip `rm -rf _freeze`: `quarto render` alone does not notice changes in
`data/` and `R/`, and the website would keep showing the old content.

The pages with R code are `index.qmd` and `pages/schedule.qmd`, `speakers.qmd`,
`partners.qmd`, and `organizers.qmd`. All other pages are plain text. You can edit
them without R, even directly on GitHub.

## What to edit

| To change | Edit |
|:----------|:-----|
| Front page text, important dates, countdown | `index.qmd` |
| Menu, footer, site title and address | `_quarto.yml` |
| Schedule overview | `data/program.csv` |
| Talks, workshops, and posters in the schedule | `data/sessions.csv` |
| Keynote speakers | `data/keynote_speakers.csv`, photos in `images/keynote_speakers/` |
| Partner logos | `data/sponsors.csv`, logos in `images/partners/` |
| Partnership levels table | `data/partners.csv` (`X` is shown as a check mark) |
| Organizers | `data/organizers.csv`, photos in `images/organizers/` |
| Carousel | `data/carousel.yml`, images in `images/carousel/` |
| Colors and styles | `styles.css` |
| All other pages | `pages/` |

### Schedule

Each row of `program.csv` is a block of the program. Sessions from `sessions.csv`
are listed under the block that has the same type and day, and starts at the same
time or before them. `day` is the weekday (`Mon`, `Tue`, `Wed`), and `type` is one of
`short talk`, `flash talk`, `workshop`, `bof`, `poster pitch`, `poster`.

Posters need a number in `poster_nro`. To number them automatically, run:

```shell
Rscript -e 'source("R/schedule.R"); add_poster_number("data/sessions.csv")'
```

### Partner logos

`level` is one of `Diamond`, `Gold`, `Silver`, `Bronze`, `Supporter`. If `website` is
empty, the logo is not a link. To give logos of different shapes the same canvas,
create `images/partners/raw/`, put the original files there, and run:

```shell
Rscript -e 'source("R/sponsors.R"); harmonize_sponsor_logos()'
```

### Change the carousel

Put the original images into `images/carousel/original/`. This command gives them the
same size and the blue and green borders, and saves them into `images/carousel/`:

```shell
Rscript R/add_image_background.R
```

Then list the images in `data/carousel.yml`.

### Add a page

1. Add a `.qmd` file to `pages/`.
2. Add it to the menu in `_quarto.yml`.

## Deploy on GitHub Pages

The workflow in `.github/workflows/deploy.yml` renders and deploys the site on
every push to `devel`. GitHub Pages is configured to deploy with GitHub Actions.
The published site is at <https://bioc2027.bioconductor.org/>, and
<https://bioconductor.github.io/Bioc2027/> redirects there.

To deploy manually, open **Actions > Deploy to GitHub Pages > Run workflow**.

The domain has two parts, and both are needed:

- **Settings > Pages > Custom domain** of this repository is `bioc2027.bioconductor.org`.
  No `CNAME` file is needed, because the site is deployed by the workflow.
- The DNS record `bioc2027` (CNAME to `bioconductor.github.io.`) is in
  `zones/bioconductor.org.yaml` of [Bioconductor/dns](https://github.com/Bioconductor/dns).

Image and link paths that start with `/` (for example `/images/logos/bioconductor.svg`)
work at both addresses. Do not add `/Bioc2027/` to them.

## Placeholders to replace

- [ ] Front page: important dates, conference sticker (`images/logos/BioconductorSticker1.png`)
- [ ] Schedule, keynote speakers, organizers
- [ ] Partner logos, partnership prices and benefits
- [ ] Registration: opening date, fees, cancellation policy
- [ ] Submissions: dates and submission types
- [ ] Travel information: venue, map, accommodation
- [ ] Pre-conference events, sticker contest, hexwall

When the content of a page is final, also remove the "will be announced" note at its top.
