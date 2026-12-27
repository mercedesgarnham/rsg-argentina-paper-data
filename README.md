# Data and figure code: *Bioinformatics in Argentina: a roadmap for building a student-led scientific society*

This repository holds the data behind every figure of the Perspective by RSG-Argentina, the Regional Student Group of Argentina of the ISCB Student Council (submitted to *PLOS Computational Biology*), and the code that draws each figure.

## Contents

| Folder | What it holds |
|---|---|
| `data/S1_Table.xlsx` | S1 Table of the manuscript: one sheet per figure, with the plotted values and their sources. |
| `data/*.csv` | The same sheets as CSV files (each starts with a title and a description line). |
| `notebooks/` | One Jupyter notebook per figure, with its data written inline. Each runs in Google Colab and saves the figure as PNG (400 dpi) and SVG. |
| `figures/` | The figures as produced by the notebooks (PNG and SVG). |

| Figure | Notebook |
|---|---|
| Fig 1. Early SAJIB editions (2016–2019) | `fig1_early_sajib.ipynb` |
| Fig 2. SAJIB around the pandemic | `fig2_covid_sajib.ipynb` |
| Fig 3. Post-pandemic SAJIB editions (2022–2026) | `fig3_postpandemic_sajib.ipynb` |
| Fig 4. Year-round activities (2022–2026) | `fig4_yearround_activities.ipynb` |
| Fig 5. Growth of the SAJIB and of the volunteer team | `fig5_growth_sajib_volunteers.ipynb` |
| Fig 6. Federal reach of the SAJIB | `fig6_federal_maps.ipynb` |
| Fig 7. Gender of talk registrants | `fig7_gender_talk_registrants.ipynb` |
| Fig 8. Publications since 2012 | `fig8_changes_since_2012.ipynb` |
| S1 Fig. Countries of work of former committee members | `S1_fig_former_members_world.ipynb` |

## Personal data

Only aggregated counts are published. Registration forms, attendance lists, team rosters and the list of members used for the publication counts in Fig 8 contain personal data and are kept by the authors. Gender counts come from self-reported answers of registrants who agreed to their aggregate use.

## How to run

Open a notebook in Google Colab (File > Open notebook > GitHub) and run all cells. The maps (Fig 6 and S1 Fig) download Natural Earth outlines (public domain) and install `geopandas`.

## License

Code: MIT License (`LICENSE`). Data and figures: Creative Commons Attribution 4.0 International (`LICENSE-data`).

## Citation

Please cite the article (reference to be added on publication) and this repository: https://doi.org/10.5281/zenodo.25671728
