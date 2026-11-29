# Exploring Urban Mobility and Public Transport Performance using Tableau

An interactive visual analytics project exploring Berlin micro-mobility station telemetry, fleet distribution, spatial capacity, and operational risk using Python and Tableau[cite: 4].

---

## Overview

This project turns Berlin micro-mobility station data into spatial views, dynamic KPI indicators, and operational health monitors to support resource allocation and urban mobility analysis[cite: 4].

The analytical suite is structured around key operational questions:
- How parameter-driven switches (fleet counts, dock counts, or operational thresholds) reflect network scale
- Where stations cluster across Berlin and where coverage gaps appear
- How fleet inventory is distributed across vehicle categories and Cardinal Zones (`Central`, `East`, `North`, `South`, `West`)
- How total dock capacity compares with available bikes and open docks across zones
- Which regional sectors or asset-zone combinations show elevated risk or supply imbalances
- How station counts compare across Jelbi / Mobilitätsstation hubs and standard docks[cite: 4]

---

## Data Preparation

- **Source Format:** Nested JSON telemetry covering station metadata, coordinates, dock capacity, operational status flags (`is_installed`, `is_renting`, `is_returning`, `is_virtual_station`), and vehicle availability (`vehicle_types_available`)[cite: 4].
- **Preprocessing (`Python` / `ast`):** Parsed stringified dictionary structures into Python dictionaries, mapped numeric vehicle identifiers to category names, and flattened vehicle availability into individual columns keyed by `station_id` (`Smart bike`, `Mechanical`, `E-bike`, `cargo`, `E-scoter`, and `Ebike Kid`)[cite: 4].

---

## Tableau Parameters & Calculated Fields

### Parameters
- **Geographic Zone Filter:** `All`, `Central (Inside Ringbahn)`, `Outer (Outside Ringbahn)`[cite: 4]
- **Operational Threshold:** Numeric slider (`0` to `1`, step `0.05`, default `0.10`) for flagging critical stockout/risk status[cite: 4]
- **Selected Metric:** Switches primary KPIs (`Available Fleet Count`, `Station Capacity`, `Occupancy Utilization Rate`, `Stockout Vulnerability`, `Dock Overflow Risk`, `Inefficiency Hotspots`)[cite: 4]
- **Station Classification Filter:** `All`, `Jelbi Hubs`, `Standard Street Docks`, `Mobilitätsstation Hubs`[cite: 4]
- **Status Metrics:** `Installed`, `Renting`, `Returning`[cite: 4]
- **Vehicle Type:** `All`, `Smart Bikes`, `Mechanical Pedal Bikes`, `E-Bikes`, `Cargo Bikes`, `E-scooters`, `E-Bike kid`[cite: 4]

### Calculated Fields
- **Spatial & Infrastructure Grouping:** `Capacity Tier` (Large Hub `>13`, Medium Dock `6-12`, Small Dock `<=5`), `Cardinal Zone`, `Hubs Filter`, `Station Classification`, `Zone Filter`[cite: 4]
- **Dynamic Metrics & Risk Flags:** `Threshold Status` (`RISK` vs. `NORMAL`), `Count Station` (LOD expression), `Display Card`, `Status`, `Vehicle Type Filter`[cite: 4]
- **Numeric Status Flags:** `Installed Numeric`, `Renting Numeric`, `Returning Numeric`[cite: 4]

---

## Visualizations & Dashboards

1. **KPI Metric Card (`Available Fleet Count All`):** Parameter-driven readout of fleet availability and network metrics[cite: 4].
2. **Spatial Distribution & Station Status:** Map of Berlin stations colored by capacity tier, highlighting high density around the center/Ringbahn and sparser coverage in outer areas[cite: 4].
3. **All Mobility Asset:** Horizontal bar chart comparing inventory volume across vehicle classes, showing strong dominance by `Smart bike` and `Mechanical` over specialized fleets[cite: 4].
4. **Zonal Capacity & Asset Utilization Breakdown:** Stacked bar chart comparing total capacity, available bikes, and free docks across Cardinal Zones[cite: 4].
5. **Zonal Station Health Distribution:** 100% stacked bar chart comparing `RISK` vs. `NORMAL` station shares by zone using the `Operational Threshold` parameter[cite: 4].
6. **Fleet Density Heatmap:** Cross-tabulation matrix of vehicle counts across Cardinal Zones and asset classes[cite: 4].
7. **Hub Filtered Inventory (`All at Stations`):** Compares station counts across Jelbi/Mobilitätsstation hubs and standard docks[cite: 4].
8. **Inventory Availability by Zone:** Compares available bike counts across `Central`, `South`, `East`, `North`, and `West`[cite: 4].
9. **Installed Station Status Audit:** Tracks station counts by status metric across Cardinal Zones[cite: 4].
10. **Station Tooltip Detail:** Interactive tooltip sheet displaying station-level bike and dock availability[cite: 4].
11. **Sanity Checks (Vehicle Inventory & Stations):** Validation views reconciling zonal totals against network-wide counts[cite: 4].
12. **Composite Dashboards:**
    - **Dashboard 01 (`01 Mobility Network & Station Status Audit`):** Combines KPI card, spatial map, installed station audit, and zonal health distribution[cite: 4].
    - **Dashboard 02 (`02 Fleet Inventory & Zonal Capacity Monitor`):** Combines asset distribution, fleet density heatmap, zonal availability, capacity breakdown, and hub comparison[cite: 4].

---

## Repository Contents

- `VSST_REPORT.pdf` — Project report covering data overview, parameters, calculated fields, visualizations, dashboards, and conclusions[cite: 4].
- Python preprocessing script(s) and Tableau workbook (`.twbx`) — *Add exact filenames here if included in the repo.*

---

- **Author:** Yukthi Raghunath Shashikala[cite: 4]
