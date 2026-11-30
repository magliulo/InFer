![InFer logo](logo/InFer.png)

# InFer
Repository of Bash, Python, and R scripts used within [InFer project](https://teagasc.ie/food/food-bioscience/research-projects/infer/). This repository contains the analysis code and source data from the paper "*Kefir concepts – in depth characterisation of the core microbiomes and functional potential of milk and water kefir microbiomes*".

List of authors:
- Raffaele Magliulo | [ORCID](https://orcid.org/0009-0002-1908-6505)
- Giulia Bisson     | [ORCID](https://orcid.org/0000-0001-5152-8794)
- Kate O'Mahony     | [ORCID](https://orcid.org/0009-0008-5160-5399)
- Paul Cotter       | [ORCID](https://orcid.org/0000-0002-5465-9068)


## 1. Repository contents

| Directory        | Contents                                                         |
|------------------|------------------------------------------------------------------|
| [`code/`](code/) | Bash, Python, and R scripts used in the project                  |
| [`data/`](data/) | Source data tables used to reproduce selected manuscript figures |


## 2. Reproducibility

[`SourceData.qmd`](code/R/SourceData.qmd) contains the plotting code for main and supplementary figures. Its table of contents follows the manuscript figure numbering, and each section identifies the input files used for that panel.


### 2.1 View the rendered report

[Download `SourceData.html`](code/R/SourceData.html) and open it in a web browser to explore the plotting code and their figures.


### 2.2 Render the report locally

[Download](https://github.com/magliulo/InFer/archive/refs/heads/main.zip) or [clone](https://github.com/magliulo/InFer.git) the repository and preserve its directory structure. Install R v4.5.0, RStudio, Quarto, and the R packages used in the document. In RStudio, open `code/R/SourceData.qmd` and select **Render** to generate the full report. To reproduce a single panel of a figure, run the setup chunks and any earlier chunks it depends on, then run the chunk for that panel.


### 2.3 R session information

The analyses were run using R 4.5.0 on Windows 11 x64 (build 26100), on the `x86_64-w64-mingw32` platform. See [`SourceData.qmd`](code/R/SourceData.html) for the R session information and package versions.


## License

The code is licensed under the [MIT License](https://github.com/magliulo/InFer/blob/main/LICENSE).
