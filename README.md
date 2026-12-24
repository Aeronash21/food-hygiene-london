# Food hygiene ratings and deprivation in London

A data visualisation project on London's food businesses. It looks at how Food Hygiene Rating Scheme ratings vary by business type and neighbourhood deprivation, and how up to date the ratings are.

## Research questions

1. How do food hygiene ratings differ between types of food business, and which of the three inspection scores most often lies behind a low rating?
2. Is there a relationship between neighbourhood deprivation and food hygiene ratings across London, and does it hold once business type is taken into account?
3. How up to date are the ratings on display: how long has it been since businesses were last inspected, and does this vary by borough, business type or level of deprivation?

## Repository contents

| Path | Contents |
| --- | --- |
| `food_hygiene_london.ipynb` | The analysis notebook |
| `data/processed/` | The London data used in the analysis |
| `data/raw/` | Original downloads. Not committed, because the files are large; the notebook downloads them again |
| `figures/` | Charts used in the report |

## Data sources

- **Food Standards Agency**, Food Hygiene Rating Scheme open data: one XML file per London local authority. https://ratings.food.gov.uk/open-data
- **Ministry of Housing, Communities and Local Government**, English Indices of Deprivation 2025, File 7. https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025
- **Office for National Statistics**, Postcode to OA (2021) to LSOA to MSOA to LAD Best Fit Lookup in the UK. https://geoportal.statistics.gov.uk/

## How to run

1. Use Python 3 with pandas, requests, matplotlib and seaborn. Anaconda includes all four.
2. Download the ONS postcode lookup by hand and save it as `data/raw/ons_postcode_lsoa_lookup.csv`. Section 2.3 of the notebook gives the steps.
3. Open `food_hygiene_london.ipynb` and run all cells. The FSA and deprivation files download automatically.
