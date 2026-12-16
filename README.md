# Data and code for: Extensive grazing for temperate coastal dune restoration: implications for tick-borne disease hazard

**Clara F. Köhler, Anna M. Rombouts, Marieta A.H. Braks, Elisabeth S. Bakker, Manoj Fonville, Hein Sprong and Helen J. Esser**

This repository contains the data and R Markdown notebooks accompanying the manuscript. The analyses examine how grazing and microhabitat relate to the density of questing *Ixodes ricinus* nymphs, infection prevalence and the density of infected nymphs in Dutch coastal dunes. A separate analysis uses temperature and relative humidity records to estimate when microclimatic conditions were suitable for tick questing.

## Reproduce the analyses

Download or clone the repository. Keep the `data/` and `scripts/` directories together and preserve the capitalisation of file names. The compressed RDS files are ready to use. No CSV conversion is required.

Use R with Pandoc available, for example through RStudio. The data preparation workflow was checked with R 4.6.1. Install the required packages once.

```r
install.packages(c(
  "rmarkdown", "knitr", "xfun", "here", "dplyr", "tidyr", "forcats",
  "stringr", "purrr", "lubridate", "ggplot2", "ggsci", "ggrepel",
  "scales", "glmmTMB", "lme4", "DHARMa", "performance", "emmeans",
  "ggeffects", "multcomp", "multcompView"
))
```

Start a fresh R session with the repository root as the working directory. Run the following commands to generate three HTML reports in `scripts/`.

```r
rmarkdown::render("scripts/dataprep.Rmd")
rmarkdown::render("scripts/Modelling.Rmd")
rmarkdown::render("scripts/dataloggers.Rmd")
```

| Notebook | What it does |
| --- | --- |
| [dataprep.Rmd](scripts/dataprep.Rmd) | Prepares the sampling-point, individual PCR and plot-level tables. Classifies microhabitats and calculates grazer density and grazing pressure. |
| [Modelling.Rmd](scripts/Modelling.Rmd) | Fits models for nymph density, infection prevalence and infected nymph density. Includes diagnostics, predictions and comparisons among microhabitats. |
| [dataloggers.Rmd](scripts/dataloggers.Rmd) | Checks logger readings, aggregates measurements by station and hour, and compares questing suitability among microhabitats from 21 April through 31 July 2022. |

`Modelling.Rmd` runs the preparation code automatically. Rendering `dataprep.Rmd` separately is useful for inspecting the preparation steps. The logger analysis runs independently.

## Data

Each file contains one R object. To inspect a dataset, use `readRDS("data/plot_data.rds")` with the appropriate file name.

| File | Contents |
| --- | --- |
| [plot_data.rds](data/plot_data.rds) | Plot characteristics and standardised tick counts by sampling round and life stage |
| [sampling_point_data.rds](data/sampling_point_data.rds) | Vegetation measurements and tick counts at individual sampling points in round A |
| [PCR_results.rds](data/PCR_results.rds) | Individual tick qPCR results, including validity flags and pathogen-specific outcomes |
| [dung_counts.rds](data/dung_counts.rds) | Transect dung counts used to estimate grazer density and grazing pressure |
| [vegtypes_definitions.rds](data/vegtypes_definitions.rds) | Plant codes and functional types used in vegetation classification |
| [loggers_veg.rds](data/loggers_veg.rds) | Vegetation measurements at microclimate logger locations |
| [dataloggers_raw.rds](data/dataloggers_raw.rds) | Timestamped temperature and relative humidity readings by logger, location and microhabitat |

## Export figures and tables

The notebooks display results in the HTML reports by default. To save separate figures and pairwise comparisons, run the following from the repository root. Existing outputs with the same names will be overwritten.

```r
dir.create("graphs", showWarnings = FALSE)
dir.create("data/processed", recursive = TRUE, showWarnings = FALSE)

rmarkdown::render("scripts/dataprep.Rmd", params = list(export_pie_pdf = TRUE))
rmarkdown::render("scripts/Modelling.Rmd", params = list(export_files = TRUE))
rmarkdown::render("scripts/dataloggers.Rmd", params = list(export_files = TRUE))
```

Figures are saved in `graphs/` and comparison tables in `data/processed/`.

