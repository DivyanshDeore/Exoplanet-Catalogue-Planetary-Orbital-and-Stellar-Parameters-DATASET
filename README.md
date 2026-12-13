# Exoplanet-Catalogue-Planetary-Orbital-and-Stellar-Parameters-DATASET

# Exoplanet Catalogue: Planetary, Orbital and Stellar Parameters

A compiled exoplanet dataset containing **6,470 records and 703 features**, covering planetary characteristics, orbital parameters, and host-star properties. This dataset is intended for astronomical research, exploratory data analysis, statistical analysis, and machine learning applications.

---

## About the Dataset

The Exoplanet Catalogue is a structured collection of confirmed exoplanet records and their associated planetary, orbital, and stellar parameters.

The dataset was independently compiled using data from the **NASA Exoplanet Archive – Planetary Systems Composite Parameters (PSCompPars)** table.

It brings together a wide range of astronomical measurements in a single CSV file, making it useful for researchers, students, data analysts, and machine learning practitioners.

### Dataset Highlights

| Property | Details |
|---|---|
| Dataset Name | Exoplanet Catalogue: Planetary, Orbital and Stellar Parameters |
| Total Records | 6,470 |
| Total Features | 703 |
| File Format | CSV |
| Dataset Type | Structured Tabular Data |
| Domain | Astronomy and Astrophysics |
| Primary Source | NASA Exoplanet Archive |
| Source Table | Planetary Systems Composite Parameters (PSCompPars) |
| Source DOI | 10.26133/NEA13 |

---

## Dataset Contents

The dataset contains several categories of astronomical information.

### 1. Planetary Parameters
Information describing the physical characteristics of exoplanets.

Examples:
- Planetary radius
- Planetary mass
- Planet density
- Equilibrium temperature
- Planetary composition-related measurements, where available

### 2. Orbital Parameters
Information describing the orbit of a planet around its host star.

Examples:
- Orbital period
- Orbital eccentricity
- Semi-major axis
- Orbital inclination
- Insolation flux

### 3. Stellar Parameters
Information about the stars around which exoplanets orbit.

Examples:
- Stellar mass
- Stellar radius
- Stellar temperature
- Stellar metallicity
- Stellar surface gravity
- Stellar age, where available

### 4. System and Identification Parameters
Information used to identify and describe planetary systems and their associated records.

---

## Repository Structure

```text
Exoplanet-Catalogue-Planetary-Orbital-and-Stellar-Parameters-DATASET/
│
├── nasa_exoplanet_archive_data.csv
│
└── README.md
```

---

## Download the Dataset

The complete dataset is available in this repository.

**File:** `nasa_exoplanet_archive_data.csv`

To download:

1. Open the CSV file in this repository.
2. Click the Download Raw File button.
3. Save the file to your computer.

You can also clone the repository:

```bash
git clone https://github.com/DivyanshDeore/Exoplanet-Catalogue-Planetary-Orbital-and-Stellar-Parameters-DATASET.git
```

---

## How to Use the Dataset

You can load the dataset using Python and Pandas.

```python
import pandas as pd

# Load the dataset
df = pd.read_csv("nasa_exoplanet_archive_data.csv")

# Display the first five records
print(df.head())

# Display dataset dimensions
print("Dataset Shape:", df.shape)

# Display column information
print(df.info())

# Generate descriptive statistics
print(df.describe())
```

### Applications

This dataset can be used for:

- Exoplanet data exploration and visualization.
- Planetary radius and mass analysis.
- Orbital parameter analysis.
- Host-star characteristic analysis.
- Machine learning-based exoplanet prediction.
- Statistical studies of planetary systems.
- Educational and academic research projects.

---

## Data Source and Attribution

The dataset was compiled using publicly available astronomical data from:

**NASA Exoplanet Archive**

Website: https://exoplanetarchive.ipac.caltech.edu/

Source Table: Planetary Systems Composite Parameters (PSCompPars)

Source DOI: https://doi.org/10.26133/NEA13

The original astronomical observations and measurements belong to their respective sources and publications.

This repository represents an independent compilation of publicly available data. It is not an official NASA dataset publication, NASA product, or NASA-endorsed project.

Please acknowledge the NASA Exoplanet Archive and the original data sources when using the underlying astronomical data in research or publications.

---

## Important Notes and Limitations

- Not every parameter is available for every exoplanet.
- Missing values may occur across different columns.
- Measurements can originate from different research publications and observational methods.
- Composite parameters may not necessarily represent a single internally consistent set of measurements.
- Users should inspect missing values, units, uncertainties, and parameter references before performing scientific analysis.
- This dataset should not be treated as a substitute for checking the original scientific publications.

For detailed column definitions, refer to the official parameter documentation:

https://exoplanetarchive.ipac.caltech.edu/docs/API_PS_columns.html

---

## Related Project

This dataset can also be used as a knowledge source for machine learning and expert-system applications.

**AstroExpert – Exoplanet Habitability and Analysis**

An independent project exploring exoplanet information and data-driven analysis.

---

## Citation

If you use this dataset, please acknowledge its original data source.

**NASA Exoplanet Archive citation:**

NASA Exoplanet Archive. Planetary Systems Composite Parameters Table (PSCompPars). DOI: https://doi.org/10.26133/NEA13

For the original archive reference and acknowledgement guidelines:

https://exoplanetarchive.ipac.caltech.edu/docs/acknowledge.html

---

## Author and Maintainer

**Divyansh Deore**

GitHub: https://github.com/DivyanshDeore

This repository is maintained as an independent academic and data science project.

---

## Contributions

Suggestions, corrections, and improvements are welcome.

If you find an issue or have suggestions for improving the dataset documentation, feel free to open a GitHub Issue or submit a Pull Request.

---

**Explore. Analyze. Discover Exoplanets.**
