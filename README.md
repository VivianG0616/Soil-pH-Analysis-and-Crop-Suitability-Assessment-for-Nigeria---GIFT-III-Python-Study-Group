# Soil-pH-Analysis-and-Crop-Suitability-Assessment-for-Nigeria---GIFT-III-Python-Study-Group


A Python analysis of soil pH across Nigeria, built on the AfSIS Nigeria soil dataset (accessed via iSDA). It describes how pH varies, classifies each sample into an agronomic pH category, and translates the result into directional crop-suitability and liming guidance. 


# Key findings 
## Soil pH Summary

| Metric | Result | Observation |
|---|---:|---|
| Observations analysed | 4,157 | No missing pH values or duplicates; no observations removed |
| Mean pH | 5.918 | |
| Median pH | 5.963 | |
| Standard deviation | 0.480 | |
| pH range | 3.990 – 7.945 | |
| Outliers (1.5 × IQR) | 73 | 54 low and 19 high; all retained |
| Dominant pH class | Slightly acidic | 72.6% |
| Samples below pH 5.5 | 753 (18.1%) | |

## Crop Suitability Assessment

The following table shows the percentage of sampled locations with soil pH values falling within the recommended pH range for each crop.

| Crop | Suitable pH Range | Suitable Locations |
|---|---:|---:|
| Maize | 5.5 – 7.0 | 81.1% |
| Rice | 5.5 – 6.5 | 72.6% |
| Cassava | 5.5 – 6.5 | 72.6% |
| Groundnut | 6.0 – 7.0 | 45.6% |
| Cowpea | 6.0 – 7.0 | 45.6% |
| Tomato | 6.0 – 6.8 | 44.0% |

In short: soils are slightly acidic overall. Maize, rice and cassava match existing pH at most sampled locations. Groundnut, cowpea and tomato fall inside their preferred range at fewer than half. The most acidic areas are in the south (around 10°E 5°N and 5°E 7°N, mean pH about 5.3), so a single national recommendation would be misleading.

 
# Dataset
AfSIS Nigeria soil dataset (via iSDA): 4,157 samples and 24 variables, including coordinates, depth, pH and nutrient measurements. Two source types are present, afsis_wetchem (2,109) and afsis_spectral (2,048), and two depth categories, topsoil 0 to 20 cm (3,146) and subsoil 20 to 50 cm (1,011). Only pH, coordinates, source and depth are analysed. The raw file is never modified.

# Methodology
## Notebook Workflow

The analysis was carried out in seven steps:

| Step | Analysis Stage | Description |
|---|---|---|
| 1 | Data Import and Inspection | Import the CSV dataset and inspect rows, columns and data types. |
| 2 | Geographic Filtering | Filter the dataset to Nigeria's bounding box (2.7–14.7°E, 4.3–13.9°N). |
| 3 | Data Quality Assessment | Check for missing values, non-numeric entries, duplicates and data sources. |
| 4 | Descriptive Statistics | Calculate mean, median, standard deviation, quartiles and skewness. |
| 5 | Spatial Distribution | Create a spatial scatter plot showing soil pH distribution across Nigeria. |
| 6 | Exploratory Data Analysis | Generate histogram and box plot; identify IQR outliers; compare soil depths; classify pH levels; assess crop suitability; and study limitations.|


## Code highlights

## Geographic filtering (Step 2)
df_nigeria = df[
    (df["longitude"] >= 2.7) & (df["longitude"] <= 14.7) &
    (df["latitude"] >= 4.3) & (df["latitude"] <= 13.9)
].copy()

All 4,157 records fell inside the box, so none were removed. The samples actually span about 4.4 to 11.7°E and 5.2 to 11.6°N, which leaves the far north and the southern edge unsampled.

## Descriptive statistics (Step 4)
ph = df_clean["ph"]
print(f"Mean   : {ph.mean():.3f}")
print(f"Median : {ph.median():.3f}")
print(f"Std    : {ph.std():.3f}")
print(f"Skew   : {ph.skew():.3f}")


## Outliers with the 1.5 × IQR rule (Step 6)
Outliers are flagged, not removed.
q1, q3 = ph.quantile(0.25), ph.quantile(0.75)
iqr = q3 - q1
lower_fence, upper_fence = q1 - 1.5 * iqr, q3 + 1.5 * iqr
outliers = df_clean[(df_clean["ph"] < lower_fence) | (df_clean["ph"] > upper_fence)]
print(len(outliers))   # 73


