# pollinators-and-rising-temperatures

A project for Data 23700 that tests whether or not rising temperatures are changing where bumble bees live in North America.

## Project Summary:

Bumble bees play a large role in the world's ecological processes. They are important for pollination of plants, biodiversity, and are a food source for other animals. Bees are synced to the circadian rhythm of the flowers and plants they pollinate, and extreme weather and temperatures can affect plant life cycles and thus pollen viability. Changing weather patterns lead to changes in pollinator behavior that can have severe consequences on the ecosystem as a whole. This project adresses the question: Does heat change where North American bumble bees live, and over the past decade, are species moving away from places that are getting hotter? This project combines two data sources. The first is Bumble Bee Watch pollinator observation data, consisting of expert verified volunteer photo observations of bumble bee species throughout North America. This data was cleaned to usable obsersations and then combined with Daymet (NASA) daily temperature min and max data for the observations' location using latitude and longitude. To approach our question, we use around 67,000 expert-verified volunteer observations of bees paired with daily temperatures and divide North America into 1° squares. Two time periods of observations are compared, 2014-2019 and 2020-2024, focusing on how bee observations change with temperature differences during these times.
First, we look at if locations with hotter summers have fewer bumble bee species. Second, we compare the two time periods, and ask if in the places whose summers got hotter from 2014–2019 to 2020–2024, did species that usually live in cooler places make up a smaller share of observations than before? We also look at if sightings changed more for species that we know prefer cooler climates than for warm-climate species? 

## Repository Structure:

- README.md - this markdown file which provides the meta-documentation for the project.
- bumblebee_heat_analysis.ipynb - analysis notebook that tests whether each species' share of sightings changed more in the 1º squares that warmed more between 2014-2019 and 2020-2024. It reads the raw GBIF data (from get_data.ipynb), cleans it, and downloads the Daymet temperatures itself.
- get_data.ipynb - downloads the raw Bumble Bee Watch records from GBIF into data/raw/. Run this first.
- Rendered.html - html file of the analysis notebook with the outputs already generated in a readable, executed fashion.
- bees_clean_with_climate.csv - A csv file containing the combined dataset of bumble bee obersations and temperature data used for all analysis in this project.
- requirements.txt - the Python packages and versions needed to run the notebooks.
- data/basemap/us_canada_states_provinces.geojson - US state and Canadian province outlines used for the map figure (Natural Earth, public domain).
- data/raw/ and data/daymet_cache/ - not included in the repository because of their size; they are created when get_data.ipynb and bumblebee_heat_analysis.ipynb are run.

## How To Run:

*Environment Setup:*
We coded in Jupyter Notebook viles using Python version 3.14.2. We  installed and imported the packages pandas, numpy, and altair, which would be used for analysis and visualizations. All packages and versions (including scipy, matplotlib, geopandas, shapely and requests, used by bumblebee_heat_analysis.ipynb) are listed in requirements.txt. To install them, run from the repository folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

*Data Aquisition Steps:*
The raw data for our project was not bundled. We accessed the Bumble Bee Watch dataset [https://www.bumblebeewatch.org/] through GBIF. The raw dataset was downloaded and cleaned by removing likely duplicates of species, date, longitude and latitude, as well as only including observations with coordinates and a date. We removed repeat records of the same species at the same coordinates on the same day (48% of records), treating them as repeated photos of one sighting. The Bumble Bee Watch dataset did include a ‘number of individuals’ field, but it is 1 for 98% of records, so we use a binary presence indicator (was the species recorded) rather than counts. We divided North America into 1º latitude x longitude grid squares (around 110 x 80 km) and assign each observation to the square it falls in. For each square, we request daily Daymet (NASA) weather data [accessed https://www.earthdata.nasa.gov/data/projects/daymet] for 2010-2024 at the median location of its observations (since the Daymet data is more granular than 1º squares). From this, we calculate each square’s average June-August (summer) daily high for every year, and its long-term average across all years. Each bee observation is then joined to its square’s climate for that year and on average.

To reproduce the analysis from the raw data, run get_data.ipynb. It downloads the exact GBIF download we used, GBIF.org (8 October 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.cfdcjc, and saves it as data/raw/bumblebeewatch_gbif.csv (tab-separated, 128,364 records). 

bumblebee_heat_analysis.ipynb then downloads the Daymet temperatures automatically the first time it runs (about 370 small requests, a minute or two, no API key needed) and saves them in data/daymet_cache/, so later runs do not download them again.

*Running Order:*
Once the dataset is aquired, the analysis notebook may be run in chronological order.
Run each notebook from the repository folder, top to bottom, in this order:

1. get_data.ipynb
2. bumblebee_heat_analysis.ipynb
3. Analysis.ipynb (uses bees_clean_with_climate.csv)

## Contribution Statement:
We all worked collaboratively on all four deliverables of the project, though the work was overall divided as explained below.

Sara Salinas:

Jessica Strickland: original project idea, finding of 2 data sources (Bumble Bee Watch + Daymet), project motivation, README.md writeup, project defense slides formation

Anisha Sawhney:

Alicja Wolinska:

