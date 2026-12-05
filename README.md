# pollinators-and-rising-temperatures

A project for Data 23700 that tests whether or not rising temperatures are changing where bumble bees live in North America.

## Project Summary:

Bumble bees play a large role in the world's ecological processes: they pollinate plants, support biodiversity, and are a food source for other animals. Bees are synced to the circadian rhythm of the flowers and plants they pollinate, and extreme weather and temperatures can affect plant life cycles and thus pollen viability. Changing weather patterns lead to changes in pollinator behavior that can have severe consequences on the ecosystem as a whole. This project addresses the question: does heat change where North American bumble bees live, and over the past decade, are species moving away from places that are getting hotter? We combine two data sources. The first is Bumble Bee Watch, expert-verified volunteer photo observations of bumble bee species throughout North America. The second is Daymet (NASA) daily temperatures, from which we calculate each 1° latitude x longitude grid square's average June-August daily high. Because the number of volunteers grew and shifted over time, we compare each species' share of a square's sightings rather than raw counts, and compare the number of species in each square at an equal number of sightings (rarefaction). Our first question was whether hotter squares have fewer species regardless of time. We then ask whether each species' share fell more in squares that warmed more between 2014-2019 and 2020-2024, and whether that response is stronger for species that are found, on average, in cooler places. We found that hotter squares clearly hold fewer species, but over this decade there is no detectable pattern of cool-adapted species declining where it warmed more.

## Repository structure

- README.md - this markdown file which provides the meta-documentation for the project.
- bumblebee_heat_analysis.ipynb - analysis notebook that tests whether each species' share of sightings changed more in the 1º squares that warmed more between 2014-2019 and 2020-2024. It reads the raw GBIF data (from get_data.ipynb), cleans it, and downloads the Daymet temperatures itself.
- get_data.ipynb - downloads the raw Bumble Bee Watch records from GBIF into data/raw/. Run this first.
- bumblebee_heat_analysis.html - html file of the analysis notebook with the outputs already generated in a readable, executed fashion. The 6 Altair charts load their plotting library from the internet, so they appear blank if the file is opened offline.
- requirements.txt - the Python packages and versions needed to run the notebooks.
- data/basemap/us_canada_states_provinces.geojson - US state and Canadian province outlines used for the map figure (Natural Earth, public domain).
- data/derived/ - tables written by bumblebee_heat_analysis.ipynb:
  - summer_high_by_square_year.csv - average June–August daily high for each of the 367 squares with at least 30 sightings, for each year 2010–2024.
  - squares_both_periods.csv - the 112 squares with at least 30 sightings in each period: sightings per period, warming, region and normal summer high.
  - species_response.csv - for each species and region (34 rows): thermal niche, number of squares, sightings, response (Spearman ρ), 95% interval, and whether the interval excludes zero.
- data/raw/ and data/daymet_cache/ - not included in the repository because of their size; they are created when get_data.ipynb and bumblebee_heat_analysis.ipynb are run.

## How to run

**1. Environment**
We coded in Jupyter Notebook files using Python version 3.13.3. We  installed and imported the packages pandas, numpy, and altair, which would be used for analysis and visualizations. All packages and versions (including scipy, matplotlib, geopandas, shapely and requests, used by bumblebee_heat_analysis.ipynb) are listed in requirements.txt. To install them, run from the repository folder:

```bash
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
```

*Data Acquisition Steps:*
The raw data for our project was not bundled. We accessed the Bumble Bee Watch dataset [https://www.bumblebeewatch.org/] through GBIF. The raw dataset was downloaded and cleaned by removing likely duplicates of species, date, longitude and latitude, as well as only including observations with coordinates and a date. We removed repeat records of the same species at the same coordinates on the same day (48% of records), treating them as repeated photos of one sighting. The Bumble Bee Watch dataset did include a ‘number of individuals’ field, but it is 1 for 98% of records, so we use a binary presence indicator (was the species recorded) rather than counts. We divided North America into 1º latitude x longitude grid squares (around 110 x 80 km) and assign each observation to the square it falls in. For each square with at least 30 sightings (367 squares), we request daily Daymet (NASA) weather data [accessed https://www.earthdata.nasa.gov/data/projects/daymet] for 2010-2024 at the median location of its observations (since the Daymet data is more granular than 1º squares). From this, we calculate each square’s average June-August (summer) daily high for every year, and its long-term average across all years. We also calculate each square’s warming: its average summer high in 2020-2024 minus its average in 2014-2019.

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

We all worked collaboratively on all four deliverables of the project, though the work was overall divided as explained below.

Sara Salinas: Created repository, background knowledge on biodiversity and bees, latitude x month heatmap and line chart

Jessica Strickland: original project idea, finding of 2 data sources (Bumble Bee Watch + Daymet), project motivation, README.md writeup, project defense slides formation

Anisha Sawhney: did the initial data cleaning before the proposal and wrote the first version of the main analysis notebook, which the others then added their sections to. This included the data loading and cleaning, the Daymet temperature download, the volunteer effort by year chart, and Figure 1 (species per 30 sightings against summer temperature). Did the question 2 analysis: the map showing warming over time (Figure 2), each species' thermal niche and response (Figure 3), the permutation test and the robustness checks. As part of that, I revised the approach in response to the proposal feedback, mainly so that species were no longer selected by using the outcome being measured. Wrote get_data.ipynb to download the archived dataset, and added requirements.txt. Did the final editing pass of the notebook and README before submission.

Alicja Wolinska: Worked on Question 1 (do hotter summers have fewer bumble bee species?), built the map pair of typical summer temperature and species per 1° square, compared raw species counts with rarefied richness (species per 30 sightings) and checked if accounting for volunteer counts give the same conclusion, including quartile tables by temperature. Analyzed volunteer effort, using sightings as a proxy, maps of sightings by square for 2014–2019 and 2020–2024 on the same scale, bar charts by year for the USA vs Canada, and bar charts by state/province for the two periods, to see how sightings changed across space and time and whether sampling could affect the results.

## Data sources

- Bumble Bee Watch (Xerces Society et al.) via GBIF.org (8 October 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.cfdcjc
- Thornton, M. M. et al. Daymet: Daily Surface Weather Data on a 1-km Grid for North America, Version 4. ORNL DAAC. https://daymet.ornl.gov
- Natural Earth, Admin 1 – States, Provinces (1:50m), public domain. https://www.naturalearthdata.com
