# Wind Dataset

A collection of wind data CSV files for several U.S. regions, including original datasets, reduced-parameter versions, and versions with injected anomalies at different levels.


## Regions

| Code / Prefix | Region |
|---|---|
| `Cali` | California |
| `Eastcoast` | East Coast |
| `Westcoast` | West Coast |
| `MN` | Minnesota |
| `ND` | North Dakota |
| `SD` | South Dakota |

## Repository Structure

### Original data
Raw data for each region, before any processing.

- `Cali_original.csv`
- `eastcoast_original.csv`
- `westcoast_original.csv`
- `Site (Minnesota)_original.csv`
- `nd_original.csv`
- `sd_original.csv`
- `110876-2012.csv` 

### Parameter subsets
Versions of each regional dataset restricted to a given number of parameters (variables).

| Pattern | Description |
|---|---|
| `<Region>_1parameter.csv` | Single-parameter version (e.g. `MN_1parameter.csv`, `ND_1parameter.csv`, `SD_1parameter.csv`, `Eastcoast_1parameter.csv`, `Westcoast_1parameter.csv`, `Cali_1 Parameter.csv`) |
| `<Region>_3parameters.csv` | Three-parameter version (e.g. `MN_3parameters.csv`, `ND_3parameters.csv`, `SD_3parameters.csv`, `Eastcoast_3parameters.csv`, `Westcoast_3parameters.csv`, `Cali_3_parameters.csv`) |
| `Cali_3_parameters_Surface.csv` | Three-parameter California data at surface level |


### Noisy / perturbed versions (`N25_*`, `N50_*`)
Versions of the data with noise or missing values at 25% and 50% levels.

- `N25_Cali.csv`, `N25_Eastcoast.csv`, `N25_Westcoast.csv`, `N25_MN.csv`, `N25_ND.csv`, `N25_SD.csv`
- `N50_Cali.csv`, `N50_Eastcoast.csv`, `N50_Westcoast.csv`, `N50_MN.csv`, `N50_ND.csv`, `N50_SD.csv`


### Injected datasets (`injected_*`)
Datasets with synthetic anomalies/faults injected at 25%, 50%, and 75% levels.

- Minnesota: `injected_MN_25.csv`, `injected_MN_50.csv`, `injected_MN_75.csv`
- North Dakota: `injected_ND_25.csv`, `injected_ND_50.csv`, `injected_ND_75.csv`
- South Dakota: `injected_SD.csv`, `injected_SD_25.csv`, `injected_SD_50.csv`, `injected_SD_75.csv`

> TBD: Describe the injection method (type of anomaly, what the percentage refers to) and whether labels are included.


## Data Source

TBD: Cite the original source (e.g. NREL Wind Toolkit, NOAA, etc.)

## Usage

```python
import pandas as pd

df = pd.read_csv("MN_3parameters.csv")
print(df.head())
```

Load an original file and a perturbed version to compare:

```python
orig = pd.read_csv("nd_original.csv")
injected = pd.read_csv("injected_ND_25.csv")
```

## Citation

```bibtex
@misc{wind_dataset,
  author = {Bou, Huda},
  title  = {Wind Dataset},
  year   = {2021},
  url    = {https://github.com/HudaBou/Wind_dataset}
}
```


## Contact

Maintained by [@HudaBou](https://github.com/HudaBou).
