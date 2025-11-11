# NY Taxi Trip Analysis – June 2020

The goal is to explore **hourly pickup patterns**, **detect peak hours**, and **identify high-demand zones (hotspots)** during those peak times.

---

## Dataset

- **Yellow Taxi Trip Records – June 2020**  
  Source: [Kaggle - NYC Yellow Taxi Trip Data 2020-2019](https://www.kaggle.com/datasets/microize/newyork-yellow-taxi-trip-data-2020-2019/data?select=yellow_tripdata_2020-06.csv)  
  File: `yellow_tripdata_2020-06.csv`

- **Taxi Zone Lookup Table**  
  File: `taxi+_zone_lookup.csv`  
  Contains mapping between `LocationID`, `Borough`, and `Zone` names.

---

## Project Structure

> **Note**: The large CSV file is **not included** in this repo. Download it from the Kaggle link above.

---

## Analysis Overview

### 1. **Hourly Distribution of Pickups**
- Convert pickup datetime to `pickup_hour`
- Visualize number of trips per hour using a bar chart

### 2. **Peak Hour Detection**
- Calculate **mean** and **standard deviation** of hourly trip counts
- Define **peak threshold** = `mean + 1 * std`
- Highlight peak hours in red on the chart

### 3. **Hotspot Detection During Peak Hours**
- Filter trips occurring only in **peak hours**
- Count pickups by `PULocationID`
- Merge with zone lookup to get **Zone** and **Borough**
- Display **top 15 hotspots** in console
- Plot **top 30 high-demand zones** with horizontal bar chart

---

## Key Findings (June 2020)

- **Peak hours**
- **Mean hourly trips**
- **Peak threshold**
- **Top hotspot**
- **Borough dominance**

*(Exact values printed in output)*

---

## Requirements

```bash
pip install pandas matplotlib
