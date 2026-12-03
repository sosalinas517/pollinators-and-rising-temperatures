# pollinators-and-rising-temperatures

A project for Data 23700 that tests whether or not rising temperatures are changing where bumble bees live in North America.

## Project Summary:

Bumble bees play a large role in the world's ecological processes: they pollinate plants, support biodiversity, and are a food source for other animals. Bees are synced to the circadian rhythm of the flowers and plants they pollinate, and extreme weather and temperatures can affect plant life cycles and thus pollen viability. Changing weather patterns lead to changes in pollinator behavior that can have severe consequences on the ecosystem as a whole. This project adresses the question: does heat change where North American bumble bees live, and over the past decade, are species moving away from places that are getting hotter? We combine two data sources. The first is Bumble Bee Watch, expert-verified volunteer photo observations of bumble bee species throughout North America. The second is Daymet (NASA) daily temperatures, from which we calculate each 1° latitude x longitude grid square's average June-August daily high. Because the number of volunteers grew and shifted over time, we compare each species' share of a square's sightings rather than raw counts, and compare the number of species in each square at an equal number of sightings (rarefaction). Our first question was whether hotter squares have fewer species regardless of time. We then ask whether each species' share fell more in squares that warmed more between 2014-2019 and 2020-2024, and whether that response is stronger for species that are found, on average, in cooler places. We found that hotter squares clearly hold fewer species, but over this decade there is no detectable pattern of cool-adapted species declining where it warmed more.

## Repository structure

```
bumblebee_heat/
├── README.md                        this file
├── get_data.ipynb                   run first: downloads the GBIF bee data into data/raw/
├── bumblebee_heat_analysis.ipynb    the analysis notebook (literate style: prose + code)
├── bumblebee_heat_analysis.html     rendered notebook with all outputs (read this to skip running)
├── requirements.txt                 Python package versions used
└── data/
    ├── raw/                         GBIF download goes here (not bundled)
    ├── daymet_cache/                Daymet API responses, one JSON per square (rebuilt in notebook)
    ├── basemap/us_canada_states_provinces.geojson   Natural Earth 1:50m state/province outlines
    └── derived/                     tables written by the notebook (see notebook Appendix)
```

## How to run

**1. Environment**

```bash
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
```

**2. Bee data** (not bundled because of size). Run `get_data.ipynb` once. It downloads the archived GBIF download we used, GBIF.org (8 October 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.cfdcjc (a 9 MB zip), and saves it as `data/raw/bumblebeewatch_gbif.csv`. It then checks that the file is tab-separated with 128,364 records and 50 columns.

```bash
jupyter nbconvert --to notebook --execute --inplace get_data.ipynb
```

**3. Temperature data** comes from the Daymet V4 single-pixel API and is downloaded automatically when the main notebook is run, and then cached in `data/daymet_cache/`. No API key is needed.

**4. Run the notebook** from inside this folder:

```bash
jupyter nbconvert --to notebook --execute --inplace bumblebee_heat_analysis.ipynb
jupyter nbconvert --to html bumblebee_heat_analysis.ipynb      # refresh the rendered copy
```

## Contribution Statement:

Sara Salinas:
Jessica Strickland:
Anisha Sawhney: did the initial data cleaning before the proposal and helped put together the main analysis notebook. Did the question 2 analysis: the map showing warming over time, each species' thermal niche and response, the permutation test and the robustness checks. As part of that, I revised the approach in response to the proposal feedback, mainly so that species were no longer selected by using the outcome being measured. Wrote get_data.ipynb to download the archived dataset, and added requirements.txt.
Alicja Wolinska:

## Data sources

- Bumble Bee Watch (Xerces Society et al.) via GBIF.org (8 October 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.cfdcjc
- Thornton, M. M. et al. Daymet: Daily Surface Weather Data on a 1-km Grid for North America, Version 4. ORNL DAAC. https://daymet.ornl.gov
- Natural Earth, Admin 1 – States, Provinces (1:50m), public domain. https://www.naturalearthdata.com
