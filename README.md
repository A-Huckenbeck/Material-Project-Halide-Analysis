## Lithium Halide Electrolyte Database

An open database of lithium halide species relevant to all solid state batteries, combining computational screening for the data gathered from Materials Project with a curated collection of experimentally reported Ionic conductivities.

# Status: Work in progress: 12 out of 60 species have been curated so far (updated 2026-12-02)

Experimental conductivities are added manually over time, each traced to its primary source. See the curation status.

# Why a database on halide electrolytes ?

Halide solid electrolytes (Li3MX6, Li2MX4, LiMX4, ...) have reappeared as leading candidates for all solid state batteries after Asano et al. (2018). However, the experimental literature remains scattered across several decades (from Weppner and Huggins in 1977 to today), and no public dataset connects computed stability with reported ionic conductivities. This database aims to fill that gap, one verified value at a time. (it might save us from a few headaches)

# Contents

|File|Description|
|-|-|
|data/halides_ranking.csv|59 Lithium halide compositions from Materials Project: Stability (eV above hull), polymorphism, structural spread|
|data/halides_ranked_and_conductivity.csv|Same file as the previous one with the addition of the curated experimental conductivities (S/cm), temperature, methods, and data status.|
|scripts/|The Python scripts to use Materials Project's API, filtering, polymorph ranking, etc|

# Data Description

Each species carries:
1. **Computed Fields** (Materials Project): Formula, Material ID, Space group, Stability (eV above Hull), number of polymorphs, energy spread (meV).
2. **Curated Fields** From primary literature, where available:
   - Conductivity_S/cm: As reported in the source paper (unit convention: S/cm)
   - Temperature_C: The measurement temperature in °C
   - Method: Measurement method as reported by the authors (e.g. AC impedance (complex plane 50Hz-100kHz), EIS, Two-probe AC (10kHz).)
   - Source: The DOI of the primary paper
   - Data_Status: See the [data status table](#data-status-table)

# Data Status Table

|Status|Meaning|
|-|-|
|Measured|Conductivity curated, Values and DOI present|
|Searching|Currently searching for literature|
|Not_Reported|Searched fairly hard but no experimental conductivity data was reported in the literature|
|Hypothetical|Materials Project predicted phases with no known synthesis or a literature gap, documented as a feature|

The distinction between Not_Reported and Hypothetical matters as the first says that the compound exists but has not been measured yet, the second says it may never have been synthesized in the first place.
Compositions marked Hypothetical are potential synthesis candidates.

# Notes on the method

- **Stability cutoff**: In order to weed out unstable compounds, a cutoff value of 0.10 eV was put in place. species with an energy above hull higher than this cutoff were culled from the dataset, those within remained, this cutoff value was chosen after investigating the paper by Wenhao Sun et al. Science Advances DOI: https://doi.org/10.1126/sciadv.1600225
- **Curation criterion**: **Only pure material will be reported**, a conductivity is only recorded if and only if the pure material has been measured. No composites, doped, or nano structured materials. For exemple Li₃GaF₆ had a reported value of 10⁻⁴ S/cm (source: Hu et al. (Energy Storage Materials 28, 37, 2020, DOI: 10.1016/j.ensm.2020.02.018)), however it refers to an ionic liquid decorated nano composite, it therefore remains in the Not_Reported category.
- **Literature-only entries**: Some compositions have been synthesized and characterized in the primary literature but have no corresponding Materials Project phase at the time of the download. These rows carry an empty Material ID and empty computed fields. They are the opposite of the Hypothetical status (for example Li3TiCl6 Wang et al., Nature Communications 14, 1396 (2023), DOI: 10.1038/s41467-023-37122-7 — Li₃TiCl₆).
- **Values are total conductivities**: (bulk and grain boundary) unless the source explicitly separates them, which is the common practice in EIS curation.
- **Conductivity values are not normalized to a common temperature !**: Values at different temperatures are not directly comparable, compare them within sources only
- **Iron containing phases**: They carry additional uncertainty from their magnetic state dependence in DFT (GGA+U choices affect hull distance)
- **Methods are reported as described by the original authors**: Where useful for analysis, we classify them separately (impedance spectroscopy vs fixed frequency AC vs DC polarization): The technique called EIS today was practiced under different names in 1977.

# Sources

**Sources found so far**:
- Weppner & Huggins, J. Electrochem. Soc. 124, 35 (1977), DOI: 10.1149/1.2133238 — LiAlCl₄
- Esaka, Okuyama & Iwahara, Solid State Ionics 34, 201 (1989), DOI: 10.1016/0167-2738(89)90040-4 — Li₃AlF₆, Li₃TiF₆
- Molaiyan et al., Materials & Design 227, 111690 (2023), DOI: 10.1016/j.matdes.2023.111690 — Li₃InCl₆
- Yu et al., Nano Energy 77, 105097 (2020), DOI: 10.1016/j.nanoen.2020.105097 — Li₃YBr₆
- Flores-González et al., Chem. Sci. 16, 23299 (2025), DOI: 10.1039/d5sc03999a — LiGaBr₄, LiGaCl₄ (LiGaCl₄ value from Table S21 of the SI)
- Liang et al., J. Am. Chem. Soc. 142, 7012 (2020), DOI: 10.1021/jacs.0c00134 — Li₃ScCl₆
- Shi et al., Adv. Funct. Mater. (2023), DOI: 10.1002/adfm.202213638 — Li₃ErBr₆
- Baumgärtner et al., ACS Energy Lett. 10, 5891 (2025), DOI: 10.1021/acsenergylett.5c02476 — Li₂FeCl₄
- Kanno, Takeda, Mori & Yamamoto, Chem. Lett. 16, 1465 (1987), DOI: 10.1246/cl.1987.1465 — Li₆FeCl₈
- Wang, Gu, Xi, Hu & Ma, Nat. Commun. 14, 1396 (2023), DOI: 10.1038/s41467-023-37122-7 — Li₃TiCl₆

**Background references**:
- Asano, Sakai, Ouchi, Sakaida, Miyazaki & Hasegawa, Advanced Materials 30, 1803075 (2018), DOI: 10.1002/adma.1803075
- Nie, Hu & Li, Interdisciplinary Materials (2023), DOI: 10.1002/idm2.12090

# Using this data easily

```
import pandas as pd 
df = pd.read_csv("data/halides_ranked_and_conductivity.csv")
measured = df[df.Data_Status == "Measured"]
```

# License

- **Code** (Scripts, pipeline): MIT => See LICENSE
- **Data** (CSV files): CC BY 4.0 => See LICENSE-DATA
- **MATERIALS PROJECT Data**: Derived from the Materials project, which should be cited independently as per their terms of use.

# Citation

If you use this data, please cite [DOI Zenodo when published] and the primary sources listed in each row, the experimental values here are measurements made by the original authors, and the credit belongs to them.

# Contact

Alex Huckenbeck, alexhuckenbeck@gmail.com

Suggestions, corrections, and missing values are welcome via the issues or pull requests. If you have measured a conductivity for one of the Not_Reported compositions, please open an issue, that is exactly what this database needs !
