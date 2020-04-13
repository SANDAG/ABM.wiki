# Input Files

The table below contains brief descriptions of the input files required to execute the SANDAG travel model. See the [Input Files Data Dictionary](input-files-data-dictionary) appendix for more details on all variables in each input file.

| File Name | Purpose | File Type | Category | Prepared By |
|---|---|---|---|---|
| `mgra13_based_input####.csv` | Land use forecast of the size and structure of the region’s economy and corresponding demographic forecast | CSV | Land Use | Land Use Modelers, Transportation Modelers, and GIS |
| `activity_code_indcen_acs` | PECAS activity code categories mapping to Census industry codes; This is used for military occupation mapping.  | CSV | Land Use | Land Use Modelers |
| `pecas_occ_occsoc_acs.csv` | PECAS activity code categories mapping to Census industry codes | CSV | Land Use | Land Use Modelers |
| `externalZones.xls` | List of external LUZs | Excel File | Land Use | Land Use Modelers |
| `household.csv` | Synthetic households | CSV | PopSyn Data | Transportation Modelers |
| `persons.csv` | Synthetic persons | CSV | PopSyn Data | Transportation Modelers |
| `hwycov.e00` | Highway network from GIS | ESRI input exchange | Network: Highway | Transportation Modelers |
| `Turns.csv` | Highway network turns file | CSV | Network: Highway | Transportation Modelers |
| `LINKTYPETURNS.dbf` | Highway network link type turns table | DBF | Network: Highway | Transportation Modelers |
| `trcov.e00` | Transit link layer from GIS | ESRI input exchange | Network: Transit | Transportation Modelers |
| `trlink.csv` | Transit route with a list of links file | CSV | Network: Transit | Transportation Modelers |
| `trrt.csv` | Transit route attribute file | CSV | Network: Transit | Transportation Modelers |
| `trstop.csv` | Transit stop attribute file | TCSV | Network: Transit | Transportation Modelers |
| `MODE5TOD.dbf` | Transit mode parameters table | DBF | Network: Transit | Transportation Modelers |
| `modexfer.dbf` | Transit mode transfer prohibition table | DBF | Network: Transit | Transportation Modelers |
| `timexfer.csv` | Transit timed transfers between routes table | CSV | Network: Transit | Transportation Modelers |
| `Special_fares.txt` | Fares to coaster | Text File | Network: Transit | Transportation Modelers |
| `SANDAG_Bike_Net.dbf` | Bike network links |DBF| Network: Bike Network | GIS |
| `SANDAG_Bike_Node.dbf` | Bike network nodes |DBF| Network: Bike Network | GIS |
| `accessam.csv` | Specifies TAPs within drive distance from TAZS for AM period. | Space Delimited Text File | Network: Auxiliary Data | Transportation Modelers |
| `tap.ptype` | TAP Parking type file | Space Delimited Text File | Network: Auxiliary Data | Transportation Modelers |
| `accessibilities.csv` | Origin-based accessibilities | CSV | Intermediate file |   |
| `bikeTazLogsum.csv` | Bike TAZ logsum | CSV | Intermediate: Calculated Accessibilities Data | Transportation Modelers |
| `bikeMgraLogsum.csv` | Bike MGRA logsum | CSV | Intermediate: Calculated Accessibilities Data | Transportation Modelers |
| `walkMgraEquivMinutes.csv` <br> (*not saved in inputs, instead, run at the beginning of a model run*) | Walk, in minutes, between MGRAs | CSV | Intermediate: Calculated Accessibilities Data | Transportation Modelers |
| `walkMgraTapEquivMinutes.csv` <br> (*not saved in inputs, instead, run at the beginning of a model run*) | Walk, in minutes, between MGRAs and TAPs | CSV | Intermediate: Calculated Accessibilities Data | Transportation Modelers |
| `airport_purpose.csv` | Airport model tour purpose frequency table | CSV | Special Market: Airport Survey | Transportation Modelers |
| `airport_party.csv` | Airport model party type frequency table | CSV | Special Market: Airport Survey | Transportation Modelers |
| `airport_nights.csv` | Airport model trip duration frequency table | CSV | Special Market: Airport Survey | Transportation Modelers |
| `airport_income.csv` | Airport model trip income distribution table | CSV | Special Market: Airport Survey | Transportation Modelers |
| `airport_departure.csv` | Airport model time-of-day distribution for departing trips | CSV | Special Market: Airport Survey | Transportation Modelers |
| `airport_arrival.csv` | Airport model time-of-day distribution for arriving trips | CSV | Special Market: Airport Survey | Transportation Modelers |
| `commVehFF.csv` | Commercial Vehicle Model friction factors | CSV | Commercial Vehicle Data | Transportation Modelers |
| `crossBorder_tourPurpose_nonSENTRI.csv` | Cross Border Model tour purpose distribution for Non-SENTRI tours | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_tourPurpose_SENTRI.csv` | Cross Border Model tour purpose distribution for SENTRI tours | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_tourEntryAndReturn.csv` | Cross Border Model tour entry and return time-of-day distribution | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_supercolonia.csv` | Cross Border Model distance from Colonias to border crossing locations | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_pointOfEntryWaitTime.csv` | Cross Border Model wait times at border crossing locations table | CSV | Special Market: Border Patrol | GIS - Pat L vtsql |
| `crossBorder_stopFrequency.csv` | Cross Border Model stop frequency data | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_stopPurpose.csv` | Cross Border Model stop purpose distribution | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_outboundStopDuration.csv` | Cross Border Model time-of-day offsets for outbound stops | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `crossBorder_inboundStopDuration.csv` | Cross Border Model time-of-day offsets for inbound stops | CSV | Special Market: Cross Border Survey | Transportation Modelers |
| `externalExternalTrips.csv` <br> (*raw inputs have these by year*) | External origin-destination station trip matrix | CSV | Special Market: Derived from SCAG Survey | Transportation Modelers |
| `externalInternalControlTotals.csv` <br> (*raw inputs have these by year*) | External Internal station control totals read by GISDK | CSV | Special Market: Derived from SCAG Survey | Transportation Modelers |
| `internalExternal_tourTOD.csv` | Internal-External Model tour time-of-day frequency distribution | CSV | Special Market: Derived from SCAG Survey | Transportation Modelers |
| `specialEvent_eventData.csv` | Special events model event data | CSV | Special Market: Special Event Survey | Transportation Modelers |
| `specialEvent_partySize.csv` | Special events model party size frequency distribution | CSV | Special Market: Special Event Survey | Transportation Modelers |
| `specialEvent_income.csv` |Special events model income distribution | CSV | Special Market: Special Event Survey | Transportation Modelers |
| `specialGenerators.csv` |   | CSV |  | Transportation Modelers |
| `visitor_businessFrequency.csv` | Visitor model tour frequency distribution for business travelers | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_personalFrequency.csv` | Visitor model tour frequency distribution for personal travelers | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_partySize.csv` | Visitor model party size distribution | CSV | Special Market: Visior Survey | Transportation Modelers |
| `visitor_autoAvailable.csv` | Visitor model auto availability distribution | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_income.csv` | Visitor model income distribution | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_tourTOD.csv` | Visitor model tour time-of-day distribution | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_stopFrequency.csv` | Visitor model stop frequency distribution | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_stopPurpose.csv` | Visitor model stop purpose distribution | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_outboundStopDuration.csv` | Visitor model time-of-day offsets for outbound stops | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `visitor_inboundStopDuration.csv` | Visitor model time-of-day offsets for inbound stops | CSV | Special Market: Visitor Survey | Transportation Modelers |
| `TruckTripRates.csv` | Truck model data: Truck trip rates | CSV | Truck Inputs | Transportation Modelers |
| `regionalEItrips<year>.csv` | Truck model data: Truck external to internal data | CSV | Truck Inputs | Transportation Modelers |
| `regionalIEtrips<year>.csv` | Truck model data: Truck internal to external data | CSV | Truck Inuts | Transportation Modelers |
| `regionalEEtrips<year>.csv` | Truck model data: Truck external to external data | CSV | Truck Inputs | Transportation Modelers |
| `specialGenerators.csv` | Truck model data: Truck special generator data | CSV | Truck Inputs | Transportation Modelers |
| `temporaryStaticInputs.csv` | Transponder ownership input file | CSV | Transdonder Ownership Input File | Transportation Modelers |
|  `luzToTazSeries13.xls` | Mapping between LUZ to TAZ | Excel File | GIS | GIS |
| `trip_XX.omx` | Warm start trip table; XX is the TOD (EA, AM, MD, PM, and EV) | OMX | Warm Start Trip Tables | Transportation Modelers |

[Go To Top](input-files)