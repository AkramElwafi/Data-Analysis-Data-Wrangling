# Data Wrangling (SpaceX Falcon 9)

## Overview
This module cleans and prepares the SpaceX launch dataset and engineers the binary target `Class` to indicate first-stage landing success.

## What we did
- Loaded dataset from the Skills Network URL used in the notebook.
- Assessed missingness and data types.
- Summarized launch counts by `LaunchSite` and orbit distribution.
- Mapped textual `Outcome` values (e.g., True/False ASDS/RTLS/Ocean, None) into a binary label:
  - `Class = 1` for successful landings (ASDS or RTLS)
  - `Class = 0` for unsuccessful/none outcomes
- Computed success rate and exported the prepared dataset to `dataset_part_2.csv`.

## Key steps (notebook cells)
- Inspect missing values and dtypes
- Value counts for `LaunchSite` and `Orbit`
- Build `landing_outcomes` and `bad_outcomes` sets
- Create `Class` list and add to dataframe
- Save CSV for downstream modeling

## How to run
Open the notebook and run cells top-to-bottom. The output CSV is written locally as `dataset_part_2.csv`.

## File
- `Data Wrangling.ipynb`
