# IoT Network Traffic Analysis using PySpark

**Status:** In Progress — data processing and exploratory visualisation workflow; not a trained malware-detection model.

## Project Overview
Process labelled IoT network connection records and explore communication patterns over time.

## Dataset
Two labelled CTU-IoT connection-log CSV files are referenced in the notebook: CTU-IoT-Malware-Capture-3-1conn.log.labeled.csv and CTU-IoT-Malware-Capture-1-1conn.log.labeled.csv. The notebook does not report a verified total row count.

## Tools & Technologies
Python, Apache PySpark, Pandas, Plotly

## Methodology
- Loaded pipe-delimited CSV files with Spark schema inference.
- Converted Unix timestamps into timestamp values and renamed source/destination IP and port fields.
- Profiled distinct values and identified a constant field (missed_bytes) for removal.
- Recast selected network metrics as numeric values and filled missing numeric/categorical values using explicit placeholders.
- Compared distinct source and destination IP sets using a broadcast join.
- Created day-, hour- and minute-level time buckets and grouped event counts by label for Plotly line charts.

## Key Results
- The notebook reports a time range from 9 May 2018 to 21 May 2018.
- Distinct-value profiling identified missed_bytes as a constant field in the analysed data.
- The notebook performs source-IP/destination-IP intersection analysis and prepares time-series counts grouped by label.

## Limitations & Notes
- No completed malware classifier, detection accuracy, precision/recall or validated threat-detection result is shown in this notebook.
- The notebook references local Colab file paths; users must obtain the datasets separately and update file paths before rerunning.

## Repository Contents
- `README.md` — project overview, methodology, results and limitations.
- `project-summary.pdf` — concise project summary.
- Notebook (`.ipynb`) — original working notebook, where included.

## How to Run
1. Open the notebook in Google Colab or Jupyter.
2. Install the required libraries if they are not already available.
3. Obtain the source dataset separately; do not expect large/raw datasets to be included in this repository.
4. Update file paths to match your environment.
5. Run the notebook cells in order.

> This repository documents an academic/practice project. Findings are descriptive and should not be interpreted as proof of causation or commercial impact.
