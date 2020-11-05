## Space
ActivitySim operates on three types of zones - microzones, tazs, and taps.  In order to represent Mexican Colonias (tazs) and Ports of entry (POE) in the model, each Colonia and POE is considered a microzone and added to every microzone input file.  This allows us the ability to re-use existing ActivitySim components, which is important for the long term sustainability of the new model implementation.  Two maz data fields will be added to identify these special zones: IS_COLONIAL and IS_POE.

## ActivitySim model steps (or submodels)
The cross border model implemented in ActivitySim model steps will be:
```
models:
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
The implementation plan for each submodel is described below.

### initialize_landuse
This submodel reads the maz data file, which includes Colonias coded as mazs and POEs coded as mazs.  

If using a static POE wait time function, then this submodel pre-processor calculates wait time for each POE mazs using settings from the submodel yaml config file as shown below.  The POE wait time model would be a function of open lanes and will estimate wait time by lane type (regular, sentri, ready, ped) by time period.  This will add several columns to the maz data file for later use.  **Do we instead want a dynamic POE wait time model? If so, then we'll need to calculate POE wait time after tour origin and destination choice, calculate POE demand, calculate POE wait time, and then re-run tour origin and destination choice until we get a converged/averaged result.**

```
poe_zones:
  - name: otay_mesa
  zone: 50000
  open_lanes_by_time_period:
    1: 6
    2: 7
    3: 8
  - name: san_ysidro
  zone: 50001
  open_lanes_by_time_period:
    1: 4
    2: 5
    3: 5

poe_wait_time_model_parameters:
  hour: XXXX
  constant: XXXX
  etc
```

## compute_accessibility
This submodel uses the maz data table from the pipeline.  The model step pre-processor calculates Colonia maz population accessibility for each POE mazs using settings from the submodel yaml config file:
```
colonia_boolean_field: IS_COLONIA
population_field: POP
distance_parameter: -0.19
maz_maz_file_distance_field: DISTANCE
```
and in the network LOS yaml file we add an additional network cost file:
```
maz_to_maz:
  tables:
    - poe_maz_colonia_maz.csv
```
The result is a poe_population_accessibility field on the maz table.

## initialize_households
This submodel creates a household and person for each tour created.  The model step pre-processor generates a household and person for each tour based on settings from the submodel yaml config file:
```
num_tours: 108000
```

## initialize_tours
This submodel creates a tour with purpose and lane type for each tour that needs to be created.  The model step pre-processor generates a household and person for each tour based on settings from the submodel yaml config file:
```
num_tours: 108000
purpose_shares:
  work: 0.254
  school: 0.041
  cargo: 0.012
  shop: 0.547
  visit: 0088
  other: 0.058
lane_shares_by_purpose: 
  work:
    regular: 0.1
    sentri: 0.2
    ready: 0.7
    ped: 0.5
  school:
    regular:
    sentri:
    ready:
    ped: 0.5
```

## tour_origin_and_destination
This submodel calculates a tour origin (POE maz) and destination for each tour.  The choice set is (poe_maz-sandag-maz) pairs.  It uses the existing tour destination choice to first sample N alternatives with a more limited set of information and then evaluate a full utility (i.e. with mode logsums) for the sample set.  unlike the existing ActivitySim module, it must build an alternative set of origin-destination pairs - not just destinations.  The model settings from the submodel yaml config file are:
```
poe_boolean_field: IS_POE
sample_size: 30

size_terms: destination_choice_size_terms.csv

SAMPLE_SPEC: tour_origin_and_destination_sample.csv
SPEC: tour_origin_and_destination.csv
COEFFICIENTS: tour_origin_and_destination_coeffs.csv

LOGSUM_SETTINGS: tour_mode_choice.yaml
MODEL_SELECTOR: purpose #for size term selection
```

The result is an updated tours table with an origin maz and destination maz.

## tour_scheduling
This submodel sets the tour time-of-day using probability lookup tables.  It is essentially the same code as the existing ActivitySim trip scheduling submodel.  The result is tour start and end time fields.  

## tour_mode_choice
This submodel sets the tour mode.  It is essentially the same code as the existing ActivitySim tour mode choice submodel.  The origin zone poe maz border wait time was calculated by initialize_landuse and is used in this model.  The result is a tour mode field.  It does not currently use transit modes and therefore the TVPB.

## stop_frequency
This submodel sets the tour stop frequency.  It is essentially the same code as the existing ActivitySim tour stop frequency submodel.  The result is a tour stop frequency field and the creation of trip rows in the trip table.

## trip_purpose
This submodel sets the trip purpose from a probability lookup table.  It is essentially the same code as the existing ActivitySim trip scheduling submodel.  The result is a tour stop frequency field and the creation of trip rows in the trip table.

## trip_destination
This submodel sets the trip destination choice.  It is essentially the same code as the existing ActivitySim trip destination choice submodel, complete with sampling and then evaluation of the full utility (using logsums) for the sample set.  The result is a trip destination field.

## trip_scheduling
This submodel sets the trip departure time from a probability lookup table.  It is essentially the same code as the existing ActivitySim trip scheduling submodel.  The result is a trip scheduling frequency field and the creation of trip rows in the trip table.

## trip_mode_choice
This submodel sets the trip mode choice.  It is essentially the same code as the existing ActivitySim trip mode choice submodel.  The result is a trip mode field.  It currently uses transit modes and therefore the TVPB.

## write_trip_matrices
This submodel reads the trips table and writes taz and tap demand matrices to OMX format.  

## write_tables
This submodel writes the household, person, tour, and trip tables in the data pipeline to CSV files.
