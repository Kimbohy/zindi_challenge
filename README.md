# Biodiversity Data Challenge (Frog Challenge)

Competition link:
<https://zindi.africa/competitions/ey-biodiversity-challenge>

## Overview

Welcome to the EY Biodiversity Data Challenge. This challenge is designed for beginner and intermediate data science participants and focuses on predicting frog presence using climate and water-balance variables from the TerraClimate dataset.

Data challenges provide practical, hands-on experience to:

- Apply machine learning in a real-world context
- Build and test hypotheses with environmental data
- Improve analytical and problem-solving skills
- Explore how data can support biodiversity conservation

## Challenge Objective

Build a machine learning classification model to predict frog presence (`Occurrence_Status = 1`) or non-presence (`Occurrence_Status = 0`) at specific locations in southeastern Australia.

The model should:

- Use TerraClimate-derived predictor variables
- Be trained on frog observations from November 2017 to November 2019
- Be evaluated on the provided validation coordinates (`Test.csv`)
- Optimize F1-score (benchmark starting point is approximately `0.695`)

## Why Frog Biodiversity Matters

Frogs are widely considered ecological indicators (environmental bellwethers):

- Their decline can signal ecosystem stress and environmental damage
- Larval frogs help clean waterways by feeding on algae
- Adult frogs help control insect populations (including mosquitoes)
- Frogs are also a key food source for other species

Monitoring frog presence can therefore provide valuable signals for ecosystem health and biodiversity conservation.

## Why TerraClimate Data Is Used

TerraClimate offers monthly global climate and water-balance data at approximately 4 km resolution from 1958 to present. Frogs are highly sensitive to moisture and temperature, making these variables useful proxies for habitat suitability.

### TerraClimate Variables

Measured variables:

- `tmax` (maximum temperature)
- `tmin` (minimum temperature)
- `vap` (vapor pressure)
- `ppt` (precipitation accumulation)
- `srad` (downward surface shortwave radiation)
- `ws` (wind speed)

Derived variables:

- `aet` (actual evapotranspiration)
- `pet` (reference evapotranspiration)
- `q` (runoff)
- `def` (climate water deficit)
- `soil` (soil moisture)
- `swe` (snow water equivalent)
- `pdsi` (Palmer Drought Severity Index)
- `vpd` (vapor pressure deficit)

## Study Region and Datasets

The challenge focuses on southeastern Australia.

Training data contains:

- 3,792 frog presence locations
- 2,520 frog non-presence locations

Validation data contains:

- 2,000 locations for prediction

The broader source data originates from GBIF and FrogID expert-validated records.

## Repository Contents

1. `Biodiversity_Challenge_Overview_Zindi.docx`: Challenge overview document
2. `Biodiversity_Challenge_Benchmark.ipynb`: Benchmark notebook and baseline workflow
3. `TerraClimate.ipynb`: TerraClimate sample notebook to produce climate layers (GeoTIFF)
4. `requirements.txt`: Python dependencies
5. `Training_Data.csv`: Labeled training coordinates and target values
6. `Test.csv`: Validation coordinates for final predictions
7. `SampleSubmission.csv`: Example submission format

## Participant Workflow

### 1) Understand the problem and data

- Review target definition: frog presence/non-presence
- Inspect `Training_Data.csv` for labels and coordinate structure
- Confirm the prediction requirement for all rows in `Test.csv`

### 2) Set up environment

- Use Jupyter Notebook or JupyterLab
- Install dependencies from `requirements.txt`
- Local machine is sufficient (benchmark tested on standard laptop hardware)

Example setup:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3) Build and improve model

- Start with `Biodiversity_Challenge_Benchmark.ipynb`
- Extend beyond the benchmark by:
- Using more TerraClimate variables
- Testing different temporal windows/statistics
- Trying scaling/normalization strategies
- Comparing model families (Random Forest, SVM, CNN-inspired tabular approaches, and other common methods)

### 4) Predict on validation set

- Generate predictions for all coordinates in `Test.csv`
- Export predictions in the expected submission format
- Track F1-score and iterate to improve performance

## Challenge Rules (Important)

- Do not use latitude/longitude as predictor variables
- Latitude/longitude can only be used for querying/extracting TerraClimate environmental features
- Use only TerraClimate as the predictor data source
- You may adjust non-presence sampling strategy for experiments if needed
- Any common machine learning method is allowed

## Suggested Modeling Improvements

- Use all available TerraClimate variables
- Engineer aggregated climate statistics over multiple months
- Explore lag features and seasonality signals
- Address class balance where appropriate
- Run cross-validation and track robust metrics
- Analyze feature importance and error patterns

## References

1. TerraClimate - Microsoft Planetary Computer
2. Wikipedia - Frogs
3. GBIF - Global Biodiversity Information Facility
4. Rowley JJL, Callaghan CT (2020). The FrogID dataset: expert-validated occurrence records of Australia's frogs collected by citizen scientists. ZooKeys 912: 139-151. <https://doi.org/10.3897/zookeys.912.38253>
5. Campbell KS, Baltensperger AP, Kerby JL (2024). Random Frogs: using future climate and land-use scenarios to predict amphibian distribution change in the Upper Missouri River Basin. Landscape Ecology 39, 61. <https://doi.org/10.1007/s10980-024-01841-z>

## Quick Start

1. Install dependencies
2. Run `TerraClimate.ipynb` to generate climate features if needed
3. Run `Biodiversity_Challenge_Benchmark.ipynb`
4. Improve feature engineering and model selection
5. Predict on `Test.csv` and prepare submission output