# Agronomic pH classification (Step 6)
def classify_ph(value):
    if value < 4.5:
        return "Strongly acidic"
    elif value < 5.5:
        return "Acidic"
    elif value < 6.5:
        return "Slightly acidic"
    elif value <= 7.5:
        return "Near neutral"
    else:
        return "Alkaline"

df_clean["ph_class"] = df_clean["ph"].apply(classify_ph)


# Crop suitability (Step 6)
crop_ranges = {
    "Maize":     (5.5, 7.0),
    "Rice":      (5.5, 6.5),
    "Cassava":   (5.5, 6.5),
    "Groundnut": (6.0, 7.0),
    "Tomato":    (6.0, 6.8),
    "Cowpea":    (6.0, 7.0),
}

results = []
for crop, (low, high) in crop_ranges.items():
    suitable = ((df_clean["ph"] >= low) & (df_clean["ph"] <= high)).sum()
    results.append({"Crop": crop,
                    "Percent suitable (%)": round(100 * suitable / len(df_clean), 1)})

crop_df = pd.DataFrame(results).sort_values("Percent suitable (%)", ascending=False)


# Regional summary (Step 6)
Nearby sites are grouped into 1° cells to expose regional differences.
df_clean["lon_cluster"] = df_clean["longitude"].round(0)
df_clean["lat_cluster"] = df_clean["latitude"].round(0)

regional = (df_clean.groupby(["lon_cluster", "lat_cluster"])["ph"]
            .agg(["count", "mean", "median"]).round(2).reset_index())

            
### A caution: depth is confounded with measurement source
The raw comparison shows subsoil about 0.17 pH units more acidic than topsoil. A cross-tabulation shows that every subsoil sample is a spectral record, and all wet-chemistry records are topsoil, so method and depth are mixed together.

print(pd.crosstab(df_clean["source"], df_clean["depth_category"]))
print(df_clean.groupby(["source", "depth_category"])["ph"]
      .agg(["count", "mean"]).round(3))

## Soil pH by Data Source and Depth

| Data Source | Soil Depth | Sample Count (n) | Mean pH |
|---|---|---:|---:|
| afsis_spectral | 0–20 cm | 1,037 | 5.835 |
| afsis_spectral | 20–50 cm | 1,011 | 5.792 |
| afsis_wetchem | 0–20 cm | 2,109 | 6.019 |

Within spectral records the depth gap is only 0.04, so depth is not treated as a driver of pH in this dataset.


## Visualisations

The notebook generates and saves the following visualisations in the `figures/` directory:

| Figure | Description |
|---|---|
| `step5_spatial_ph_coloured.png` | Sampling sites coloured by soil pH |
| `step6_ph_histogram.png` | Frequency distribution of soil pH |
| `step6_ph_boxplot.png` | Box plot showing soil pH distribution and outliers |
| `step6_ph_by_depth.png` | Soil pH comparison by depth category |
| `step6_ph_classes.png` | Number of samples in each pH class |
| `step6_crop_suitability.png` | Crop suitability by percentage of sampled locations |
�

�

�

# Recommendations
Crop choice: maize, rice and cassava are broadly compatible with the sampled soils. Groundnut, cowpea and tomato need site selection or pH correction.
Liming: consider liming before planting pH-sensitive crops where pH is below 5.5, mostly in the southern clusters.
Test locally: base decisions on a pH test of the actual field, not on national or cluster averages.


### What this analysis can and cannot decide
It can identify broadly compatible crops and flag where liming may be needed. It cannot prescribe lime quantities (that needs texture, organic matter and a target pH) or guarantee yield, because pH ignores nutrients, rainfall, pests and management.


# Limitations
pH alone does not describe soil fertility.
Sampling is clustered and leaves large areas unsampled, so results describe sampled sites, not the whole country.
Spectral and wet-chemistry records are pooled and differ systematically (see the caution above).
No yield or crop data were used.
The analysis is descriptive. It does not model pH spatially or test causes.


# Future work
Add wet-chemistry data for the southern clusters to separate method effects from real acidity.
Bring in organic matter, nutrients and texture to support lime-requirement estimates.
Link pH patterns to crop yield data.


## Data source
AfSIS Nigeria soil dataset, accessed via iSDA. Please check the original data licence and cite the source in any reuse.

# Authors
Vivian Moyosore Gomes and Emmanuel Oladeji Mustapha
