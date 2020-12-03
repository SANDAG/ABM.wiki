The plan is to replicate the existing model ([code](https://github.com/SANDAG/ABM/tree/ABM2_TRUNK/src/main/java/org/sandag/abm/crossborder), [uecs](https://github.com/SANDAG/ABM/tree/ABM2_TRUNK/uec), [inputs](https://github.com/SANDAG/ABM/tree/ABM2_TRUNK/input/xborder)) and add a border wait time function.  

## Space
ActivitySim operates on three types of zones - microzones, tazs, and taps.  In order to represent Mexican Colonias (tazs) and Ports of entry (POE) in the model, each Colonia and POE is considered a microzone and added to every microzone input file.  This allows us the ability to re-use existing ActivitySim components, which is important for the long term sustainability of the new model implementation.  Two maz data fields will be added to identify these special zones: IS_COLONIAL and IS_POE.

## Model Steps (or Submodels)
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

If using a static POE wait time function, then this submodel pre-processor calculates wait time for each POE mazs using settings from the submodel yaml config file as shown below.  The POE wait time model would be a function of open lanes and will estimate wait time by lane type (regular, sentri, ready, ped) by time period.  This will add several columns to the maz data file for later use.  

**Do we instead want a dynamic POE wait time model? If so, then we'll need to (re-)calculate POE wait time after tour origin and destination choice and maybe tour mode choice, calculate POE demand, calculate POE wait time, and then re-run tour origin and destination choice and maybe tour mode choice until we get a converged/averaged result.**

```
poe_zones:
  name: otay_mesa
  zone: 50000
  open_lanes_by_time_period:
    1: 6
    2: 7
    3: 8
  name: san_ysidro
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

The cross border submodel will use the existing intialize_landuse submodel.

### compute_accessibility
The model step pre-processor calculates Colonia maz population accessibility for each POE mazs using settings from the submodel yaml config file:
```
colonia_boolean_field: IS_COLONIA
poe_boolean_field: IS_POE
population_field: POP
distance_parameter: -0.19
maz_maz_distance_field: DISTANCE
```
and in the network LOS yaml file we add an additional network cost file specifying for the special maz pair distances:
```
maz_to_maz:
  tables:
    - poe_maz_colonia_maz.csv
```
The result is a poe_population_accessibility field on the maz table.  

The cross border submodel will use the existing compute_accessibility submodel.

### initialize_households
This submodel creates a household and person for each tour created.  The model step pre-processor generates a household and person for each tour based on settings from the submodel yaml config file:
```
num_tours: 108000
```

The cross border submodel will need to create a new version of the existing initialize_households submodel to create records instead of read them in.

### initialize_tours
This submodel creates a tour with purpose and lane type for each tour to be created.  The model step pre-processor generates tours based on settings from the submodel yaml config file:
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

The cross border submodel will need to create a new version of the existing initialize_tours submodel to create records instead of read them in.

### tour_origin_and_destination
This submodel calculates a tour origin (POE maz) and destination for each tour.  The choice set is (poe_maz-sandag-maz) pairs.  It uses the existing tour destination choice to first sample N alternatives with a more limited set of information and then evaluates the full utility (i.e. with mode logsums) for the sample set.  The model settings from the submodel yaml config file are:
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

The cross border submodel will need to create a new version of the existing tour destination choice submodel since it must build an alternative set of origin-destination pairs - not just destinations.  

### tour_scheduling
This submodel sets the tour time-of-day using a probability lookup table.  It is essentially the same code as the existing ActivitySim trip scheduling submodel.  The result is tour start and end time fields.  

## tour_mode_choice
This submodel sets the tour mode.  It is essentially the same code as the existing ActivitySim tour mode choice submodel.  The origin zone POE maz border wait time is used in this model (and the tour origin and destination model via logsums).  The result is a tour mode field.  This model does not currently include transit modes.

### stop_frequency
This submodel sets the tour stop frequency.  It is essentially the same code as the existing ActivitySim tour stop frequency submodel.  The result is a tour stop frequency field and the creation of trips table.

### trip_purpose
This submodel sets the trip purpose using a probability lookup table.  It is essentially the same code as the existing ActivitySim trip scheduling submodel.  The result is a trip purpose field.

### trip_destination
This submodel sets the trip destination choice.  It is essentially the same code as the existing ActivitySim trip destination choice submodel, complete with sampling and then evaluation of the full utility (using logsums) for the sample set.  The result is a trip destination field.

### trip_scheduling
This submodel sets the trip departure time using a probability lookup table.  It is essentially the same code as the existing ActivitySim trip scheduling submodel.  The result is a trip departure time field.

### trip_mode_choice
This submodel sets the trip mode choice.  It is essentially the same code as the existing ActivitySim trip mode choice submodel.  The result is a trip mode field.  It currently uses transit modes and therefore transit virtual path building.

### write_trip_matrices
This submodel writes taz and tap demand matrices to OMX format.  

### write_tables
This submodel writes the data pipeline household, person, tour, and trip tables to CSV files.

## SANDAG ABM Model Runner
The Cross Border model is run via an overall ABM model runner.  This overall ABM model runner creates the necessary ActivitySim format settings files for the specific scenario being run.  An example of the steps to prep and run the Cross Border model are:

```
prep_sandag_run.py -p ParametersByYear.csv -y 2020 -o settings_yr2020.yaml
cd asim_cross_border_model
python simulation.py -c yr_2020_configs -c default_configs  -d data_yr2020 -o output_data_yr2020 -s settings_yr2020.yaml
```