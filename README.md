# Food hygiene ratings and deprivation in London

This is a data visualisation project on food hygiene ratings in London and whether they are linked to deprivation.

## Research questions

1. How do hygiene ratings differ between types of food business, and which inspection score is usually behind a low one?
2. Are ratings worse in more deprived parts of London, and is that still true when comparing the same type of business?
3. How long ago were businesses last inspected, and does it depend on borough, business type or deprivation?

## Contents

| Path | Contents |
| --- | --- |
| `foodHygieneLondon.ipynb` | All the code and charts |
| `data/processed/` | London data used in the analysis |
| `data/raw/` | Original downloads, too big for GitHub |
| `figures/` | Charts used in the report |

## Data

- [Food hygiene ratings](https://ratings.food.gov.uk/open-data), Food Standards Agency
- [English Indices of Deprivation 2025, File 7](https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025), Ministry of Housing, Communities and Local Government
- [Postcode to LSOA lookup, May 2026](https://geoportal.statistics.gov.uk/), Office for National Statistics

## Running it

The notebook needs Python 3 with pandas, requests and matplotlib. Before running it, download the postcode lookup using the link in section 2.3, as this is the only file the code does not fetch by itself.