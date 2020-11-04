## Cross Border (CB) Model ActivitySim Implementation Plan

## Space
ActivitySim operates on three types of zones - microzones, tazs, and taps.  In order to represent Mexican Colonias (zones) and Ports of entry (POE) in the model, each Colonia and POE is considered a microzone and added to every microzone input file.  This allows us the ability to re-use existing ActivitySim components, which is important for the long term sustainability of the new model implementation.

## ActivitySim model step (or submodels)
The CB model implemented in ActivitySim model steps will be:
```
  - models:
  - initialize_landuse
  - compute_accessibility
  - initialize_households
  - initialize_tours
  - tour_origin_and_destination
  - tour_scheduling
  - tour_mode_choice
  - stop_frequency
  - trip_purpose
  - trip_destination
  - trip_scheduling
  - trip_mode_choice
  - write_trip_matrices
  - write_tables
```

## Submodel Details
