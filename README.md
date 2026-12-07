# El Niño 2015/16 – Vegetation in Southeast Asia

**Environmental Informatics · HTW Berlin · Remote Sensing and Geospatial Data Analysis (2026)**

University project analyzing vegetation anomalies in maritime Southeast Asia during the strong 2015/16 El Niño event. The focus is on **kNDVI** (vegetation activity) and **GPP** (gross primary productivity) using Earth System Data Cube data.

## Questions and approach

- How did vegetation indicators differ from their seasonal baseline during El Niño 2015/16?
- Were anomalies spatially heterogeneous, and how did they develop over time?
- How do selected geographical regions around Sumatra and Borneo compare?

The notebook computes calendar-month baselines for **2001–2014** and examines monthly and seasonal anomalies. The analysis uses spatial subsets, coverage checks, area-weighted means and maps/time series; see the notebook for precise definitions, periods, and limitations.

## Tools

Python · Jupyter Notebook · xarray · NumPy · Pandas · Matplotlib · Cartopy · SciPy · Zarr

## Files

- [`El-Nino-SEA-Vegetation.ipynb`](El-Nino-SEA-Vegetation.ipynb) – documented analysis notebook
- [`requirements-vegetation.txt`](requirements-vegetation.txt) – Python dependencies
- [`results/`](results/) – selected generated visualizations and summary tables

## Running the notebook

1. Install packages: `python -m pip install -r requirements-vegetation.txt`
2. Open `El-Nino-SEA-Vegetation.ipynb` in Jupyter or VS Code, using the Python environment above.
3. Run the cells in order. **Internet access is required** for the initial Earth System Data Cube retrieval; the source may change or be temporarily unavailable.

Generated NetCDF caches and virtual environments are deliberately excluded. Re-running has not been validated in every environment; the notebook is shared primarily as a documented academic analysis and portfolio sample.

## Data, attribution, and limitations

- **Data:** Earth System Data Cube (ESDC), version 3.0.2. The notebook contains the dataset endpoint and records the selected geographical and temporal subsets. Please consult the dataset provider's conditions before redistributing source datasets.
- **Mapping:** Cartopy uses Natural Earth geographic features; consult Natural Earth's applicable terms when reusing derived map assets.
- **Methodological basis:** University course materials and introductory xarray exercises. See the notebook's interpretation and limitations section.
- **Context:** This was a course/group project; this repository presents the vegetation-analysis workstream. Contributions and supporting materials from others should be credited where applicable. AI assistance was used during development and review; methods and results should be independently checked before scientific reuse.

**Limitations:** Reference and analysis periods are deliberately limited, missing data can affect spatial averages, rectangular regional subsets do not match political or island boundaries, and differences between maps do not by themselves establish causality or statistical significance.

## Status

Academic project / reproducibility-oriented portfolio sample, **not an operational forecasting system**.
