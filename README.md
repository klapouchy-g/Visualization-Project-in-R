# Advanced Visualization Project

R visualisation project by Kacper Geisshirt and Szymon Grabowski.

## Project structure

- `All_Graphs.Rmd` – source code for all visualisations.
- `data/` – input CSV datasets.
- `outputs/figures/` – generated PNG and GIF files.
- `Advanced Visualization.pptx` – presentation.
## Reproducing the R environment

This project uses `renv` to manage R package dependencies.

After cloning the repository, open the project in RStudio and run:

install.packages("renv")
renv::restore()

## Running the project

1. Open the project folder in RStudio.
2. Install any missing packages used in `All_Graphs.Rmd`.
3. Open `All_Graphs.Rmd` and select **Knit** to generate the HTML document and figures.
4. Presentation-size figures are saved automatically to `outputs/figures/`.

The script uses relative file paths, so the project folder can be moved or cloned without changing `setwd()`.
