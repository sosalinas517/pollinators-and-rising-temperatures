# pollinators-and-rising-temperatures
A project for Data 23700 that tests whether or not rising temperatures are changing where bumble bees live in North America.

## Project Summary:
Bumble bees play a large role in the world's ecological processes. They are important for pollination of plants, biodiversity, and are a food source for other animals. Bees are synced to the circadian rhythm of the flowers and plants they pollinate, and extreme weather and temperatures can affect plant life cycles and thus pollen viability. Changing weather patterns lead to changes in pollinator behavior that can have severe consequences on the ecosystem as a whole. This project adresses the question: Does heat change where North American bumble bees live, and over the past decade, are species moving away from places that are getting hotter? This project combines two data sources. The first is Bumble Bee Watch pollinator observation data, consisting of expert verified volunteer photo observations of bumble bee species throughout North America. This data was cleaned to usable obsersations and then combined with Daymet (NASA) daily temperature min and max data for the observations' location using latitude and longitude. Two time periods of observations are compared, 2014-2019 and 2020-2024, focusing on how bee observations change with temperature differences during these times.
ADD MORE ABOUT APPROACH

## Repository Structure:
- README.md - this markdown file which provides the meta-documentation for the project.
- Analysis.ipynb - analysis notebook containing the code and rationale of analysis and design choices for the project.
- Rendered.html - (NEED TO UPLOAD WHEN DONE TO REPOSITORY) - html file of the analysis notebook with the outputs already generated in a readable, executed fashion.
- bees_clean_with_climate.csv - A csv file containing the combined dataset of bumble bee obersations and temperature data used for all analysis in this project.

## How To Run:
*Environment Setup:*
We coded in Jupyter Notebook viles using Python version 3.14.2. Also, we  installed and imported the packages pandas, numpy, and altair, which would be used for analysis and visualizations. 
*Data Aquisition Steps:*
The raw data for our project was not bundled. We accessed the Bumble Bee Watch dataset [https://www.bumblebeewatch.org/] through GBIF [https://www.gbif.org/dataset/f1a4ce9a-97cd-4d35-bf5e-561f2f1c6d91?utm_source=chatgpt.com]. The raw dataset was downloaded and cleaned by removing likely duplicates of species, date, longitude and latitude, as well as only including observations with coordinates and a date. We removed repeat records of the same species at the same coordinates on the same day (48% of records), treating them as repeated photos of one sighting. The Bumble Bee Watch dataset did include a ‘number of individuals’ field, but it is 1 for 98% of records, so we use a binary presence indicator (was the species recorded) rather than counts. We divided North America into 1º latitude x longitude grid squares (around 110 x 80 km) and assign each observation to the square it falls in. For each square, we request daily Daymet (NASA) weather data [accessed https://www.earthdata.nasa.gov/data/projects/daymet] for 2010-2024 at the median location of its observations (since the Daymet data is more granular than 1º squares). From this, we calculate each square’s average June-August (summer) daily high for every year, and its long-term average across all years. Each bee observation is then joined to its square’s climate for that year and on average. 
Those that wish to reproduce this analysis may download the bees_clean_with_climate.csv file in the repository, which has already combined and cleaned the two data sources, resulting in 67,082 entries and 20 columns.
*Running Order:*
Once the dataset is aquired, the analysis notebook may be run in chronological order.

## Contribution Statement:
(ADD AS NEEDED)
Sara Salinas:
Jessica Strickland:
Anisha Sawhney:
Alicja Wolinska: