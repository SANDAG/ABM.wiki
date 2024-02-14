The table below contains brief descriptions of the input files required to execute the SANDAG travel model. Click on file names for more details on all variables in each input file. Navigate to <a href="#input-files-data-dictionary">Input Files Data Dictionary</a> to browse through all input files and their respective attribute details.

When creating scenarios for different years, refer to the [Year Specifc Inputs](year-specific-inputs) page for a complete list of model inputs that vary across years. 

### Input Files Contents
* <a href="#Land Use">Land Use</a>
* <a href="#Synthetic Population">Synthetic Population</a>
* <a href="#Network: Highway">Network: Highway</a>
* <a href="#Network: Transit">Network: Transit</a>
* <a href="#Network: Active Transportation">Network: Active Transportation</a>
* <a href="#Visitor Model">Visitor Model</a>
* <a href="#Airport Model">Airport Model</a>
* <a href="#Cross-Border Model">Cross-Border Model</a>
* <a href="#Special Event Model">Special Event Model</a>
* <a href="#External Models">External Models</a>
* <a href="#Commercial Vehicle Model">Commercial Vehicle Model</a>
* <a href="#Truck Model">Truck Model</a>
* <a href="#Other">Other</a>
* <a href="#Intermediate Files">Intermediate Files</a>

<table>
    <tr>
        <th>File Name</th>
        <th>Purpose</th>
        <th>File Type</th>
        <th>Prepared By</th>
    </tr>
    <tr>
	<td colspan="5"><a id="Land Use"><b>Land Use</b></a></td>
    </tr>
    <tr>
        <td><a href="#master-geographic-reference-areas-inputs">mgra_based_input&lt;&lt;SCENARIO_YEAR&gt;&gt;.csv</a></td>
        <td>Land use forecast of the size and structure of the region’s economy and corresponding demographic forecast</td>
        <td>CSV</td>
        <td>Land Use Modelers, Transportation Modelers, and GIS</td>
    </tr>
    <tr>
        <td><a href="#activity-mapping-to-industry-codes">activity_code_indcen_acs.csv</a></td>
        <td>PECAS activity code categories mapping to Census industry codes; This is used for military occupation mapping.</td>
        <td>CSV</td>
        <td>Land Use Modelers</td>
    </tr>
    <tr>
    	<td><a href="#pecas-soc-defined-occupational-codes">pecas_occ_occsoc_acs.csv</a></td>
    	<td>PECAS activity code categories mapping to Census industry codes</td>
    	<td>CSV</td>
    	<td>Lande Use Modelers</td>
    </tr>
    <tr>
        <td><a href="#mgras-at-mobility-hubs">mobilityHubMGRA.csv</a></td>
        <td></td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#taps-at-mobility-hubs">mobilityHubTAP.csv</a></td>
        <td></td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Synthetic Population"><b>Synthetic Population</b></a></td>
    </tr>
    <tr>
        <td><a href="#population-synthesizer-household-data">households.csv</a></td>
        <td>Synthetic households</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#population-synthesizer-person-data">persons.csv</a></td>
        <td>Synthetic persons</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Network: Highway"><b>Network: Highway</b></a></td>
    </tr>
    <tr>
        <td><a href="#esri-highway-network-node-input">hwycov.e00</a></td>
        <td>Highway network nodes from GIS</td>
        <td>ESRI input exchange</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#esri-highway-network-link-input">hwycov.e00</a></td>
        <td>Highway network links from GIS</td>
        <td>ESRI input exchange</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#esri-highway-network-turns-file">turns.csv</a></td>
        <td>Highway network turns file</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#highway-network-link-type-turns-table">LINKTYPETURNS.dbf</a></td>
        <td>Highway network link type turns table</td>
        <td>DBF</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#highway-network-link-type-turns-cost-table">LINKTYPETURNSCST.DBF</a></td>
    	<td></td>
    	<td>DBF</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#highway-network-vehicle-class-toll-factors-file">vehicle_class_toll_factors.csv</a></td>
        <td>Relative toll values by six vehicle classes by Facility name. 
            Used to identify "free for HOV" type managed lane facilties.</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#highway-network-off-peak-toll-factors-file">off_peak_toll_factors.csv</a></td>
        <td>Relative toll values for the three off-peak times-of-day (EA, MD, EV) by Facility name. 
            Multiplied together with the values from vehicle_class_toll_factors.csv to get the final toll.</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#highway-network-vehicle-class-toll-factors-file">vehicle_class_availability.csv</a></td>
        <td>The availability / unavailability of six vehicle classes for five times-of-day by facility name.</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Network: Transit"><b>Network: Transit</b></a></td>
    </tr>
    <tr>
        <td><a href="#esri-transit-network-arc-attributes-input">trcov.e00</a></td>
        <td>Transit network arc data from GIS</td>
        <td>ESRI input exchange</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#esri-transit-network-node-attributes-input">trcov.e00</a></td>
        <td>Transit network node data from GIS</td>
        <td>ESRI input exchange</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-binary-link-file">trlink.csv</a></td>
        <td>Transit route with a list of links file</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-binary-route-table">trrt.csv</a></td>
        <td>Transit route attribute file</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-binary-stop-table">trstop.csv</a></td>
        <td>Transit stop attribute file</td>
        <td>TCSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href=#transit-access-points>tapcov.dbf</a></td>
    	<td>Transit access points (TAP) in the network</td>
    	<td>DBF</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-mode-parameters">mode5tod.csv</a></td>
        <td>Transit mode parameters table</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-mode-transfer-prohibitions">modexfer.dbf</a></td>
        <td>Transit mode transfer prohibition table</td>
        <td>DBF</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-timed-transfers-between-routes">timexfer_XX.csv</a></td>
        <td>Transit timed transfers table between COASTER and feeder buses; XX is the TOD (EA, AM, MD, PM, and EV)</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#fares-to-coaster">special_fares.txt</a></td>
        <td>Fares to coaster</td>
        <td>Text File</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#transit-tap-ptype">tap.ptype</a></td>
        <td>TAP Parking type file</td>
        <td>Space Delimited Text File</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Network: Active Transportation"><b>Network: Active Transportation</b></a></td>
    </tr>
    <tr>
        <td><a href="#bike_net_link">SANDAG_Bike_Net.dbf</a></td>
        <td>Bike network links</td>
        <td>DBF</td>
        <td>GIS</td>
    </tr>
    <tr>
        <td><a href="#bike_net_node">SANDAG_Bike_Node.dbf</a></td>
        <td>Bike network nodes</td>
        <td>DBF</td>
        <td>GIS</td>
    </tr>
    <tr>
        <td><a href="#bike-taz-logsum">bikeTazLogsum.csv</a></td>
        <td>Bike TAZ logsum</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#bike-mgra-logsum">bikeMgraLogsum.csv</a></td>
        <td>Bike MGRA logsum</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#walk-mgra-equivalent-minutes">walkMgraEquivMinutes.csv</a><br> (<i>not saved in inputs, instead, run at the beginning of a model run</i>)</td>
        <td>Walk, in minutes, between MGRAs</td>
        <td>CSV</td>
        <td></td>
    </tr>
    <tr>
        <td><a href="#walk-mgra-tap-equivalent-minutes">walkMgraTapEquivMinutes.csv</a><br> (<i>not saved in inputs, instead, run at the beginning of a model run</i>)</td>
        <td>Walk, in minutes, between MGRAs and TAPs</td>
        <td>CSV</td>
        <td></td>
    </tr>
    <tr>
	<td colspan="5"><a id="Visitor Model"><b>Visitor Model</b> (<i>Derived from visitor survey</i>)</a></td>
    </tr>
    <tr>
        <td><a href="#visitor-business-frequency-distribution">visitor_businessFrequency.csv</a></td>
        <td>Visitor model tour frequency distribution for business travelers</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-personal-frequency-distribution">visitor_personalFrequency.csv</a></td>
        <td>Visitor model tour frequency distribution for personal travelers</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-party-size-distribution">visitor_partySize.csv</a></td>
        <td>Visitor model party size distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-auto-availability">visitor_autoAvailable.csv</a></td>
        <td>Visitor model auto availability distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-income-distribution">visitor_income.csv</a></td>
        <td>Visitor model income distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-tour-time-of-day-distribution">visitor_tourTOD.csv</a></td>
        <td>Visitor model tour time-of-day distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-stop-frequency-distribution">visitor_stopFrequency.csv</a></td>
        <td>Visitor model stop frequency distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-stop-purpose-distribution">visitor_stopPurpose.csv</a></td>
        <td>Visitor model stop purpose distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-outbound-stop-duration-distribution">visitor_outboundStopDuration.csv</a></td>
        <td>Visitor model time-of-day offsets for outbound stops</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#visitor-inbound-stop-duration-distribution">visitor_inboundStopDuration.csv</a></td>
        <td>Visitor model time-of-day offsets for inbound stops</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Airport Model"><b>Airport Model</b> (<i>Derived from airport survey</i>)</a></td>
    </tr>
    <tr>
        <td><a href="#airport-trip-purpose-distribution">airport_purpose.csv</a></td>
        <td>Airport model tour purpose frequency table</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#airport-party-size-by-purpose-distribution">airport_party.csv</a></td>
        <td>Airport model party type frequency table</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#airport-number-of-nights-by-purpose-distribution">airport_nights.csv</a></td>
        <td>Airport model trip duration frequency table</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#airport-income-by-purpose-distribution">airport_income.csv</a></td>
        <td>Airport model trip income distribution table</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#airport-departure-time-by-purpose-distribution">airport_departure.csv</a></td>
        <td>Airport model time-of-day distribution for departing trips</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#airport-arrival-time-by-purpose-distribution">airport_arrival.csv</a></td>
        <td>Airport model time-of-day distribution for arriving trips</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Cross-Border Model"><b>Cross-Border Model</b> (<i>Derived from cross-border survey</i>)</a></td>
    </tr>
    <tr>
    	<td><a href="#cross-border-model-tour-purpose-distribution">crossBorder_tourPurpose_control.csv</a></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-tour-purpose-distribution-for-non-sentri-users">crossBorder_tourPurpose_nonSENTRI.csv</a></td>
        <td>Cross Border Model tour purpose distribution for Non-SENTRI tours</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-tour-purpose-distribution-for-sentri-users">crossBorder_tourPurpose_SENTRI.csv</a></td>
        <td>Cross Border Model tour purpose distribution for SENTRI tours</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-tour-entry-and-return-distribution">crossBorder_tourEntryAndReturn.csv</a></td>
        <td>Cross Border Model tour entry and return time-of-day distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-supercolonia">crossBorder_supercolonia.csv</a></td>
        <td>Cross Border Model distance from Colonias to border crossing locations</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-point-of-entry-wait-time">crossBorder_pointOfEntryWaitTime.csv</a></td>
        <td>Cross Border Model wait times at border crossing locations table</td>
        <td>CSV</td>
        <td>GIS - Pat L vtsql</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-stop-frequency">crossBorder_stopFrequency.csv</a></td>
        <td>Cross Border Model stop frequency data</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-stop-purpose-distribution">crossBorder_stopPurpose.csv</a></td>
        <td>Cross Border Model stop purpose distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-outbound-stop-duration-distribution">crossBorder_outboundStopDuration.csv</a></td>
        <td>Cross Border Model time-of-day offsets for outbound stops</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#cross-border-model-inbound-stop-duration-distribution">crossBorder_inboundStopDuration.csv</a></td>
        <td>Cross Border Model time-of-day offsets for inbound stops</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="External Models"><b>External Models</b> (<i>Derived from SCAG survey</i>)</a></td>
    </tr>
    <tr>
        <td><a href="#external-trip-table">externalExternalTripsByYear.csv</a><br> (<i>raw inputs have these by year</i>)</td>
        <td>External origin-destination station trip matrix</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#external-internal-control-totals">externalInternalControlTotalsByYear.csv</a><br> (<i>raw inputs have these by year</i>)</td>
        <td>External Internal station control totals read by GISDK</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#internal-external-tours-time-of-day-distribution">internalExternal_tourTOD.csv</a></td>
        <td>Internal-External Model tour time-of-day frequency distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Special Event Model"><b>Special Event Model</b> (<i>Derived from special event survey</i>)</a></td>
    </tr>
    <tr>
        <td><a href="#special-event-information-data">specialEvent_eventData.csv</a></td>
        <td>Special events model event data</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#special-event-party-size-distribution">specialEvent_partySize.csv</a></td>
        <td>Special events model party size frequency distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#special-events-model-income-distribution">specialEvent_income.csv</a></td>
        <td>Special events model income distribution</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Commercial Vehicle Model"><b>Commercial Vehicle Model</b></a></td>
    </tr>
    <tr>
    	<td><a href="#zone-centroid-coordinates">tazcentroids_cvm.csv</a></td>
    	<td>Zone centroid coordinates in state plane feet and albers</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#commercial-vehicle-friction-factors-lookup-table">commVehFF.csv</a></td>
        <td>Commercial Vehicle Model friction factors</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">OE.csv</a></td>
    	<td>Commercial vehicle model parameters file for off-peak early (OE) period</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">AM.csv</a></td>
    	<td>Commercial vehicle model parameters file for AM period </td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">MD.csv</a></td>
    	<td>Commercial vehicle model parameters file for mid-day (MD) period</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">PM.csv</a></td>
    	<td>Commercial vehicle model parameters file for PM period</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">OL.csv</a></td>
    	<td>Commercial vehicle model parameters file for off-peak late (OL) period</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">FA.csv</a></td>
    	<td>Commercial vehicle model parameters file for fleet allocator (FA) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">GO.csv</a></td>
    	<td>Commercial vehicle model parameters file for government/ office (GO) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">IN.csv</a></td>
    	<td>Commercial vehicle model parameters file for industrial (IN) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">FA.csv</a></td>
    	<td>Commercial vehicle model parameters file for fleet allocator (FA) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">RE.csv</a></td>
    	<td>Commercial vehicle model parameters file for retail (RE) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modeler</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">SV.csv</a></td>
    	<td>Commercial vehicle model parameters file for service (SV) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">TH.csv</a></td>
    	<td>Commercial vehicle model parameters file transport and handling (TH) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#commercial-vehicle-model-parameters">WH.csv</a></td>
    	<td>Commercial vehicle model parameters file wholesale (WH) industry</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Truck Model"><b>Truck Model</b></a></td>
    </tr>
    <tr>
        <td><a href="#truck-trip-rate-table">TruckTripRates.csv</a></td>
        <td>Truck model data: Truck trip rates</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#truck-model-regional-external-to-internal-trips-by-year">regionalEItrips&lt;year&gt;.csv</a></td>
        <td>Truck model data: Truck external to internal data</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#truck-model-regional-internal-to-external-trips-by-year">regionalIEtrips&lt;year&gt;.csv</a></td>
        <td>Truck model data: Truck internal to external data</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#truck-model-regional-external-to-external-trips-by-year">regionalEEtrips&lt;year&gt;.csv</a></td>
        <td>Truck model data: Truck external to external data</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#special-generator-data">specialGenerators.csv</a></td>
        <td>Truck model data: Truck special generator data</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Other"><b>Other</b></a></td>
    </tr>
    <tr>
    	<td><a href="#parameters-by-scenario-years">parametersByYears.csv</a></td>
    	<td>Parameters by scenario years. Includes AOC, aiport enplanements, cross-border tours, cross-border sentri share.</td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#files-by-scenario-years">filesByYears.csv</a></td>
        <td>File names by scenario years.</td>
        <td>CSV</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
    	<td><a href="#arrival-and-departure-distribution-by-non-mandatory-tour-purpose">Non_Mand_Tours_ArrDep_Distbn.csv</a></td>
    	<td>Arrival and departure distribution by non-mandatory tour purpose. Used in time of day sampling instead of logsums. </td>
    	<td>CSV</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
        <td>trip_XX.omx</td>
        <td>Warm start trip table; XX is the TOD (EA, AM, MD, PM, and EV)</td>
        <td>OMX</td>
        <td>Transportation Modelers</td>
    </tr>
    <tr>
        <td><a href="#mapping-table-between-luz-and-taz">luzToTazSeries13.xls</a></td>
        <td>Mapping between LUZ to TAZ</td>
        <td>Excel File</td>
        <td>GIS</td>
    </tr>
    <tr>
    	<td><a href="#zone-terminal-time">zone.term</a></td>
    	<td>TAZ terminal times</td>
    	<td>Space Delimited Text File</td>
    	<td>Transportation Modelers</td>
    </tr>
    <tr>
	<td colspan="5"><a id="Intermediate Files"><b>Intermediate Files</b></a></td>
    </tr>
    <tr>
        <td><a href="#transit-drive-access-taps-for-am-period">accessam.csv</a></td>
        <td>Specifies TAPs within drive distance from TAZS for AM period.</td>
        <td>Space Delimited Text File</td>
        <td>CT-RAMP Resident Model</td>
    </tr>
    <tr>
        <td><a href="#accessibilities">accessibilities.csv</a></td>
        <td>Origin-based accessibilities</td>
        <td>CSV</td>
        <td>CT-RAMP Resident Model</td>
    </tr>
    <tr>
    	<td><a href="#zonal-data-for-commercial-vehicle-model">Zonal Properties CVM.csv</a></td>
    	<td>Zonal data for commercial vehicle model</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Model</td>
    </tr>
    <tr>
    	<td><a href="#tour-access-data-for-commercial-vehicle-model">CVMToursAccess.csv</a></td>
    	<td></td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Model</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

## Input Files Data Dictionary

<a id="mgra_based_input"></a>
### Master Geographic Reference Areas Inputs
### `MGRA_BASED_INPUT<<SCENARIO_YEAR>>.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>mgra</td>
        <td>MGRANumber</td>
    </tr>
    <tr>
        <td>taz</td>
        <td>TAZ Number</td>
    </tr>
    <tr>
        <td>hs</td>
        <td>housing structures</td>
    </tr>
    <tr>
        <td>hs_sf</td>
        <td>single family structures </td>
    </tr>
    <tr>
        <td>hs_mf</td>
        <td>multi family structures </td>
    </tr>
    <tr>
        <td>hs_mh</td>
        <td>mobile homes</td>
    </tr>
    <tr>
        <td>hh</td>
        <td>total number of households</td>
    </tr>
    <tr>
        <td>hh_sf</td>
        <td>number of households - single family</td>
    </tr>
    <tr>
        <td>hh_mf</td>
        <td>number of households - multi family</td>
    </tr>
    <tr>
        <td>hh_mh</td>
        <td>number of mobile homes</td>
    </tr>
    <tr>
        <td>gq_civ</td>
        <td>GQ civilian</td>
    </tr>
    <tr>
        <td>gq_mil</td>
        <td>GQ military</td>
    </tr>
    <tr>
        <td>i1</td>
        <td>Number of households with income less than $15,000 ($2010)</td>
    </tr>
    <tr>
        <td>i2</td>
        <td>Number of households with income $15,000-$29,999 ($2010)</td>
    </tr>
    <tr>
        <td>i3</td>
        <td>Number of households with income $30,000-$44,999 ($2010)</td>
    </tr>
    <tr>
        <td>i4</td>
        <td>Number of households with income $45,000-$59,999 ($2010)</td>
    </tr>
    <tr>
        <td>i5</td>
        <td>Number of households with income $60,000-$74,999 ($2010)</td>
    </tr>
    <tr>
        <td>i6</td>
        <td>Number of households with income $75,000-$99,999 ($2010)</td>
    </tr>
    <tr>
        <td>i7</td>
        <td>Number of households with income $100,000-$124,999 ($2010)</td>
    </tr>
    <tr>
        <td>i8</td>
        <td>Number of households with income $125,000-$149,999 ($2010)</td>
    </tr>
    <tr>
        <td>i9</td>
        <td>Number of households with income $150,000-$199,999 ($2010)</td>
    </tr>
    <tr>
        <td>i10</td>
        <td>Number of households with income $200,000 or more ($2010)</td>
    </tr>
    <tr>
        <td>hhs</td>
        <td>household size</td>
    </tr>
    <tr>
        <td>pop</td>
        <td>total population</td>
    </tr>
    <tr>
        <td>hhp</td>
        <td>total household population (exclude gq pop)</td>
    </tr>
    <tr>
        <td>emp_ag</td>
        <td>Agriculture</td>
    </tr>
    <tr>
        <td>emp_const_non_bldg_prod</td>
        <td>Construction Non-Building production (including mining)</td>
    </tr>
    <tr>
        <td>emp_const_non_bldg_office</td>
        <td>Construction Non-Building office support (including mining)</td>
    </tr>
    <tr>
        <td>emp_utilities_prod</td>
        <td>Utilities production</td>
    </tr>
    <tr>
        <td>emp_utilities_office</td>
        <td>Utilities office support</td>
    </tr>
    <tr>
        <td>emp_const_bldg_prod</td>
        <td>Construction of Buildings production</td>
    </tr>
    <tr>
        <td>emp_const_bldg_office</td>
        <td>Construction of Buildings office support</td>
    </tr>
    <tr>
        <td>emp_mfg_prod</td>
        <td>Manufacturing production</td>
    </tr>
    <tr>
        <td>emp_mfg_office</td>
        <td>Manufacturing office support</td>
    </tr>
    <tr>
        <td>emp_whsle_whs</td>
        <td>Wholesale and Warehousing</td>
    </tr>
    <tr>
        <td>emp_trans</td>
        <td>Transportation Activity</td>
    </tr>
    <tr>
        <td>emp_retail</td>
        <td>Retail Activity</td>
    </tr>
    <tr>
        <td>emp_prof_bus_svcs</td>
        <td>Professional and Business Services</td>
    </tr>
    <tr>
        <td>emp_prof_bus_svcs_bldg_maint</td>
        <td>Professional and Business Services (Building Maintenance)</td>
    </tr>
    <tr>
        <td>emp_pvt_ed_k12</td>
        <td>Private Education K-12</td>
    </tr>
    <tr>
        <td>emp_pvt_ed_post_k12_oth</td>
        <td>Private Education Post-Secondary (Post K-12) and Other</td>
    </tr>
    <tr>
        <td>emp_health</td>
        <td>Health Services</td>
    </tr>
    <tr>
        <td>emp_personal_svcs_office</td>
        <td>Personal Services Office Based</td>
    </tr>
    <tr>
        <td>emp_amusement</td>
        <td>Amusement Services</td>
    </tr>
    <tr>
        <td>emp_hotel</td>
        <td>Hotels and Motels</td>
    </tr>
    <tr>
        <td>emp_restaurant_bar</td>
        <td>Restaurants and Bars</td>
    </tr>
    <tr>
        <td>emp_personal_svcs_retail</td>
        <td>Personal Services Retail Based</td>
    </tr>
    <tr>
        <td>emp_religious</td>
        <td>Religious Activity</td>
    </tr>
    <tr>
        <td>emp_pvt_hh</td>
        <td>Private Households</td>
    </tr>
    <tr>
        <td>emp_state_local_gov_ent</td>
        <td>State and Local Government Enterprises Activity</td>
    </tr>
    <tr>
        <td>emp_fed_non_mil</td>
        <td>Federal Non-Military Activity</td>
    </tr>
    <tr>
        <td>emp_fed_mil</td>
        <td>Federal Military Activity</td>
    </tr>
    <tr>
        <td>emp_state_local_gov_blue</td>
        <td>State and Local Government Non-Education Activity production</td>
    </tr>
    <tr>
        <td>emp_state_local_gov_white</td>
        <td>State and Local Government Non-Education Activity office support</td>
    </tr>
    <tr>
        <td>emp_public_ed</td>
        <td>Public Education K-12 and other</td>
    </tr>
    <tr>
        <td>emp_own_occ_dwell_mgmt</td>
        <td>Owner-Occupied Dwellings Management and Maintenance Activity</td>
    </tr>
    <tr>
        <td>emp_fed_gov_accts</td>
        <td>Federal Government Accounts</td>
    </tr>
    <tr>
        <td>emp_st_lcl_gov_accts</td>
        <td>State and Local Government Accounts</td>
    </tr>
    <tr>
        <td>emp_cap_accts</td>
        <td>Capital Accounts</td>
    </tr>
    <tr>
        <td>emp_total</td>
        <td>Total employment</td>
    </tr>
    <tr>
        <td>enrollgradekto8</td>
        <td>Grade School K-8 enrollment</td>
    </tr>
    <tr>
        <td>enrollgrade9to12</td>
        <td>Grade School 9-12 enrollment</td>
    </tr>
    <tr>
        <td>collegeenroll</td>
        <td>Major College enrollment</td>
    </tr>
    <tr>
        <td>othercollegeenroll</td>
        <td>Other College enrollment</td>
    </tr>
    <tr>
        <td>adultschenrl</td>
        <td>Adult School enrollment</td>
    </tr>
    <tr>
        <td>ech_dist</td>
        <td>Elementary school district</td>
    </tr>
    <tr>
        <td>hch_dist</td>
        <td>High school district</td>
    </tr>
    <tr>
        <td>pseudomsa</td>
        <td>Pseudo MSA - <br>
            1: Downtown <br>
            2: Central <br>
            3: North City <br>
            4: South Suburban <br>
            5: East Suburban <br>
            6: North County West <br>
            7: North County East <br>
            8: East County</td>
    </tr>
    <tr>
        <td>parkarea</td>
        <td>Category determining functionality of parking models – <br>
            parkarea field codes <br> 
            1: Trips with destinations in this MGRA may choose to park in a different MGRA, parking charges apply (downtown) <br>
            2: Trips with destinations in parkarea 1 may choose to park in this MGRA, parking charges might apply (quarter mile buffer around downtown) <br>
            3: Only trips with destinations in this MGRA may park here, parking charges apply (outside downtown paid parking, only show cost no capacity issue) <br>
        4: Only trips with destinations in this MGRA may park here, parking charges do not apply (outside downtown, free parking)</td>
    </tr>
    <tr>
        <td>hstallsoth</td>
        <td>Number of stalls allowing hourly parking for trips with destinations in other MGRAs</td>
    </tr>
    <tr>
        <td>hstallssam</td>
        <td>Number of stalls allowing hourly parking for trips with destinations in the same MGRA</td>
    </tr>
    <tr>
        <td>hparkcost</td>
        <td>Average cost of parking for one hour in hourly stalls in this MGRA, dollars</td>
    </tr>
    <tr>
        <td>numfreehrs</td>
        <td>Number of hours of free parking allowed before parking charges begin in hourly stalls</td>
    </tr>
    <tr>
        <td>dstallsoth</td>
        <td>Stalls allowing daily parking for trips with destinations in other MGRAs</td>
    </tr>
    <tr>
        <td>dstallssam</td>
        <td>Stalls allowing daily parking for trips with destinations in the same MGRA</td>
    </tr>
    <tr>
        <td>dparkcost</td>
        <td>Average cost of parking for one day in daily stalls, dollars</td>
    </tr>
    <tr>
        <td>mstallsoth</td>
        <td>Stalls allowing monthly parking for trips with destinations in other MGRAs</td>
    </tr>
    <tr>
        <td>mstallssam</td>
        <td>Stalls allowing monthly parking for trips with destinations in the same MGRA</td>
    </tr>
    <tr>
        <td>mparkcost</td>
        <td>Average cost of parking for one day in monthly stalls, amortized over 22 workdays, dollars</td>
    </tr>
    <tr>
        <td>zip09</td>
        <td>2009 Zip Code</td>
    </tr>
    <tr>
        <td>parkactive</td>
        <td>Acres of Active Park</td>
    </tr>
    <tr>
        <td>openspaceparkpreserve</td>
        <td>Acres of Open Park or Preserve </td>
    </tr>
    <tr>
        <td>beachactive</td>
        <td>Acres of Active Beach</td>
    </tr>
    <tr>
        <td>budgetroom</td>
        <td>Number of budget hotel rooms</td>
    </tr>
    <tr>
        <td>economyroom</td>
        <td>Number of economy hotel rooms</td>
    </tr>
    <tr>
        <td>luxuryroom</td>
        <td>Number of luxury hotel rooms</td>
    </tr>
    <tr>
        <td>midpriceroom</td>
        <td>Number of midprice rooms</td>
    </tr>
    <tr>
        <td>upscaleroom</td>
        <td>Number of upscale rooms</td>
    </tr>
    <tr>
        <td>hotelroomtotal</td>
        <td>Total number of hotel rooms</td>
    </tr>
    <tr>
        <td>luzid</td>
        <td></td>
    </tr>
    <tr>
        <td>truckregiontype</td>
        <td></td>
    </tr>
    <tr>
        <td>district27</td>
        <td></td>
    </tr>
    <tr>
        <td>milestocoast</td>
        <td>Distance (miles) to the nearest coast</td>
    </tr>
    <tr>
        <td>acres</td>
        <td>Total acres in the mgra (used in CTM)</td>
    </tr>
    <tr>
        <td>effective_acres</td>
        <td>Effective acres in the mgra (used in CTM)</td>
    </tr>
    <tr>
        <td>land_acres</td>
        <td>Acres of land in the mgra (used in CTM)</td>
    </tr>
    <tr>
        <td>MicroAccessTime</td>
        <td>Micro-mobility access time (mins)</td>
    </tr>
    <tr>
        <td>remoteAVParking</td>
        <td>
            Remote AV parking available at MGRA:<br>
            0 = Not available<br>
            1 = Available
        </td>
    </tr>
    <tr>
        <td>refueling_stations</td>
        <td>Number of refueling stations at MGRA</td>
    </tr>
    <tr>
        <td>totInt</td>
        <td>Total intersections</td>
    </tr>
    <tr>
        <td>duden</td>
        <td>Dwelling unit density</td>
    </tr>
    <tr>
        <td>empden</td>
        <td>Employment density</td>
    </tr>
    <tr>
        <td>popden</td>
        <td>Population density</td>
    </tr>
    <tr>
        <td>retempden</td>
        <td>Retail employment density</td>
    </tr>
    <tr>
        <td>totintbin</td>
        <td>Total intersection bin</td>
    </tr>
    <tr>
        <td>empdenbin</td>
        <td>Employment density bin</td>
    </tr>
    <tr>
        <td>dudenbin</td>
        <td>Dwelling unit density bin</td>
    </tr>
    <tr>
        <td>PopEmpDenPerMi</td>
        <td>Population and employment density per mile</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="activity_mapping"></a>
### Activity Mapping to Industry Codes
### `ACTIVITY_CODE_INDCEN_ACS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>indcen</td>
        <td>Industry code defined in PECAS:  They are about 270 industry categories grouped by 6-digit NAICS code (North American Industrial Classification System)</td>
    </tr>
    <tr>
        <td>activity_code</td>
        <td>
            Activity code defined in PECAS. They are about 30 types of activities grouped by the industry categories:<br>
            1 = Agriculture<br>
            3 = Construction Non-Building office support (including mining)<br>
            5 = Utilities office support<br>
            9 = Manufacturing office support<br>
            10 = Wholesale and Warehousing<br>
            11 = Transportation Activity<br>
            12 = Retail Activity<br>
            13 = Professional and Business Services<br>
            14 = Professional and Business Services (Building Maintenance)<br>
            16 = Private Education Post-Secondary (Post K-12) and Other<br>
            17 = Health Services<br>
            18 = Personal Services Office Based<br>
            19 = Amusement Services<br>
            20 = Hotels and Motels<br>
            21 = Restaurants and Bars<br>
            22 = Personal Services Retail Based<br>
            23 = Religious Activity<br>
            24 = Private Households<br>
            25 = State and Local Government Enterprises Activity<br>
            27 = Federal Non-Military Activity<br>
            28 = Federal Military Activity<br>
            30 = State and Local Government Non-Education Activity office support<br>
            31 = Public Education
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="pecas_occ"></a>
### PECAS SOC-Defined Occupational Codes
### `PECAS_OCC_OCCSOC_ACS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>occsoc5</td>
        <td>Detailed occupation codes defined by the <a href="https://www.bls.gov/soc/">Standard Occupational Classification (SOC)</a> system</td>
    </tr>
    <tr>
        <td>commodity_id</td>
        <td>
            Commodity code defined in PECAS. The detailed SOC occupations are grouped into 6 types of laborers, which are included as part of commodity: <br>
            51 = Services Labor<br>
            52 = Work at Home Labor<br>
            53 = Sales and Office Labor<br>
            54 = Natural Resources Construction and Maintenance Labor<br>
            55 = Production Transportation and Material Moving Labor<br>
            56 = Military Labor
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="external_zones"></a>
### Listing of External Zones Attributes
### `EXTERNALZONES.XLS`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Internal Cordon LUZ</td>
        <td>Internal Cordon Land use zone</td>
    </tr>
    <tr>
        <td>External LUZ</td>
        <td>External land use zone</td>
    </tr>
    <tr>
        <td>Cordon Point</td>
        <td>Cordon Point description</td>
    </tr>
    <tr>
        <td>Destination Approximation</td>
        <td>Name of approximate city destination</td>
    </tr>
    <tr>
        <td>Miles to be Added to Cordon Point</td>
        <td>Miles to be added to cordon point</td>
    </tr>
    <tr>
        <td>Travel Time</td>
        <td>Travel time to external zone</td>
    </tr>
    <tr>
        <td>Border Delay</td>
        <td>Border delay time</td>
    </tr>
    <tr>
        <td>Minutes to be Added to Cordon Point</td>
        <td>Minutes to be added to cordon point</td>
    </tr>
    <tr>
        <td>MPH</td>
        <td>Average miles per hour based on miles and minutes to be added to cordon point</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="population_synth_households"></a>
### Population Synthesizer Household Data
### `HOUSEHOLDS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>hhid</td>
        <td>Unique Household ID</td>
    </tr>
    <tr>
        <td>household_serial_no</td>
        <td>Household serial number</td>
    </tr>
    <tr>
        <td>taz</td>
        <td>TAZ of household</td>
    </tr>
    <tr>
        <td>mgra</td>
        <td>MGRA of household</td>
    </tr>
    <tr>
        <td>hinccat1</td>
        <td>
            Household income category:<br>
            1 = &lt;$30k<br>
            2 = $30-60k<br>
            3 = $60-100k<br>
            4 = $100-150k<br>
            5 = $150k+
        </td>
    </tr>
    <tr>
        <td>hinc</td>
        <td>Household income</td>
    </tr>
    <tr>
        <td>hworkers</td>
        <td>Number of workers in household</td>
    </tr>
    <tr>
        <td>veh</td>
        <td>Number of vehicles in household</td>
    </tr>
    <tr>
        <td>persons</td>
        <td>Number of persons in household</td>
    </tr>
    <tr>
        <td>hht</td>
        <td>
            Household/family type:<br>
            0 = Not in universe (vacant or GQ)<br>
            1 = Family household: married-couple<br>
            2 = Family household: male householder, no wife present<br>
            3 = Family household: female householder, no husband present<br>
            4 = Nonfamily household: male householder, living alone<br>
            5 = Nonfamily household: male householder, not living alone<br>
            6 = Nonfamily household: female householder, living alone<br>
            7 = Nonfamily household: female householder, not living alone
        </td>
    </tr>
    <tr>
        <td>bldgsz</td>
        <td>
            Building size - Number of Units in Structure & Quality:<br>
            1 = Mobile home or trailer<br>
            2 = One-family house detached<br>
            3 = One-family house attached<br>
            8 = 20-49 Apartments<br>
            9 = 50 or more apartments<br>
        </td>
    </tr>
    <tr>
        <td>unittype</td>
        <td>Household unit type:<br>
            0 = Non-GQ Household<br>
            1 = GQ Household
        </td>
    </tr>
    <tr>
        <td>version</td>
        <td>Synthetic population run version. Presently set to 0.</td>
    </tr>
    <tr>
        <td>poverty</td>
        <td>Poverty indicator utilized for social equity reports. Percentage value where value &lt;= 2 (200% of the <a href="https://aspe.hhs.gov/2020-poverty-guidelines">Federal Poverty Level</a>) indicates household is classified under poverty.</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="population_synth_persons"></a>
### POPULATION SYNTHESIZER PERSON DATA
### `PERSONS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>hhid</td>
        <td>Household ID</td>
    </tr>
    <tr>
        <td>perid</td>
        <td>Person ID</td>
    </tr>
    <tr>
        <td>Household_serial_no</td>
        <td>Household serial number</td>
    </tr>
    <tr>
        <td>pnum</td>
        <td>Person Number</td>
    </tr>
    <tr>
        <td>age</td>
        <td>Age of person</td>
    </tr>
    <tr>
        <td>sex</td>
        <td>
            Gender of person<br>
            1 = Male<br>
            2 = Female
        </td>
    </tr>
    <tr>
        <td>military</td>
        <td>
            Military status of person:<br>
            0 = N/A Less than 17 Years Old<br>
            1 = Yes, Now on Active Duty<br>
        </td>
    </tr>
    <tr>
        <td>pemploy</td>
        <td>
            Employment status of person:<br>
            1 = Employed Full-Time<br>
            2 = Employed Part-Time<br>
            3 = Unemployed or Not in Labor Force<br>
            4 = Less than 16 Years Old
        </td>
    </tr>
    <tr>
        <td>pstudent</td>
        <td>
            Student status of person:<br>
            1 = Pre K-12<br>
            2 = College Undergrad+Grad and Prof. School<br>
            3 = Not Attending School
        </td>
    </tr>
    <tr>
        <td>ptype</td>
        <td>
            Person type:
            <table>
                <tr>
                    <th>ptype_desc</th>
                    <th>age</th>
                    <th>work_status</th>
                    <th>school_status</th>
                </tr>
                <tr>
                    <td>
                        1 = Full-time Worker<br>
                        2 = Part-time Worker<br>
                        3 = College Student<br>
                        4 = Non-working Adult<br>
                        5 = Non-working Senior<br>
                        6 = Driving Age Student<br>
                        7 = Non-driving Student<br>
                        8 = Pre-school
                    </td>
                    <td>
                        18+<br>
                        18+<br>
                        18+<br>
                        18-64<br>
                        65+<br>
                        16-17<br>
                        6-16<br>
                        0-5
                    </td>
                    <td>
                        Full-time<br>
                        Part-time<br>
                        Any<br>
                        Unemployed<br>
                        Unemployed<br>
                        Any<br>
                        None<br>
                        None
                    </td>
                    <td>
                        None<br>
                        None<br>
                        College+<br>
                        None<br>
                        None<br>
                        Pre-college<br>
                        Pre-college<br>
                        None
                    </td>
                </tr>
            </table>
        </td>
    </tr>
    <tr>
        <td>educ</td>
        <td>
            Educational attainment:<br>
            1 = No schooling completed<br>
            9 = High school graduate<br>
            13 = Bacehlor's degree<br>
        </td>
    </tr>
    <tr>
        <td>grade</td>
        <td>
            School grade of person:<br>
            0 = N/A (not attending school)<br>
            2 = K to grade 8<br>
            5 = Grade 9 to grade 12<br>
            6 = College undergraduate<br>
        </td>
    </tr>
    <tr>
        <td>occen5</td>
        <td>
            Occupation:<br>
            0 = Not in universe (Under 16 years or LAST-WRK = 2)<br>
            1..997 = Legal census occupation code
        </td>
    </tr>
    <tr>
        <td>occsoc5</td>
        <td>Detailed occupation codes defined by the <a href="https://www.bls.gov/soc/">Standard Occupational Classification (SOC)</a> system</td>
    </tr>
    <tr>
        <td>indcen</td>
        <td>Industry code defined in PECAS:  They are about 270 industry categories grouped by 6-digit NAICS code (North American Industrial Classification System)</td>
    </tr>
    <tr>
        <td>weeks</td>
        <td>
            Weeks worked in 2010:<br>
            1 = 50 to 52 weeks<br>
            5 = 14 to 26 weeks<br>
        </td>
    </tr>
    <tr>
        <td>
            hours
        </td>
        <td>
            Hours worked in 2010:<br>
            0 = Not in universe(Under 16 years)<br>
            1..99 = 1 to 99 hours worked per week
        </td>
    </tr>
    <tr>
        <td>race1p</td>
        <td>
            Race of person:<br>
            1 = White Alone<br>
            2 = Black or African American Alone<br>
            5 = American Indian and Alaska Native Tribes specified; or American Indian or Alaska Native, not specified and no other races<br>
            6 = Asian Alone<br>
            7 = Native Hawaiian and Other Pacific Islander Alone<br>
            8 = Some Other Race Alone<br>
            9 = Two or More Major Race Groups
        </td>
    </tr>
    <tr>
        <td>
            hisp
        </td>
        <td>
            Hispanic flag:<br>
            Non-Hispanic<br>
            Hispanic
        </td>
    </tr>
    <tr>
        <td>version</td>
        <td>Synthetic population run version. Presently set to 0.</td>
    </tr>
    <tr>
        <td>timeFactorWork</td>
        <td>Mode choice factor for the in-vehicle time coefficient; computed from a lognormal distribution. They are calculated in the CT-RAMP Java software and appended to the person CSV file at the top of ABM modeling chain in the first iteration. In the 2nd and 3rd iterations, they are read from the updated persons.csv rather than computed again.</td>
    </tr>
    <tr>
        <td>timeFactorNonWork</td>
        <td>Mode choice factor for the in-vehicle time coefficient; computed from a lognormal distribution. They are calculated in the CT-RAMP Java software and appended to the person CSV file at the top of ABM modeling chain in the first iteration. In the 2nd and 3rd iterations, they are read from the updated persons.csv rather than computed again.</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="esri_hwy_node"></a>
### ESRI Highway Network Node Input
### `HWYCOV.E00`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>ARC#</td>
        <td>ESRI-assigned ID </td>
    </tr>
    <tr>
        <td>HWYCOV#</td>
        <td>ESRI-assigned link ID ( for shape files this field is: HWYCOV_ ) </td>
    </tr>
    <tr>
        <td>HWYCOV-ID</td>
        <td>SANDAG-assigned link ID ( for shape files this field is: HWYCOV_ID )</td>
    </tr>
    <tr>
        <td>XNM1</td>
        <td>First cross street name </td>
    </tr>
    <tr>
        <td>XNM2 </td>
        <td>Second cross street name </td>
    </tr>
    <tr>
        <td>TEMP </td>
        <td>Temporary field </td>
    </tr>
    <tr>
        <td>X-COORD </td>
        <td>Coordinate value of the node in the X direction (east-west)</td>
    </tr>
    <tr>
        <td>Y-COORD </td>
        <td>Coordinate value of the node in the Y direction (north-south)</td>
    </tr>
    <tr>
        <td>Z-COORD </td>
        <td>Coordinate value of the node in the Z direction (elevation)</td>
    </tr>
    <tr>
        <td>IUCNT </td>
        <td>Program-assigned initial/upgrade control code for plotting</td>
    </tr>
    <tr>
        <td>SPHERE</td>
        <td>Jurisdiction sphere of influence</td>
    </tr>
    <tr>
        <td>HNODE</td>
        <td>Node number that corresponds to link AN and BN fields</td>
    </tr>
    <tr>
        <td>IYR </td>
        <td>The year the node opened to traffic</td>
    </tr>
    <tr>
        <td>IJUR</td>
        <td>
            Initial intersection control jurisdiction where:<br>
            1 = State facilities<br>
            2 = Congestion Management Plan (CMP)<br>
            3 = Regional Arterial System (RAS)<br>
            4 = Regionally Significant Arterials<br>
            5 = Local facilities
        </td>
    </tr>
    <tr>
        <td>ICNT</td>
        <td>
            Intersection control type where:<br>
            0 = No Control<br>
            1 = Traffic Signal Control<br>
            2 = All-Way Stop Sign<br>
            3 = Two-Way Stop Sign<br>
            4 = Ramp Meter<br>
            5 = Ramp Meter with HOV lane meter<br>
            6 = Light Rail Crossing<br>
            7 = Toll Booth<br>
            8 = Prevent Control
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="esri_hwy_link"></a>
### ESRI Highway Network Link Input
### `HWYCOV.E00`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>FNODE#</td>
        <td>ESRI-assigned FROM node number </td>
    </tr>
    <tr>
        <td>TNODE#</td>
        <td>ESRI-assigned TO node number </td>
    </tr>
    <tr>
        <td>LPOLY#</td>
        <td>ESRI-assigned left polygon number </td>
    </tr>
    <tr>
        <td>RPOLY#</td>
        <td>ESRI-assigned right polygon number </td>
    </tr>
    <tr>
        <td>LENGTH</td>
        <td>Length of link in feet </td>
    </tr>
    <tr>
        <td>HWYCOV#</td>
        <td>ESRI-assigned link ID ( for shape files this field is: HWYCOV_ ) </td>
    </tr>
    <tr>
        <td>HWYCOV-ID</td>
        <td>SANDAG-assigned link ID ( for shape files this field is: HWYCOV_ID ) </td>
    </tr>
    <tr>
        <td>QID</td>
        <td>Queue backup (bottleneck) ID: QID > 0 = the bottleneck </td>
    </tr>
    <tr>
        <td>CCSTYLE</td>
        <td>Functional classification</td>
    </tr>
    <tr>
        <td>UVOL</td>
        <td>Unadjusted 24-hour forecasted volume </td>
    </tr>
    <tr>
        <td>AVOL</td>
        <td>Adjusted 24-hour forecasted volume </td>
    </tr>
    <tr>
        <td>TMP1</td>
        <td>Temporary field </td>
    </tr>
    <tr>
        <td>TMP2</td>
        <td>Temporary field </td>
    </tr>
    <tr>
        <td>PLOT</td>
        <td>Scalable freeway plotting code </td>
    </tr>
    <tr>
        <td>SPHERE</td>
        <td>Jurisdiction sphere of influence, combination of city code and community planning area code: 1438, 14 for City of San Diego, 38 for College Area)</td>
    </tr>
    <tr>
        <td>RTNO</td>
        <td>Program assigned route number </td>
    </tr>
    <tr>
        <td>LKNO</td>
        <td>Program assigned sequential link number </td>
    </tr>
    <tr>
        <td>NM</td>
        <td>Street name </td>
    </tr>
    <tr>
        <td>FXNM</td>
        <td>Cross street name at the FROM end of the link </td>
    </tr>
    <tr>
        <td>TXNM</td>
        <td>Cross street name at the TO end of the link </td>
    </tr>
    <tr>
        <td>AN</td>
        <td>A node number </td>
    </tr>
    <tr>
        <td>BN</td>
        <td>B node number </td>
    </tr>
    <tr>
        <td>COJUR</td>
        <td>
            Count jurisdiction code<br>
            Sphere and count code jurisdictions where:<br>
            1 = Carlsbad<br>
            2 = Chula Vista<br>
            3 = Coronado<br>
            4 = Del Mar<br>
            5 = El Cajon<br>
            6 = Encinitas<br>
            7 = Escondido<br>
            8 = Imperial Beach<br>
            9 = La Mesa<br>
            10 = Lemon Grove<br>
            11 = National City<br>
            12 = Oceanside<br>
            13 = Poway<br>
            14 = San Diego City<br>
            15 = San Marcos<br>
            16 = Santee<br>
            17 = Solana Beach<br>
            18 = Vista<br>
            19 = San Diego County<br>
            20 = Caltrans
        </td>
    </tr>
    <tr>
        <td>COSTAT</td>
        <td>Count station number</td>
    </tr>
    <tr>
        <td>COLOC</td>
        <td>
            Count locations<br>
            Count location code where:<br>
            0 = The count was taken on another link but is being applied to this link<br>
            1 = The count was taken on this link
        </td>
    </tr>
    <tr>
        <td>RLOOP</td>
        <td>
            Freeway Count Station Number where:<br>
            1 - 999 = Traffic census stations<br>
            5000 - 5999 = Ramp meter freeway stations
        </td>
    </tr>
    <tr>
        <td>ADTLK</td>
        <td>Link number for ADT use</td>
    </tr>
    <tr>
        <td>ADTVL</td>
        <td>Observed base year ground count (in hundreds)</td>
    </tr>
    <tr>
        <td>PKPCT</td>
        <td>Peak hour percentage</td>
    </tr>
    <tr>
        <td>TRPCT</td>
        <td>Truck percentage</td>
    </tr>
    <tr>
        <td>SECNO</td>
        <td>Section number for level of service analysis</td>
    </tr>
    <tr>
        <td>DIR</td>
        <td>
            Link direction where:<br>
            1 = Northbound<br>
            2 = Westbound<br>
            3 = Southbound<br>
            4 = Eastbound<br><i>
            Note: This is programmatically populated and based on from-to node orientation. For general link direction, please refer to NM field.</i>
        </td>
    </tr>
    <tr>
        <td>FFC</td>
        <td>Federal function class</td>
    </tr>
    <tr>
        <td>CLASS</td>
        <td>It stores the zone number where the TO node is in</td>
    </tr>
    <tr>
        <td>ASPD</td>
        <td>Adjusted (during calibration) link speed (miles/hour)</td>
    </tr>
    <tr>
        <td>IYR</td>
        <td>The year the link opened to traffic</td>
    </tr>
    <tr>
        <td>IJUR</td>
        <td>
            Link jurisdiction type where:<br>
            1 = State facilities<br>
            2 = Congestion Management Plan (CMP)<br>
            3 = Regional Arterial System (RAS)<br>
            4 = Regionally Significant Arterials (RSA)<br>
            5 = Local facilities<br>
            6 = Local road
        </td>
    </tr>
    <tr>
        <td>IFC</td>
        <td>
            Initial functional classification where:<br>
            1 = Freeway<br>
            2 = Prime arterial<br>
            3 = Major arterial<br>
            4 = Collector<br>
            5 = Local collector<br>
            6 = Rural collector<br>
            7 = Local (Non-Circulation Element) road<br>
            8 = Freeway connector ramps<br>
            9 = Local ramps<br>
            10 = Zone connectors
        </td>
    </tr>
    <tr>
        <td>IHOV</td>
        <td>
            Link operation type where:<br>
            1 = General purpose<br>
            2 = 2+ HOV (Managed lanes if lanes > 1)<br>
            3 = 3+ HOV (Managed lanes if lanes > 1)<br>
            4 = Toll lanes
        </td>
    </tr>
    <tr>
        <td>ITRUCK</td>
        <td>
            Truck restriction code (ITRUCK) where:<br>
            1 = All Vehicles Classes<br>
            2 = HHDT Excluded<br>
            3 = MHDT & HHDT Excluded<br>
            4 = LDT & MHDT & HHDT Excluded (All Trucks Excluded)<br>
            5 = HHDT Only<br>
            6 = MHDT & HHDT Only<br>
            7 = LHDT & MHDT & HHDT Only (Truck Only)
        </td>
    </tr>
    <tr>
        <td>ISPD</td>
        <td>Posted speed limit</td>
    </tr>
    <tr>
        <td>ITSPD</td>
        <td>Not currently in use</td>
    </tr>
    <tr>
        <td>IWAY</td>
        <td>One or two way operations</td>
    </tr>
    <tr>
        <td>IMED</td>
        <td>
            Median type where:<br>
            1 = No median<br>
            2 = Raised or fixed median<br>
            3 = Continuous left turn center lane
        </td>
    </tr>
    <tr>
        <td>COST</td>
        <td>Link auto operating cost</td>
    </tr>
    <tr>
        <td>ITOLLO</td>
        <td>
            Off-Peak toll cost (cent)<br>
            Link toll costs with a value range of 1-200 where:<br>
            1 = $0.01 per mile<br>
            200 = $2.00 per mile
        </td>
    </tr>
    <tr>
        <td>ITOLLA</td>
        <td>
            AM Peak toll cost (cent)<br>
            Link toll costs with a value range of 1-200 where:<br>
            1 = $0.01 per mile<br>
            200 = $2.00 per mile
        </td>
    </tr>
    <tr>
        <td>ITOLLP</td>
        <td>
            PM Peak toll cost (cent)<br>
            Link toll costs with a value range of 1-200 where:<br>
            1 = $0.01 per mile<br>
            200 = $2.00 per mile
        </td>
    </tr>
    <tr>
        <td>ABLNO *</td>
        <td>Off-Peak number of lanes in the FROM-TO direction</td>
    </tr>
    <tr>
        <td>ABLNA *</td>
        <td>AM Peak number of lanes in the FROM-TO direction</td>
    </tr>
    <tr>
        <td>ABLNP *</td>
        <td>PM Peak number of lanes in the FROM-TO direction</td>
    </tr>
    <tr>
        <td>ABAU *</td>
        <td>Number of auxiliary lanes in the FROM-TO direction</td>
    </tr>
    <tr>
        <td>ABPCT *</td>
        <td>Directional split in the FROM-TO direction</td>
    </tr>
    <tr>
        <td>ABPHF *</td>
        <td>Peak hour factor in the FROM-TO direction</td>
    </tr>
    <tr>
        <td>ABCNT *</td>
        <td>
            Intersection control type at the TO end of the link:<br>
            0 = No Control<br>
            1 = Traffic Signal<br>
            2 = All-Way Stop Sign<br>
            3 = Two-Way Stop Sign<br>
            4 = Ramp Meter<br>
            5 = Ramp Meter with HOV lane meter<br>
            6 = Light Rail Crossing<br>
            7 = Toll Booth<br>
            9 = Prevent Control
        </td>
    </tr>
    <tr>
        <td>ABTL *</td>
        <td>
            Intersection approach through lanes at the TO end of the link:<br>
            0~4 = number of through lanes<br>
            7 = Free<br>
            8 = Prohibited<br>
            9 = No dedicated lane for the movement
        </td>
    </tr>
    <tr>
        <td>ABRL *</td>
        <td>
            Intersection approach right-turn lanes at the TO end of the link:<br>
            0~2 = number of through lanes<br>
            7 = Free<br>
            8 = Prohibited<br>
            9 = No dedicated lane for the movement
        </td>
    </tr>
    <tr>
        <td>ABLL *</td>
        <td>
            Intersection approach left-turn lanes at the TO end of the link:<br>
            0~2 = number of through lanes<br>
            7 = Free<br>
            8 = Prohibited<br>
            9 = No dedicated lane for the movement
        </td>
    </tr>
    <tr>
        <td>ABTLB *</td>
        <td>Link ID (hwycov#) of through-connected link </td>
    </tr>
    <tr>
        <td>ABRLB *</td>
        <td>Link ID (hwycov#) of right turn-connected link </td>
    </tr>
    <tr>
        <td>ABLLB *</td>
        <td>Link ID (hwycov#) of left turn-connected link </td>
    </tr>
    <tr>
        <td>ABGC *</td>
        <td>Intersection green-to-cycle ratio at the TO end of the link (%) </td>
    </tr>
    <tr>
        <td>ABPLC *</td>
        <td>Per-lane capacity per hour</td>
    </tr>
    <tr>
        <td>ABCPO *</td>
        <td>Off-Peak period mid-link capacity (18 hours) </td>
    </tr>
    <tr>
        <td>ABCPA *</td>
        <td>AM Peak period mid-link capacity (3 hours) </td>
    </tr>
    <tr>
        <td>ABCPP *</td>
        <td>PM Peak period mid-link capacity (3 hours) </td>
    </tr>
    <tr>
        <td>ABCXO *</td>
        <td>Off-Peak period intersection-approach capacity (18 hours) </td>
    </tr>
    <tr>
        <td>ABCXA *</td>
        <td>AM Peak period intersection-approach capacity (3 hours) </td>
    </tr>
    <tr>
        <td>ABCXP *</td>
        <td>PM Peak period intersection-approach capacity (3 hours) </td>
    </tr>
    <tr>
        <td>ABCHO *</td>
        <td>Off-Peak hourly mid-link capacity </td>
    </tr>
    <tr>
        <td>ABCHA *</td>
        <td>AM Peak hourly mid-link capacity </td>
    </tr>
    <tr>
        <td>ABCHP *</td>
        <td>PM Peak hourly mid-link capacity </td>
    </tr>
    <tr>
        <td>ABTMO *</td>
        <td>
            Off-Peak link time in minutes in the FROM-TO direction<br>
            A standard calculation is speed (mph) using time and length:<br>
            Speed(mph) = [length(ft)*1(mi)/5280(ft)]/[abtmo(min)*1(hr)/60(min)]
        </td>
    </tr>
    <tr>
        <td>ABTMA *</td>
        <td>
            AM Peak link time in minutes in the FROM-TO direction<br>
            A standard calculation is speed (mph) using time and length:<br>
            Speed(mph) = [length(ft)*1(mi)/5280(ft)]/[abtmo(min)*1(hr)/60(min)]
        </td>
    </tr>
    <tr>
        <td>ABTMP *</td>
        <td>
            PM Peak link time in minutes in the FROM-TO direction<br>
            A standard calculation is speed (mph) using time and length:<br>
            Speed(mph) = [length(ft)*1(mi)/5280(ft)]/[abtmo(min)*1(hr)/60(min)]
        </td>
    </tr>
    <tr>
        <td>ABTXO *</td>
        <td>Off-Peak intersection delay time </td>
    </tr>
    <tr>
        <td>ABTXA *</td>
        <td>AM Peak intersection delay time </td>
    </tr>
    <tr>
        <td>ABTXP *</td>
        <td>PM Peak intersection delay time </td>
    </tr>
    <tr>
        <td>ABCST *</td>
        <td>Total link cost, generalized cost (in cents) of 19cents/mile + 35cents/minute </td>
    </tr>
    <tr>
        <td>ABVLA *</td>
        <td>Adjusted AM Peak hour volume in the FROM-TO direction </td>
    </tr>
    <tr>
        <td>ABVLP *</td>
        <td>Adjusted PM Peak hour volume in the FROM-TO direction </td>
    </tr>
    <tr>
        <td>ABLOS *</td>
        <td>
            Directional daily Level of Service (LOS) where:<br>
            1 = LOS A<br>
            2 = LOS B<br>
            3 = LOS C<br>
            4 = LOS D<br>
            5 = LOS E<br>
            6 = LOS F<br>
            7 = LOS F for 1 hour<br>
            8 = LOS F for 2 hours, etc.
        </td>
    </tr>
    <tr>
        <td>LNMI</td>
        <td>Lane Miles for 2-ways</td>
    </tr>
    <tr>
        <td colspan="2"><i>
            *Each of these fields are duplicated with the prefix "BA" for the opposite (TO-FROM) direction<br>
            *Turn link arrows on to reveal directionality:<br>
            *A (FROM) -----------------------------> B (TO)
        </i></td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="hwy_turns"></a>
### Highway Network Turns File
### `TURNS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>from_id</td>
        <td>The link id where to prohibit the turn from</td>
    </tr>
    <tr>
        <td>to_id</td>
        <td>The link id where to prohibit the turn to</td>
    </tr>
    <tr>
        <td>penalty</td>
        <td>The additional time (in minutes) added to the turn. the value "null" means no turn allowed.</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="hwy_link_turns"></a>
### Highway Network Link Type Turns Table
### `LINKTYPETURNS.DBF`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>FROM</td>
        <td>from link class of 1 or 9</td>
    </tr>
    <tr>
        <td>TO</td>
        <td>to link class of 9 or 1</td>
    </tr>
    <tr>
        <td>LEFT</td>
        <td>additional time added to left turn movement (in mins)</td>
    </tr>
    <tr>
        <td>RIGHT</td>
        <td>additional time added to right turn movement (in mins)</td>
    </tr>
    <tr>
        <td>STRAIGHT</td>
        <td>additional time added to straight turn movement (in mins)</td>
    </tr>
    <tr>
        <td>UTURN</td>
        <td>additional time added to u-turn movement (in mins)</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="hwy_link_turns_cost"></a>
### Highway Network Link Type Turns Cost Table
### `LINKTYPETURNSCST.DBF`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>FROM</td>
        <td>from link class of 1 or 9</td>
    </tr>
    <tr>
        <td>TO</td>
        <td>to link class of 9 or 1</td>
    </tr>
    <tr>
        <td>LEFT</td>
        <td>additional cost added to left turn movement (in cents)</td>
    </tr>
    <tr>
        <td>RIGHT</td>
        <td>additional cost added to right turn movement (in cents)</td>
    </tr>
    <tr>
        <td>STRAIGHT</td>
        <td>additional cost added to straight turn movement (in cents)</td>
    </tr>
    <tr>
        <td>UTURN</td>
        <td>additional cost added to uturn movement (in cents)</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="hwy_link_vehicle_class_toll_factors"></a>
### Highway Network Vehicle Class Toll Factors File
### `vehicle_class_toll_factors.csv`

Required file. Used to specify the relative toll values by six vehicle classes by Facility name, scenario year and time of day. Can be used, for example, to identify "free for HOV" type managed lane facilties. Used by the Import network Modeller tool.

Example:
```
Facility_name, Year, Time_of_Day, DA_Factor, S2_Factor, S3_Factor, TRK_L_Factor, TRK_M_Factor, TRK_H_Factor
I-15,          2016,          EA,       1.0,       0.0,       0.0,          1.0,         1.03,         2.33
SR-125,        2016,         ALL,       1.0,       1.0,       1.0,          1.0,         1.03,         2.33
I-5,           2035,         ALL,       1.0,       1.0,       0.0,          1.0,         1.03,         2.33
```

The toll values for each class on each link are calculated by multiplying the input toll value from hwycov.e00 (ITOLLA, ITOLLP, ITOLLO) by this factor, matched by the Facility name (together with the toll factors from <a href="#hwy_link_off_peak_toll_factors">off_peak_toll_factors.csv</a> in converting ITOLLO to the off-peak times-of-day). 

The network links are matched to a record in this file based on the NM, FXNM or TXNM values (in that order). A simple substring matching is used, so the record with Facility_name "I-15" matches any link with name "I-15 SB", "I-15 NB", "I-15/DEL LAGO DAR NB" etc. The records should not be overlapping: if there are two records which match a given link it will be an arbitrary choice as to which one is used.

Note that if a link does not match to a record in this file, the default factors (specified in the table below) will be applied to said link. It is OK if there are records for which there are no link tolls.

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Facility_name</td>
        <td>Name of the facility, used in the substring matching with links by NM, FXNM or TXNM fields</td>
    </tr>
    <tr>
        <td>Year</td>
        <td>Scenario year</td>
    </tr>
    <tr>
        <td>Time_of_Day</td>
        <td>
            Time of day period:<br>
            EA = Early morning (3am - 5:59am)<br>
            AM = AM peak (6am to 8:59am)<br>
            MD = Mid-day (9am to 3:29pm)<br>
            PM = PM peak (3:30pm to 6:59pm)<br>
            EV = Evening (7pm to 2:59am)<br>
            ALL = All time of day periods
        </td>
    </tr>
    <tr>
        <td>DA_Factor</td>
        <td>Positive toll factor for Drive Alone (SOV) vehicle classes. The default value is 1.0</td>
    </tr>
    <tr>
        <td>S2_Factor</td>
        <td>Positive toll factor for Shared 2 person (HOV2) vehicle classes. The default value is 1.0</td>
    </tr>
    <tr>
        <td>S3_Factor</td>
        <td>Positive toll factor for Shared 3+ person (HOV3) vehicle classes. The default value is 1.0</td>
    </tr>
    <tr>
        <td>TRK_L_Factor</td>
        <td>Positive toll factor for Light Truck (TRKL) vehicle classes. The default value is 1.0</td>
    </tr>
    <tr>
        <td>TRK_M_Factor</td>
        <td>Positive toll factor for Medium Truck (TRKM) vehicle classes. The default value is 1.03</td>
    </tr>
    <tr>
        <td>TRK_H_Factor</td>
        <td>Positive toll factor for Heavy Truck (TRKH) vehicle classes. The default value is 2.03</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="hwy_link_off_peak_toll_factors"></a>
### Highway Network Off-Peak Toll Factors File
### `off_peak_toll_factors.csv`

Optional file. Used to specify different tolls in the off-peak time-of-day scenarios based on the single link ITOLLO field, together with the tolls by vehicle class from <a href="#hwy_link_vehicle_class_toll_factors">vehicle_class_toll_factors.csv</a>.
Used by the Import network Modeller tool.

Example:
```
Facility_name, OP_EA_factor, OP_MD_factor, OP_EV_factor
I-15,                  0.75,          1.0,         0.75
SR-125,                1.0 ,          1.0,         1.0
SR-52,                 0.8 ,          1.0,         0.8
```

See note re: network link matching under <a href="#hwy_link_vehicle_class_toll_factors">vehicle_class_toll_factors.csv</a>. Note that all facilities need not be specified, links not matched will use a factor of 1.0.

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Facility_name</td>
        <td>Name of the facility, used in the substring matching with links by NM, FXNM or TXNM fields</td>
    </tr>
    <tr>
        <td>OP_EA_FACTOR</td>
        <td>Positive toll factor for Early AM period tolls</td>
    </tr>
    <tr>
        <td>OP_MD_FACTOR</td>
        <td>Positive toll factor for Midday period tolls</td>
    </tr>
    <tr>
        <td>OP_EV_FACTOR</td>
        <td>Positive toll factor for Evening period tolls</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="hwy_link_vehicle_class_availability"></a>
### Highway Network Vehicle Class Toll Factors File
### `vehicle_class_availability.csv`

Optional file. Specifies the availability / unavailability of six vehicle classes for five times-of-day by Facility name. This will override any mode / vehicle class availability specified directly on the network (hwycov.e00), via ITRUCK and IHOV fields. Used in the generation of time-of-day Emme scenarios in the Master run Modeller tool.

Example:
```
Facility_name, vehicle_class, EA_Avail, AM_Avail, MD_Avail, PM_Avail, EV_Avail
I-15,                     DA,        1,        1,        1,        1,        1
I-15,                     S2,        1,        1,        1,        1,        1
I-15,                     S3,        1,        0,        1,        0,        1
I-15,                  TRK_L,        1,        1,        1,        1,        1
I-15,                  TRK_M,        1,        0,        0,        0,        1
I-15,                  TRK_H,        1,        0,        0,        0,        1
```

See note re: network link matching under <a href="#hwy_link_vehicle_class_toll_factors">vehicle_class_toll_factors.csv</a>. Note that all facilities need not be specified, links not matched will use the availability as indicated by the link fields in hwycov.e00.

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Facility_name</td>
        <td>Name of the facility, used in the substring matching with links by NM, FXNM or TXNM fields</td>
    </tr>
    <tr>
        <td>Vehicle_class</td>
        <td>Name of the vehicle class, one of DA, S2, S3, TRK_L, TRK_M, or TRK_H</td>
    </tr>
    <tr>
        <td>EA_Avail</td>
        <td>For this facility and vehicle class, is available for Early AM period (0 or 1)</td>
    </tr>
    <tr>
        <td>AM_Avail</td>
        <td>For this facility and vehicle class, is available for AM Peak period (0 or 1)</td>
    </tr>
    <tr>
        <td>MD_Avail</td>
        <td>For this facility and vehicle class, is available for Midday period (0 or 1)</td>
    </tr>
    <tr>
        <td>PM_Avail</td>
        <td>For this facility and vehicle class, is available for PM Peak period (0 or 1)</td>
    </tr>
    <tr>
        <td>EV_Avail</td>
        <td>For this facility and vehicle class, is available for Evening period (0 or 1)</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="esri_arc_att"></a>
### ESRI Transit Network Arc Attributes Input 
### `TRCOV.E00`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>FNODE#</td>
        <td>Arc/Info assigned node number at "from" end of arc.</td>
    </tr>
    <tr>
        <td>TNODE#</td>
        <td>Arc/Info assigned node number at "to" end of arc.</td>
    </tr>
    <tr>
        <td>LPOLY#</td>
        <td>Arc/Info assigned left polygon number.</td>
    </tr>
    <tr>
        <td>RPOLY#</td>
        <td>Arc/Info assigned right polygon number.</td>
    </tr>
    <tr>
        <td>LENGTH</td>
        <td>Arc/Info computed length of arc (feet).</td>
    </tr>
    <tr>
        <td>TRCOV#</td>
        <td>Arc/Info assigned unique, sequential ID number.</td>
    </tr>
    <tr>
        <td>TRCOV-ID</td>
        <td>User assigned unique, fixed ID number.</td>
    </tr>
    <tr>
        <td>VOL1</td>
        <td>Forecasted Daily Ridership (Whole Numbers)</td>
    </tr>
    <tr>
        <td>VOL2</td>
        <td>Program assigned volume.</td>
    </tr>
    <tr>
        <td>FX</td>
        <td>Arc/Info assigned x-coordinate at FNODE#.</td>
    </tr>
    <tr>
        <td>FY</td>
        <td>Arc/Info assigned y-coordinate at FNODE#.</td>
    </tr>
    <tr>
        <td>TX</td>
        <td>Arc/Info assigned x-coordinate at TNODE#.</td>
    </tr>
    <tr>
        <td>TY</td>
        <td>Arc/Info assigned y-coordinate at TNODE#.</td>
    </tr>
    <tr>
        <td>TMP1</td>
        <td>Temporary variable.</td>
    </tr>
    <tr>
        <td>TMP2</td>
        <td>Temporary variable.</td>
    </tr>
    <tr>
        <td>RTNO</td>
        <td>Program assigned route number.</td>
    </tr>
    <tr>
        <td>LKNO</td>
        <td>Program assigned sequential link number.</td>
    </tr>
    <tr>
        <td>NM</td>
        <td>Road name.</td>
    </tr>
    <tr>
        <td>FXNM</td>
        <td>Program assigned cross street name at "from" end of arc.</td>
    </tr>
    <tr>
        <td>TXNM</td>
        <td>Program assigned cross street name at "to" end of arc.</td>
    </tr>
    <tr>
        <td>AN</td>
        <td>Tranplan highway node number at "from" end.</td>
    </tr>
    <tr>
        <td>BN</td>
        <td>Tranplan highway node number at "to" end.</td>
    </tr>
    <tr>
        <td>DIR</td>
        <td>
            Link direction, where:<br>
            1 = Southbound<br>
            2 = Eastbound<br>
            3 = Northbound<br>
            4 = Westbound
        </td>
    </tr>
    <tr>
        <td>OSPD</td>
        <td>Observed speed.</td>
    </tr>
    <tr>
        <td>IYR</td>
        <td>Initial year that the arc is first opened to traffic</td>
    </tr>
    <tr>
        <td>IJUR</td>
        <td>
            Initial jurisdiction controlling arc, where:<br>
            1 = State facility<br>
            2 = Non-state Congestion Management Program (CMP) route<br>
            3 = Regional Arterial System<br>
            4 = Other Major roads<br>
            5 = Local road
        </td>
    </tr>
    <tr>
        <td>IFC</td>
        <td>
            Initial circulation element functional classification, where:<br>
            1 = Freeway<br>
            2 = Prime Arterial<br>
            3 = Major Arterial<br>
            4 = Collector<br>
            5 = Local Collector<br>
            6 = Rural Collector<br>
            7 = Local Street<br>
            8 = Freeway to Freeway Ramp<br>
            9 = Ramp<br>
            10 = Zone Connector<br>
            11 = Rail Line<br>
            12 = Bus Street<br>
            13 = ADT Link
        </td>
    </tr>
    <tr>
        <td>IHOV</td>
        <td>
            HOV indicator where:<br>
            1 = Non-HOV facility<br>
            2 = HOV facility
        </td>
    </tr>
    <tr>
        <td>ISPD</td>
        <td>Initial posted speed (miles per hour)</td>
    </tr>
    <tr>
        <td>IWAY</td>
        <td>
            Initial one- or two-way operation, where:<br>
            1 = One-way
            2 = Two-way
        </td>
    </tr>
    <tr>
        <td>IMED</td>
        <td>
            Initial median condition, where:<br>
            1 = No Median<br>
            2 = Raised Median<br>
            3 = Center Left Turn Lane
        </td>
    </tr>
    <tr>
        <td>FWYLEN</td>
        <td>Length of the segment the route travels on freeway (in miles)</td>
    </tr>
    <tr>
        <td>ABLNO</td>
        <td>Initial mid-block lanes in "from-to" direction for the off-peak hours.</td>
    </tr>
    <tr>
        <td>ABLNA</td>
        <td>Initial mid-block lanes in "from-to" direction for the AM peak.</td>
    </tr>
    <tr>
        <td>ABLNP</td>
        <td>Initial mid-block lanes in "from-to" direction for the PM peak.</td>
    </tr>
    <tr>
        <td>ABAU</td>
        <td>Initial auxiliary lanes in "from-to" direction.</td>
    </tr>
    <tr>
        <td>ABCNT</td>
        <td>
            Initial intersection control type at "to" end, where:<br>
            0 = No Control<br>
            1 = Traffic Signal<br>
            2 = All-way Stop Sign<br>
            3 = Two-way Stop Sign<br>
            4 = Ramp Meter<br>
            5 = Ramp Meter with HOV Bypass<br>
            6 = LRT Crossing<br>
            7 = Toll Booth<br>
            8 = Prevent Control
        </td>
    </tr>
    <tr>
        <td>ABTL</td>
        <td>Initial intersection approach through lanes at "to" end.</td>
    </tr>
    <tr>
        <td>ABRL</td>
        <td>Initial intersection approach right turn lanes at "to" end.</td>
    </tr>
    <tr>
        <td>ABLL</td>
        <td>Initial intersection approach left turn lanes at "to" end.</td>
    </tr>
    <tr>
        <td>ABTMO</td>
        <td>Overall arc offpeak travel time in "from-to" direction.</td>
    </tr>
    <tr>
        <td>ABTMA</td>
        <td>Overall arc AM peak travel time in "from-to" direction.</td>
    </tr>
    <tr>
        <td>ABTMP</td>
        <td>Overall arc PM peak travel time in "from-to" direction.</td>
    </tr>
    <tr>
        <td>ABSTP</td>
        <td>
            Transit stop restriction indicator where:<br>
            0 = No restriction<br>
            2 = Restricted transit stop in "from-to" direction
        </td>
    </tr>
    <tr>
        <td>BALNO...BASTP</td>
        <td>Data in "to-from" direction</td>
    </tr>
    <tr>
        <td>SRT1...SRT20</td>
        <td>Transit Routes on arc, sorted on route number</td>
    </tr>
    <tr>
        <td>MINMODE</td>
        <td>
            Transit type where:<br>
            4 = Coaster Rail Line<br>
            5 = Light Rail Transit (LRT) Line<br>
            6 = Yellow Car Bus Rapid Transit (BRT)<br>
            7 = Red Car Bus Rapid Transit (BRT)<br>
            8 = Limited Express Bus<br>
            9 = Express Bus<br>
            10 = Local Bus
        </td>
    </tr>
    <tr>
        <td>LRTZONE</td>
        <td>LRT fare zone, used for zone-based fare alternatives</td>
    </tr>
    <tr>
        <td>CRZONE</td>
        <td>Commute Rail fare zone, used for zone-based alternatives</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="esri_transit_node"></a>
### ESRI Transit Network Node Attributes Input
### `TRCOV.E00`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>ARC#</td>
        <td>Arc/Info assigned TRCOV# of an arc at the node.</td>
    </tr>
    <tr>
        <td>TRCOV#</td>
        <td>Arc/Info assigned unique, sequential node identification number.</td>
    </tr>
    <tr>
        <td>TRCOV-ID</td>
        <td>User assigned unique node identification number.</td>
    </tr>
    <tr>
        <td>XNM1</td>
        <td>Program assigned cross street name.</td>
    </tr>
    <tr>
        <td>XNM2</td>
        <td>Program assigned cross street name.</td>
    </tr>
    <tr>
        <td>TEMP</td>
        <td>Temporary variable.</td>
    </tr>
    <tr>
        <td>X-COORD</td>
        <td>X coordinate in California State Plane coordinate system (in feet).</td>
    </tr>
    <tr>
        <td>Y-COORD</td>
        <td>Y coordinate in California State Plane coordinate system (in feet).</td>
    </tr>
    <tr>
        <td>Z-COORD</td>
        <td>Z coordinate – elevation (in feet).</td>
    </tr>
    <tr>
        <td>IUCNT</td>
        <td>Program assigned initial/upgrade control code for plotting.</td>
    </tr>
    <tr>
        <td>SPHERE</td>
        <td>
            Sphere number, where:<br>
            100 = Carlsbad<br>
            200 = Chula Vista<br>
            300 = Coronado<br>
            400 = Del Mar<br>
            500 = El Cajon<br>
            600 = Encinitas<br>
            700 = Escondido<br>
            800 = Imperial Beach<br>
            900 = La Mesa<br>
            1000 = Lemon Grove<br>
            1100 = National City<br>
            1200 = Oceanside<br>
            1300 = Poway<br>
            1400-1499 = City of San Diego Planning Areas<br>
            1500 = San Marcos<br>
            1600 = Santee<br>
            1700 = Solona Beach<br>
            1800 = Vista<br>
            1900-1999 = County of San Diego Planning Areas
        </td>
    </tr>
    <tr>
        <td>HNODE</td>
        <td>Unique node number for Tranplan highway models</td>
    </tr>
    <tr>
        <td>IYR</td>
        <td>Initial year that the node first exists</td>
    </tr>
    <tr>
        <td>IJUR</td>
        <td>
            Initial jurisdiction controlling intersection, where:<br>
            1 = State facility<br>
            2 = Non-state Congestion Management Program (CMP) route<br>
            3 = Regional Arterial System<br>
            4 = Other Major roads<br>
            5 = Local road
        </td>
    </tr>
    <tr>
        <td>ICNT</td>
        <td>
            Initial intersection control at node, where:<br>
            0 = No Control<br>
            1 = Traffic Signal<br>
            2 = All-way Stop Sign<br>
            3 = Two-way Stop Sign<br>
            4 = Ramp Meter<br>
            5 = Ramp Meter with HOV Bypass<br>
            6 = LRT Crossing<br>
            7 = Toll Booth<br>
            8 = Prevent Control
        </td>
    </tr>
    <tr>
        <td>TAP</td>
        <td>
            Transit Access Point, where:<br>
            0 = Not a transit access point<br>
            1-2500 = Transit access point
        </td>
    </tr>
    <tr>
        <td>TNODE</td>
        <td>Unique node number for Tranplan transit models.</td>
    </tr>
    <tr>
        <td>FZONE4</td>
        <td>Fare zone for commuter rail.</td>
    </tr>
    <tr>
        <td>FZONE6</td>
        <td>Fare zone for limited bus.</td>
    </tr>
    <tr>
        <td>FZONE7</td>
        <td>Fare zone for express bus.</td>
    </tr>
    <tr>
        <td>ISTOP</td>
        <td>
            Initial stop type, where:<br>
            0,1 = No Stop<br>
            4 = Commuter Rail<br>
            5 = Light Rail<br>
            6 = Yellow Car BRT<br>
            7 = Red Car BRT<br>
            8 = Limited Express<br>
            9 = Express<br>
            10 = Local
        </td>
    </tr>
    <tr>
        <td>IPARK</td>
        <td>NO LONGER VALID</td>
    </tr>
    <tr>
        <td>ITT</td>
        <td>
            Initial timed-transfer conditions, where:<br>
            0 = Route not timed<br>
            1 = Routes timed<br>
            7 = San Ysidro Border
        </td>
    </tr>
    <tr>
        <td>USTOP</td>
        <td>Upgrade stop type.</td>
    </tr>
    <tr>
        <td>UPARK </td>
        <td>NO LONGER VALID.</td>
    </tr>
    <tr>
        <td>WVOL</td>
        <td>Walk Access On/Offs; not used in input;</td>
    </tr>
    <tr>
        <td>AVOL</td>
        <td>Auto Access On/Offs; not used in input;</td>
    </tr>
    <tr>
        <td>XVOL</td>
        <td>Transfer Access On/Offs; not used in input;</td>
    </tr>
    <tr>
        <td>TVOL</td>
        <td>Total Access On/Offs; not used in input;</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_binary_link"></a>
### Transit Binary Link File
### `TRLINK.BIN`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Route_id:</td>
        <td>Sequential route number</td>
    </tr>
    <tr>
        <td>Link_id</td>
        <td>Link id associated with route</td>
    </tr>
    <tr>
        <td>Direction</td>
        <td>+ or -</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_binary_route"></a>
### Transit Binary Route Table
### `TRRT.BIN`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Route_id</td>
        <td>Sequential route number</td>
    </tr>
    <tr>
        <td>Route_name</td>
        <td>Route name and configuration</td>
    </tr>
    <tr>
        <td>Mode</td>
        <td>
            Line Haul Mode of route:<br>
            4 = coaster<br>
            5 = sprinter/trolley<br>
            6 = rapid bus<br>
            7 = rapid bus<br>
            8 = prem express<br>
            9 = regular express<br>
            10 = local bus
        </td>
    </tr>
    <tr>
        <td>AM_Headway</td>
        <td>AM Period Headway</td>
    </tr>
    <tr>
        <td>PM_Headway</td>
        <td>PM Period Headway</td>
    </tr>
    <tr>
        <td>OP_headway</td>
        <td>Off-peak period headway</td>
    </tr>
    <tr>
        <td>Config</td>
        <td>Same as route_name</td>
    </tr>
    <tr>
        <td>Fare</td>
        <td>Route fare</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_binary_stop"></a>
### Transit Binary Stop Table
### `TRSTOP.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Stop_id</td>
        <td>Unique stop ID</td>
    </tr>
    <tr>
        <td>Route_id</td>
        <td>Sequential route number</td>
    </tr>
    <tr>
        <td>Link_id</td>
        <td>Link id associated with route</td>
    </tr>
    <tr>
        <td>Pass_count</td>
        <td>Number of times the route passes this stop. Most of value is one, some value is 2</td>
    </tr>
    <tr>
        <td>Milepost</td>
        <td>Stop mile post</td>
    </tr>
    <tr>
        <td>Longitude</td>
        <td>Stop Longitude</td>
    </tr>
    <tr>
        <td>Latitude</td>
        <td>Stop Latitude</td>
    </tr>
    <tr>
        <td>NearNode</td>
        <td>Node number that stop is nearest to</td>
    </tr>
    <tr>
        <td>FareZone</td>
        <td>Zones defined in Fare System</td>
    </tr>
    <tr>
        <td>StopName</td>
        <td>Name of Stop</td>
    </tr>
    <tr>
        <td>MODE_NAME</td>
        <td>
            Line haul mode name:<br>
            Transfer<br>
            Center City Walk<br>
            Walk Access<br>
            Commuter Rail<br>
            Light Rail<br>
            Regional BRT (Yellow)<br>
            Regional BRT (Red)<br>
            Limited Express<br>
            Express<br>
            Local
        </td>
    </tr>
    <tr>
        <td>MODE_ID</td>
        <td>
            Mode ID<br>
            1 = Transfer<br>
            2 = Center City Walk<br>
            3 = Walk Access<br>
            4 = Commuter Rail<br>
            5 = Light Rail<br>
            6 = Regional BRT (Yellow)<br>
            7 = Regional BRT (Red)<br>
            8 = Limited Express<br>
            9 = Express<br>
            10 = Local
        </td>
    </tr>
    <tr>
        <td>PREMODE</td>
        <td>
            Premium Transit mode?<br>
            0 = No<br>
            1 = Yes
        </td>
    </tr>
    <tr>
        <td>EXPBSMODE</td>
        <td>
            Express bus mode?<br>
            0 = No<br>
            1 = Yes
        </td>
    </tr>
    <tr>
        <td>LOCMODE</td>
        <td>
            Local bus mode?<br>
            0 = No<br>
            1 = Yes
        </td>
    </tr>
    <tr>
        <td>OP_TRNTIME</td>
        <td>
            Off peak transcad matrix used by mode:<br>
            *oploctime<br>
            *oppretime
        </td>
    </tr>
    <tr>
        <td>AM_TRNTIME</td>
        <td>
            AM peak transcad matrix used by mode:<br>
            *amloctime<br>
            *ampretime
        </td>
    </tr>
    <tr>
        <td>PM_TRNTIME</td>
        <td>
            PM peak transcad matrix used by mode:<br>
            *pmloctime<br>
            *pmpretime
        </td>
    </tr>
    <tr>
        <td>MODE_ACCES</td>
        <td>Mode of access (1)</td>
    </tr>
    <tr>
        <td>MODE_EGRES</td>
        <td>Mode of egress (1)</td>
    </tr>
    <tr>
        <td>WT_IVTPK</td>
        <td>Weight for peak in-vehicle time: 1, 1.5, or 1.8</td>
    </tr>
    <tr>
        <td>WT_FWTPK</td>
        <td>Weight for peak first wait time: 1, 1.5</td>
    </tr>
    <tr>
        <td>WT_XWTPK</td>
        <td>Weight for peak transfer wait time: 1, 3</td>
    </tr>
    <tr>
        <td>WT_FAREPK</td>
        <td>Weight for peak fare: 0.46, 0.60, 0.63, 0.67, 1</td>
    </tr>
    <tr>
        <td>WT_IVTOP</td>
        <td>Weight for off-peak in-vehicle time: 1, 1.5, or 1.6</td>
    </tr>
    <tr>
        <td>WT_FWTOP</td>
        <td>Weight for off-peak first wait time: 1, 1.5</td>
    </tr>
    <tr>
        <td>WT_XWTOP</td>
        <td>Weight for off-peak transfer wait time: 1, 3</td>
    </tr>
    <tr>
        <td>WT_FAREOP</td>
        <td>Weight for off-peak fare: 0.23, 0.51, 0.52, 0.54, 0.58, 1</td>
    </tr>
    <tr>
        <td>FARE</td>
        <td>Transit fare: $0, $1.25, $1.50, $2.50, $3.00, $3.50</td>
    </tr>
    <tr>
        <td>DWELLTIME</td>
        <td>Dwell time: 0, 0.3, 0.5</td>
    </tr>
    <tr>
        <td>FARETYPE</td>
        <td>
            Fare Type:<br>
            1 = Bus<br>
            2 = Rail
        </td>
    </tr>
    <tr>
        <td>FAREFIELD</td>
        <td>
            Fare Field:<br>
            coaster fare<br>
            lightrail fare
        </td>
    </tr>
    <tr>
        <td>CRMODE</td>
        <td>Boolean if Commuter rail available</td>
    </tr>
    <tr>
        <td>LRMODE</td>
        <td>Boolean if light rail available</td>
    </tr>
    <tr>
        <td>XFERPENTM</td>
        <td>Transfer Penalty time: 5 minutes</td>
    </tr>
    <tr>
        <td>WTXFERTM</td>
        <td>Transfer Wait time: 1 minute</td>
    </tr>
    <tr>
        <td>TRNTIME_EA</td>
        <td>Early AM transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_AM</td>
        <td>AM transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_MD</td>
        <td>Midday transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_PM</td>
        <td>PM transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_EV</td>
        <td>Evening transit time impedance</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_transfer_proh"></a>
### Transit Mode Transfer Prohibitions
### `MODEXFER.DBF`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>FROM</td>
        <td>
            From mode code:<br>
            1 = Transfer<br>
            2 = Center City Walk<br>
            3 = Walk Access<br>
            4 = Commuter Rail<br>
            5 = Light Rail<br>
            6 = Regional BRT (Yellow)<br>
            7 = Regional BRT (Red)<br>
            8 = Limited Express<br>
            9 = Express<br>
            10 = Local
        </td>
    </tr>
    <tr>
        <td>TO</td>
        <td>
            To mode code:<br>
            1 = Transfer<br>
            2 = Center City Walk<br>
            3 = Walk Access<br>
            4 = Commuter Rail<br>
            5 = Light Rail<br>
            6 = Regional BRT (Yellow)<br>
            7 = Regional BRT (Red)<br>
            8 = Limited Express<br>
            9 = Express<br>
            10 = Local
        </td>
    </tr>
    <tr>
        <td>STOP</td>
        <td>?</td>
    </tr>
    <tr>
        <td>PROHIBITIO</td>
        <td>
            Prohibit transfer:<br>
            0 = No<br>
            1 = Yes
        </td>
    </tr>
    <tr>
        <td>XFER_PENAL</td>
        <td>Transfer Penalty</td>
    </tr>
    <tr>
        <td>FARE</td>
        <td>Fare</td>
    </tr>
    <tr>
        <td>WAIT_TIME</td>
        <td>Wait time</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_transfer_between_routes"></a>
### Transit Timed Transfers Between COASTER and Feeder Buses
### `TIMEXFER_XX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>FROM_LINE</td>
        <td>From Route Number</td>
    </tr>
    <tr>
        <td>TO_LINE</td>
        <td>To Route Number</td>
    </tr>
    <tr>
        <td>WAIT_TIME</td>
        <td>Wait time in minutes</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_fares"></a>
### Transit Fares
### `FARESMTX`

Transit fares between TAP pairs

<table>
    <tr>
        <th>Table Name</th>
    </tr>
    <tr>
        <td>Coaster fare</td>
    </tr>
    <tr>
        <td>Lightrail fare</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="bike_net_link"></a>
### Bike Network Link Field List
### `SANDAG_BIKE_NET.DBF`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>ROADSEGID</td>
        <td>Road Segment ID</td>
    </tr>
    <tr>
        <td>RD20FULL</td>
        <td>Road/Street Name</td>
    </tr>
    <tr>
        <td>A</td>
        <td>Foreign key of first node</td>
    </tr>
    <tr>
        <td>B</td>
        <td>Foreign key of second node</td>
    </tr>
    <tr>
        <td>A_LEVEL</td>
        <td>Level of first node</td>
    </tr>
    <tr>
        <td>B_LEVEL</td>
        <td>Level of second node</td>
    </tr>
    <tr>
        <td>Distance</td>
        <td>Arc length of link (ft)</td>
    </tr>
    <tr>
        <td>AB_Gain</td>
        <td>Cumulative non-negative increase in elevation from A to B nodes (ft)</td>
    </tr>
    <tr>
        <td>BA_Gain</td>
        <td>Cumulative non-negative increase in elevation from B to A nodes (ft)</td>
    </tr>
    <tr>
        <td>ABBikeClas</td>
        <td>
            Type of Bike Classification in AB direction where:<br>
            1 = Multi-Use Path<br>
            2 = Bike Lane<br>
            3 = Bike Route
        </td>
    </tr>
    <tr>
        <td>BABikeClas</td>
        <td>
            Type of Bike Classification in BA direction where:<br>
            1 = Multi-Use Path<br>
            2 = Bike Lane<br>
            3 = Bike Route
        </td>
    </tr>
    <tr>
        <td>AB_Lanes</td>
        <td>Number of Lanes in AB direction</td>
    </tr>
    <tr>
        <td>BA_Lanes</td>
        <td>Number of Lanes in BA direction</td>
    </tr>
    <tr>
        <td>Func_Class</td>
        <td>
            Type of Road Functional Class where:<br>
            1 = Freeway to Freeway Ramp<br>
            2 = Light (2-lane) Collector Street<br>
            3 = Rural Collector Road<br>
            4 = Major Road/4-lane Major Road<br>
            5 = Rural Light Collector/Local Road<br>
            6 = Prime Arterial<br>
            7 = Private Street<br>
            8 = Recreational Parkway<br>
            9 = Rural Mountain Road<br>
            A = Alley<br>
            B = Class I Bicycle Path<br>
            C = Collector/4-lane Collector Street<br>
            D = Two-lane Major Street<br>
            E = Expressway<br>
            F = Freeway<br>
            L = Local Street/Cul-de-sac<br>
            M = Military Street within Base<br>
            P = Paper Street<br>
            Q = Undocumented<br>
            R = Freeway/Expressway On/Off Ramp<br>
            S = Six-lane Major Street<br>
            T = Transitway<br>
            U = Unpaved Road<br>
            W = Pedestrian Way/Bikeway<br>
        </td>
    </tr>
    <tr>
        <td>Bike2Sep</td>
        <td>
            Separated Bike Lane Flag where:<br>
            0 = No<br>
            1 = Yes
        </td>
    </tr>
    <tr>
        <td>Bike3Blvd</td>
        <td>
            Bike Boulevard Lane Flag where:<br>
            0 = No<br>
            1 = Yes
        </td>
    </tr>
    <tr>
        <td>SPEED</td>
        <td>Road Speed</td>
    </tr>
    <tr>
        <td>A_Elev</td>
        <td>A Node Elevation</td>
    </tr>
    <tr>
        <td>B_Elev</td>
        <td>B Node Elevation</td>
    </tr>
    <tr>
        <td>ProjectID</td>
        <td>Project ID in the regional bike network</td>
    </tr>
    <tr>
        <td>Year</td>
        <td>Year built/opened to the public</td>
    </tr>
    <tr>
        <td>Scenicldx</td>
        <td>Scenic index represents the closeness to the ocean and parks</td>
    </tr>
    <tr>
        <td>Path</td>
        <td>Null</td>
    </tr>
    <tr>
        <td>Shape_Leng</td>
        <td>length of the link (ft) </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="bike_net_node"></a>
### Bike Network Node Field List
### `SANDAG_BIKE_NODE.DBF`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>NodeLev_ID</td>
        <td>Node Unique Identifier</td>
    </tr>
    <tr>
        <td>MGRA</td>
        <td>MGRA ID for Centroids</td>
    </tr>
    <tr>
        <td>TAZ</td>
        <td>TAZ ID for Centroids</td>
    </tr>
    <tr>
        <td>TAP</td>
        <td>TAP ID</td>
    </tr>
    <tr>
        <td>XCOORD</td>
        <td>X Coordinate of Node in NAD 1983 State Plane California Region VI FIPS: 0406 (ft)</td>
    </tr>
    <tr>
        <td>YCOORD</td>
        <td>Y Coordinate of Node in NAD 1983 State Plane California Region VI FIPS: 0406(ft)</td>
    </tr>
    <tr>
        <td>ZCOORD</td>
        <td>Elevation (ft)</td>
    </tr>
    <tr>
        <td>Signal</td>
        <td>
            Traffic Signal Presence where:<br>
            0 = Absence<br>
            1 = Presence
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_access_taps_am"></a>
### Transit Drive Access TAPs for AM Period
### `ACCESSAM.CSV`

The file is organized into two sections for each TAZ. The first section is a TAZ and the number of TAPs with PNR lots that are auto accessible from the TAZ. The second section is the TAP, travel time (min) \*100 and distance (mile) \*100.

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>TAZ</td>
        <td>TAZ</td>
    </tr>
    <tr>
        <td>TAP</td>
        <td>Transit access point</td>
    </tr>
    <tr>
        <td>Time</td>
        <td>Minutes in hundreds</td>
    </tr>
    <tr>
        <td>Distance</td>
        <td>Miles in hundreds</td>
    </tr>
    <tr>
        <td>Mode</td>
        <td>
            4 = Commuter Rail<br>
            5 = LRT<br>
            6 = Freeway Rapid<br>
            7 = Arterial Rapid<br>
            8 = Premium Express<br>
            9 = Express<br>
            10 = Local
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_tap_ptype"></a>
### Transit TAP PTYPE
### `TAP.PTYPE`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>TAP</td>
        <td>Transit access point</td>
    </tr>
    <tr>
        <td>Lot_id</td>
        <td>Parking lot id</td>
    </tr>
    <tr>
        <td>ptype</td>
        <td>
            Parking type:<br>
            1 = formal parking<br>
            2 = other parking<br>
            3 = other light rail trolley parking<br>
            4 or 5 = non-formal parking area based on the on-board survey
        </td>
    </tr>
    <tr>
        <td>TAZ</td>
        <td>TAZ where the P&R lot is located</td>
    </tr>
    <tr>
        <td>capacity</td>
        <td>Number of stalls in the parking lot </td>
    </tr>
    <tr>
        <td>distance</td>
        <td>Distance from lot to TAP (feet)</td>
    </tr>
    <tr>
        <td>mode</td>
        <td>Mode ID</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="zone_terminal_time"></a>
### Zone Terminal Time
### `ZONE.TERM`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Zone</td>
        <td>TAZ number</td>
    </tr>
    <tr>
        <td>Terminal time</td>
        <td>Terminal time (3, 4, 5, 7, 10 minutes)<td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="accessibilities"></a>
### Accessibilities
### `ACCESSIBILITIES.CSV`

<table>
    <tr>
        <th>Column Number(s)</th>
        <th>Column Name(s)</th>
        <th>Description</th>
        <th>Model Utilization</th>
        <th>Attraction Size Variable</th>
        <th>Travel Cost</th>
        <th>Dispersion Coefficient</th>
    </tr>
    <tr>
        <td>1</td>
        <td>NONMAN_AUTO</td>
        <td>Access to non-mandatory attractions by SOV in off-peak</td>
        <td>Car ownership</td>
        <td>Total weighted employment for all purposes </td>
        <td>Generalized SOV time including tolls</td>
        <td>-0.05</td>
    </tr>
    <tr>
        <td>2</td>
        <td>NONMAN_TRANSIT</td>
        <td>Access to non-mandatory attractions by transit in off peak</td>
        <td>Car ownership</td>
        <td>Total weighted employment for all purposes </td>
        <td>Generalized best path walk-to-transit time including fares </td>
        <td>-0.05</td>
    </tr>
    <tr>
        <td>3</td>
        <td>NONMAN_NONMOTOR</td>
        <td>Access to non-mandatory attractions by walk</td>
        <td>Car ownership</td>
        <td>Total weighted employment for all purposes </td>
        <td>SOV off-peak distance (set to 999 if >3)</td>
        <td>-1</td>
    </tr>
    <tr>
        <td>4-6</td>
        <td>NONMAN_SOV_0, NONMAN_SOV_1, NONMAN_SOV_2</td>
        <td>Access to non-mandatory attractions by all modes except HOV</td>
        <td>CDAP</td>
        <td>Total weighted employment for all purposes </td>
        <td>Off-peak mode choice logsums (SOV skims for ipersons) segmented by 3 car-availability groups </td>
        <td>1</td>
    </tr>
    <tr>
        <td>7-9</td>
        <td>NONMAN_HOV_0, NONMAN_HOV_1, NONMAN_HOV_2</td>
        <td>Access to non-mandatory attractions by all modes except SOV</td>
        <td>CDAP</td>
        <td>Total weighted employment for all purposes </td>
        <td>Off-peak mode choice logsums (HOV skims for interaction) segmented by 3 car-availability groups </td>
        <td>1</td>
    </tr>
    <tr>
        <td>10-12</td>
        <td>SHOP_HOV_0, SHOP_HOV_1, SHOP_HOV_2</td>
        <td>Access to shopping attractions by all modes except SOV </td>
        <td>Joint tour frequency</td>
        <td>Weighted employment for shopping</td>
        <td>Off-peak mode choice logsum (HOV skims) segmented by 3 HH adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>13-15</td>
        <td>MAINT_HOV_0, MAINT_HOV_1, MAINT_HOV_2</td>
        <td>Access to maintenance attractions by all modes except SOV</td>
        <td>Joint tour frequency</td>
        <td>Weighted employment for maintenance</td>
        <td>Off-peak mode choice logsum (HOV skims) segmented by 3 adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>16-18</td>
        <td>EAT_HOV_0, EAT_HOV_1, EAT_HOV_2</td>
        <td>Access to eating-out attractions by all modes except SOV</td>
        <td>Joint tour frequency</td>
        <td>Weighted employment for eating out</td>
        <td>Off-peak mode choice logsum (HOV skims) segmented by 3 adult HH car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>19-21</td>
        <td>VISIT_HOV_0, VISIT_HOV_1, VISIT_HOV_0</td>
        <td>Access to visiting attractions by all modes except SOV</td>
        <td>Joint tour frequency</td>
        <td>Total households</td>
        <td>Off-peak mode choice logsum (HOV skims) segmented by 3 adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>22-24</td>
        <td>DISCR_HOV_0, DISCR_HOV_1, DESCR</td>
        <td>Access to discretionary attractions by all modes except SOV</td>
        <td>Joint tour frequency</td>
        <td>Weighted employment for discretionary</td>
        <td>Off-peak mode choice logsum (HOV skims) segmented by 3 adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>25-27</td>
        <td>ESCORT_HOV_0, ESCORT_HOV_1, ESCORT_HOV_2</td>
        <td>Access to escorting attractions by all modes except SOV</td>
        <td>Allocated tour frequency</td>
        <td>Total households</td>
        <td>AM mode choice logsum (HOV skims) segmented by 3 adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>28-30</td>
        <td>SHOP_SOV_0, SHOP_SOV_1, SHOP_SOV_2</td>
        <td>Access to shopping attractions by all modes except HOV </td>
        <td>Allocated tour frequency</td>
        <td>Weighted employment for shopping</td>
        <td>Off-peak mode choice logsum (SOV skims) segmented by 3 adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>31-33</td>
        <td>MAINT_SOV_0, MAINT_SOV_1, MAINT_SOV_2</td>
        <td>Access to maintenance attractions by all modes except HOV</td>
        <td>Allocated tour frequency</td>
        <td>Weighted employment for maintenance</td>
        <td>Off-peak mode choice logsum (SOV skims) segmented by 3 adult car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>34-36</td>
        <td>EAT_SOV_0, EAT_SOV_1, EAT_SOV_2</td>
        <td>Access to eating-out attractions by all modes except HOV</td>
        <td>Individual tour frequency</td>
        <td>Weighted employment for eating out</td>
        <td>Off-peak mode choice logsum (SOV skims) segmented by 3 car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>36-39</td>
        <td>VISIT_SOV_0, VISIT_SOV_1, VISIT_SOV_2</td>
        <td>Access to visiting attractions by all modes except HOV</td>
        <td>Individual tour frequency</td>
        <td>Total households</td>
        <td>Off-peak mode choice logsum (SOV skims) segmented by 3 car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>40-41</td>
        <td>DISCR_SOV_0, DISCR_SOV_1, DISCR_SOV_2</td>
        <td>Access to discretionary attractions by all modes except HOV</td>
        <td>Individual tour frequency</td>
        <td>Weighted employment for discretionary</td>
        <td>Off-peak mode choice logsum (SOV skims) segmented by 3 car-availability groups</td>
        <td>1</td>
    </tr>
    <tr>
        <td>43-44</td>
        <td>ATWORK_SOV_0, ATWORK_SOV_2</td>
        <td>Access to at-work attractions by all modes except HOV</td>
        <td>Individual sub-tour frequency</td>
        <td>Weighted employment for at work</td>
        <td>Off-peak mode choice logsum (SOV skims) segmented by adult 2 car-availability groups (0 cars and cars equal or graeter than workers)</td>
        <td>1</td>
    </tr>
    <tr>
        <td>45</td>
        <td>TOTAL_EMP</td>
        <td>Access to all attractions by all modes of transport in the peak</td>
        <td>Work location, CDAP</td>
        <td>Total weighted employment for all purposes </td>
        <td>Peak mode choice logsums</td>
        <td>1</td>
    </tr>
    <tr>
        <td>46</td>
        <td>ATWORK_NM</td>
        <td>Access to at-work attractions by walk</td>
        <td>Individual sub-tour frequency</td>
        <td>Weighted employment for at work</td>
        <td>SOV off-peak distance (set to 999 if >3)</td>
        <td>1</td>
    </tr>
    <tr>
        <td>47</td>
        <td>ALL_HHS_TRANSIT</td>
        <td>Access to all households by all modes of transport in the peak</td>
        <td>Not currently used</td>
        <td>Total weighted households for all purposes </td>
        <td>Generalized best path walk-to-transit time including fares </td>
        <td>1</td>
    </tr>
    <tr>
        <td>48</td>
        <td>NONMAN_MAAS</td>
        <td>Access to non-mandatory attractions by MAAS in off-peak</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>49</td>
        <td>MGRA</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="bike_taz_logsum"></a>
### Bike TAZ Logsum
### `BIKETAZLOGSUM.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>i</td>
        <td>Origin TAZ</td>
    </tr>
    <tr>
        <td>j</td>
        <td>Destination TAZ</td>
    </tr>
    <tr>
        <td>Logsum</td>
        <td>Logsum - a measure of the closeness of the origin and the destination of the trip</td>
    </tr>
    <tr>
        <td>time</td>
        <td>Time (In minutes) </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="bike_mgra_logsum"></a>
### Bike MGRA Logsum
### `BIKEMGRALOGSUM.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>i</td>
        <td>Origin of MGRA</td>
    </tr>
    <tr>
        <td>j</td>
        <td>Destination of MGRA</td>
    </tr>
    <tr>
        <td>Logsum</td>
        <td>Logsum - a measure of the closeness of the origin and the destination of the trip</td>
    </tr>
    <tr>
        <td>time</td>
        <td>Time (in minutes) </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="walk_mgra_equiv"></a>
### Walk MGRA Equivalent Minutes
### `WALKMGRAEQUIVMINUTES.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>i</td>
        <td>Origin (MGRA)</td>
    </tr>
    <tr>
        <td>j</td>
        <td>Destination (MGRA)</td>
    </tr>
    <tr>
        <td>percieved</td>
        <td>Percieved time to walk</td>
    </tr>
    <tr>
        <td>actual</td>
        <td>Actual time to walk (minutes)</td>
    </tr>
    <tr>
        <td>gain</td>
        <td>Gain in elevation</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="walk_mgra_tap_equiv"></a>
### Walk MGRA TAP Equivalent Minutes
### `WALKMGRATAPEQUIVMINUTES.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>mgra</td>
        <td>Origin (MGRA)</td>
    </tr>
    <tr>
        <td>TAP</td>
        <td>Transit access point</td>
    </tr>
    <tr>
        <td>boardingPerceived</td>
        <td>Boarding TAP perceived time</td>
    </tr>
    <tr>
        <td>boardingActual</td>
        <td>Boarding TAP actual time</td>
    </tr>
    <tr>
        <td>alightingPerceived</td>
        <td>Alighting TAP perceived time</td>
    </tr>
    <tr>
        <td>alightingActual</td>
        <td>Alighting TAP actual time</td>
    </tr>
    <tr>
        <td>boardingGain</td>
        <td>Boarding gain in elevation</td>
    </tr>
    <tr>
        <td>alightingGain</td>
        <td>Alighting gain in elevation</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_trip_purpose"></a>
### Airport Trip Purpose Distribution
### `AIRPORT_PURPOSE.SAN.CSV AND AIRPORT_PURPOSE.CBX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Trip Purpose:<br>
            0 = Resident Business<br>
            1 = Resident Personal<br>
            2 = Visitor Business<br>
            3 = Visitor Personal<br>
            4 = External
        </td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of Trips in trip purpose</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_party_purpose"></a>
### Airport Party Size by Purpose Distribution
### `AIRPORT_PARTY.SAN.CSV AND AIRPORT_PARTY.CBX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Party</td>
        <td>Party size (0 through 5+)</td>
    </tr>
    <tr>
        <td>purp0_perc</td>
        <td>Distribution for Resident Business purpose</td>
    </tr>
    <tr>
        <td>purp1_perc</td>
        <td>Distribution for Resident Personal purpose</td>
    </tr>
    <tr>
        <td>purp2_perc</td>
        <td>Distribution for Visitor Business purpose</td>
    </tr>
    <tr>
        <td>purp3_perc</td>
        <td>Distribution for Visitor Personal purpose</td>
    </tr>
    <tr>
        <td>purp4_perc</td>
        <td>Distribution for External purpose</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_nights"></a>
### Airport Number of Nights by Purpose Distribution
### `AIRPORT_NIGHTS.SAN.CSV AND AIRPORT_NIGHTS.CBX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Nights</td>
        <td>Number of Nights stayed (0 through 14+)</td>
    </tr>
    <tr>
        <td>purp1_perc</td>
        <td>Distribution for Resident Personal purpose</td>
    </tr>
    <tr>
        <td>purp2_perc</td>
        <td>Distribution for Visitor Business purpose</td>
    </tr>
    <tr>
        <td>purp3_perc</td>
        <td>Distribution for Visitor Personal purpose</td>
    </tr>
    <tr>
        <td>purp4_perc</td>
        <td>Distribution for External purpose</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_income"></a>
### Airport Income by Purpose Distribution
### `AIRPORT_INCOME.SAN.CSV AND AIRPORT_INCOME.CBX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Income group</td>
        <td>
            Household income:<br>
            0 = Less than $25K<br>
            1 = $25K – $50K<br>
            2 = $50K – $75K<br>
            3 = $75K – $100K<br>
            4 = $100K – $125K<br>
            5 = $125K – $150K<br>
            6 = $150K – $200K<br>
            7 = $200K plus
        </td>
    </tr>
    <tr>
        <td>purp1_perc</td>
        <td>Distribution for Resident Personal purpose</td>
    </tr>
    <tr>
        <td>purp2_perc</td>
        <td>Distribution for Visitor Business purpose</td>
    </tr>
    <tr>
        <td>purp3_perc</td>
        <td>Distribution for Visitor Personal purpose</td>
    </tr>
    <tr>
        <td>purp4_perc</td>
        <td>Distribution for External purpose</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_departure"></a>
### Airport Departure Time by Purpose Distribution
### `AIRPORT_DEPARTURE.SAN.CSV` and `AIRPORT_DEPARTURE.CBX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Period</td>
        <td>
            Departure Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>purp1_perc</td>
        <td>Distribution for Resident Personal purpose</td>
    </tr>
    <tr>
        <td>purp2_perc</td>
        <td>Distribution for Visitor Business purpose</td>
    </tr>
    <tr>
        <td>purp3_perc</td>
        <td>Distribution for Visitor Personal purpose</td>
    </tr>
    <tr>
        <td>purp4_perc</td>
        <td>Distribution for External purpose</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_arrival"></a>
### Airport Arrival Time by Purpose Distribution
### `AIRPORT_ARRIVAL.SAN.CSV` and `AIRPORT_ARRIVAL.CBX.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Period</td>
        <td>
            Arrival Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>purp1_perc</td>
        <td>Distribution for Resident Personal purpose</td>
    </tr>
    <tr>
        <td>purp2_perc</td>
        <td>Distribution for Visitor Business purpose</td>
    </tr>
    <tr>
        <td>purp3_perc</td>
        <td>Distribution for Visitor Personal purpose</td>
    </tr>
    <tr>
        <td>purp4_perc</td>
        <td>Distribution for External purpose</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="commercial_veh_friction"></a>
### Commercial Vehicle Friction Factors Lookup Table
### `COMMVEHFF.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Time</td>
        <td>Travel time between TAZs in minutes</td>
    </tr>
    <tr>
        <td>FF</td>
        <td>Friction factors used in gravity model</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_purpose_no_sentri"></a>
### Cross Border Model Tour Purpose Distribution for Non-SENTRI Users
### `CROSSBORDER_TOURPURPOSE_NONSENTRI.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Tour Purpose:<br>
            0 = Work<br>
            1 = School<br>
            2 = Cargo<br>
            3 = Shop<br>
            4 = Visit<br>
            5 = Other
        </td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of Tours by tour purpose for non-sentri users</td>
    </tr>
</table>

<a id="cross_border_purpose_sentri"></a>
### Cross Border Model Tour Purpose Distribution for SENTRI Users
### `CROSSBORDER_TOURPURPOSE_SENTRI.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Tour Purpose:<br>
            0 = Work<br>
            1 = School<br>
            2 = Cargo<br>
            3 = Shop<br>
            4 = Visit<br>
            5 = Other
        </td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of Tours by tour purpose for sentri users</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_entry_return"></a>
### Cross Border Model Tour Entry and Return Distribution
### `CROSSBORDER_TOURENTRYANDRETURN.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Tour Purpose:<br>
            0 = Work<br>
            1 = School<br>
            2 = Cargo<br>
            3 = Shop<br>
            4 = Visit<br>
            5 = Other
        </td>
    </tr>
    <tr>
        <td>EntryPeriod</td>
        <td>
            Entry Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Return Period</td>
        <td>
            Return Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of tours in entry and return period time slots</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_supercolonia"></a>
### Cross Border Model Supercolonia
### `CROSSBORDER_SUPERCOLONIA.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Supercolonia_ID</td>
        <td>Super colonia ID</td>
    </tr>
    <tr>
        <td>Population</td>
        <td>Population of the super colonia</td>
    </tr>
    <tr>
        <td>Distance_poe0</td>
        <td>Distance from colonia to point of entry 0 (San Ysidro)</td>
    </tr>
    <tr>
        <td>Distance_poe1</td>
        <td>Distance from colonia to point of entry 1 (Otay Mesa)</td>
    </tr>
    <tr>
        <td>Distance_poe2</td>
        <td>Distance from colonia to point of entry 2 (Tecate)</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_wait_time"></a>
### Cross Border Model Point of Entry Wait Time
### `CROSSBORDER_POINTOFENTRYWAITTIME.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>poe</td>
        <td>
            Point of Entry number:<br>
            0 = San Ysidro<br>
            1 = Otay Mesa<br>
            2 = Tecate<br>
            3 = Otay Mesa East<br>
            4 = Jacumba
        </td>
    </tr>
    <tr>
        <td>StartHour</td>
        <td>Start Hour (1 through 12)</td>
    </tr>
    <tr>
        <td>EndHour</td>
        <td>End Hour (1 through 12)</td>
    </tr>
    <tr>
        <td>StartPeriod</td>
        <td>
            Start Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>EndPeriod</td>
        <td>
            End Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>StandardWait</td>
        <td>Standard wait time</td>
    </tr>
    <tr>
        <td>SENTRIWait</td>
        <td>SENTRI users wait time</td>
    </tr>
    <tr>
        <td>PedestrianWait</td>
        <td>Pedestrian wait time</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_stops"></a>
### Cross Border Model Stop Frequency
### `CROSSBORDER_STOPFREQUENCY.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Tour Purpose:<br>
            0 = Work<br>
            1 = School<br>
            2 = Cargo<br>
            3 = Shop<br>
            4 = Visit<br>
            5 = Other
        </td>
    </tr>
    <tr>
        <td>DurationLo</td>
        <td>Lower bound of tour duration (0, 4, or 8)</td>
    </tr>
    <tr>
        <td>DurationHi</td>
        <td>Upper bound of tour duration (4, 8, or 24)</td>
    </tr>
    <tr>
        <td>Outbound</td>
        <td>Number of stops on the outbound (0, 1, 2, 3+)</td>
    </tr>
    <tr>
        <td>Inbound</td>
        <td>Number of stops on the inbound (0, 1, 2, 3+)</td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of tours by purpose, duration, number of outbound/inbound stops</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_stop_purpose"></a>
### Cross Border Model Stop Purpose Distribution
### `CROSSBORDER_STOPPURPOSE.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>TourPurp</td>
        <td>
            Tour Purpose:<br>
            0 = Work<br>
            1 = School<br>
            2 = Cargo<br>
            3 = Shop<br>
            4 = Visit<br>
            5 = Other
        </td>
    </tr>
    <tr>
        <td>Inbound</td>
        <td>Boolean for whether stop is inbound (0=No, 1=Yes)</td>
    </tr>
    <tr>
        <td>StopNum</td>
        <td>Stop number on tour (1, 2, or 3)</td>
    </tr>
    <tr>
        <td>Multiple</td>
        <td>Boolean for whether there are multiple stops on tour (0=No, 1=Yes)</td>
    </tr>
    <tr>
        <td>StopPurp0</td>
        <td>Distribution of Work stops</td>
    </tr>
    <tr>
        <td>StopPurp1</td>
        <td>Distribution of School stops</td>
    </tr>
    <tr>
        <td>StopPurp2</td>
        <td>Distribution of Cargo stops</td>
    </tr>
    <tr>
        <td>StopPurp3</td>
        <td>Distribution of Shopping stops</td>
    </tr>
    <tr>
        <td>StopPurp4</td>
        <td>Distribution of Visiting stops</td>
    </tr>
    <tr>
        <td>StopPurp5</td>
        <td>Distribution of Other stops</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_out_stop"></a>
### Cross Border Model Outbound Stop Duration Distribution
### `CROSSBORDER_OUTBOUNDSTOPDURATION.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>RemainingLow</td>
        <td>
            Lower bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>RemainingHigh</td>
        <td>
            Upper bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Stop</td>
        <td>Stop number on tour (1, 2, or 3)</td>
    </tr>
    <tr>
        <td>0</td>
        <td>Probability that stop departure is in same period as last outbound trip</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Probability that stop departure is in last outbound trip period + 1</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Probability that stop departure is in last outbound trip period + 2</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Probability that stop departure is in last outbound trip period + 3</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Probability that stop departure is in last outbound trip period + 4</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Probability that stop departure is in last outbound trip period + 5</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Probability that stop departure is in last outbound trip period + 6</td>
    </tr>
    <tr>
        <td>7</td>
        <td>Probability that stop departure is in last outbound trip period + 7</td>
    </tr>
    <tr>
        <td>8</td>
        <td>Probability that stop departure is in last outbound trip period + 8</td>
    </tr>
    <tr>
        <td>9</td>
        <td>Probability that stop departure is in last outbound trip period + 9</td>
    </tr>
    <tr>
        <td>10</td>
        <td>Probability that stop departure is in last outbound trip period + 10</td>
    </tr>
    <tr>
        <td>11</td>
        <td>Probability that stop departure is in last outbound trip period + 11</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_in_stop"></a>
### Cross Border Model Inbound Stop Duration Distribution
### `CROSSBORDER_INBOUNDSTOPDURATION.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>RemainingLow</td>
        <td>
            Lower bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>RemainingHigh</td>
        <td>
            Upper bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Stop</td>
        <td>Stop number on tour (1, 2, or 3)</td>
    </tr>
    <tr>
        <td>0</td>
        <td>Probability that stop departure period is same as tour arrival period</td>
    </tr>
    <tr>
        <td>-1</td>
        <td>Probability that stop departure period is tour arrival period - 1</td>
    </tr>
    <tr>
        <td>-2</td>
        <td>Probability that stop departure period is tour arrival period – 2</td>
    </tr>
    <tr>
        <td>-3</td>
        <td>Probability that stop departure period is tour arrival period – 3</td>
    </tr>
    <tr>
        <td>-4</td>
        <td>Probability that stop departure period is tour arrival period – 4</td>
    </tr>
    <tr>
        <td>-5</td>
        <td>Probability that stop departure period is tour arrival period – 5</td>
    </tr>
    <tr>
        <td>-6</td>
        <td>Probability that stop departure period is tour arrival period – 6</td>
    </tr>
    <tr>
        <td>-7</td>
        <td>Probability that stop departure period is tour arrival period - 7</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="external_trip"></a>
### External Trip Table
### `EXTERNALEXTERNALTRIPSByYEAR.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>originTAZ</td>
        <td>External origin TAZ</td>
    </tr>
    <tr>
        <td>destinationTAZ</td>
        <td>External destination TAZ</td>
    </tr>
    <tr>
        <td>Trips</td>
        <td>Number of trips between external TAZs</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="external_internal"></a>
### External Internal Control Totals
### `EXTERNALINTERNALCONTROLTOTALSByYEAR.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Taz</td>
        <td>External TAZ station</td>
    </tr>
    <tr>
        <td>Work</td>
        <td>Number of work vehicle trips</td>
    </tr>
    <tr>
        <td>Nonwork</td>
        <td>Number of non-work vehicle trips</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="internal_external_tod"></a>
### Internal External Tours Time of Day Distribution
### `INTERNALEXTERNAL_TOURTOD.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Tour Purpose:<br>
            0 = All Purposes
        </td>
    </tr>
    <tr>
        <td>EntryPeriod</td>
        <td>
            Entry Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>ReturnPeriod</td>
        <td>
            Return Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of tours by entry and return periods</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="special_event"></a>
### Special Event Information Data
### `SPECIALEVENT_EVENTDATA.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>EventNumber</td>
        <td>Sequential number of Event</td>
    </tr>
    <tr>
        <td>MGRA</td>
        <td>MGRA event held in</td>
    </tr>
    <tr>
        <td>Attendance</td>
        <td>Attendance of event</td>
    </tr>
    <tr>
        <td>EventType</td>
        <td>Type of event (Sporting, concert, etc.)</td>
    </tr>
    <tr>
        <td>StartPeriod</td>
        <td>Start time period of event (one day = 48 time periods)</td>
    </tr>
    <tr>
        <td>EndPeriod</td>
        <td>End time period of event (one day = 48 time periods)</td>
    </tr>
    <tr>
        <td>ParkingCost</td>
        <td>Parking cost at event (in cents)</td>
    </tr>
    <tr>
        <td>ParkingTime</td>
        <td>Time to part at event (in hours)</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="special_event_party"></a>
### Special Event Party Size Distribution
### `SPECIALEVENT_PARTYSIZE.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Party Size</td>
        <td>Party size (1 through 8)</td>
    </tr>
    <tr>
        <td>Sporting</td>
        <td>Distribution of party size for sporting events</td>
    </tr>
    <tr>
        <td>Other</td>
        <td>Distribution of party size for all other events</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="special_event_income"></a>
### Special Events Model Income Distribution
### `SPECIALEVENT_INCOME.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Income</td>
        <td>
            Household Income category:<br>
            1 = <$30k<br>
            2 = $30-60k<br>
            3 = $60-100k<br>
            4 = $100-150k<br>
            5 = $150k+
        </td>
    </tr>
    <tr>
        <td>Sporting</td>
        <td>Distribution of income for sporting events</td>
    </tr>
    <tr>
        <td>Other</td>
        <td>Distribution of income for all other events</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_business"></a>
### Visitor Business Frequency Distribution
### `VISITOR_BUSINESSFREQUENCY.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>WorkTours</td>
        <td>Number of work tours (0, 1, 2+)</td>
    </tr>
    <tr>
        <td>RecreationTours</td>
        <td>Number of recreation tours (0, 1, 2+)</td>
    </tr>
    <tr>
        <td>DiningTours</td>
        <td>Number of dining tours (0, 1+)</td>
    </tr>
    <tr>
        <td>TotalTours</td>
        <td>Total number of tours</td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of tours by purpose frequency</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_personal"></a>
### Visitor Personal Frequency Distribution
### `VISITOR_PERSONALFREQUENCY.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>WorkTours</td>
        <td>Number of work tours (0, 1+)</td>
    </tr>
    <tr>
        <td>RecreationTours</td>
        <td>Number of recreation tours (0, 1, 2+)</td>
    </tr>
    <tr>
        <td>DiningTours</td>
        <td>Number of dining tours (0, 1, 2+)</td>
    </tr>
    <tr>
        <td>TotalTours</td>
        <td>Total number of tours</td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of tours by purpose frequency</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_party"></a>
### Visitor Party Size Distribution
### `VISITOR_PARTYSIZE.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Party Size</td>
        <td>Party Size (1 through 10+)</td>
    </tr>
    <tr>
        <td>Work</td>
        <td>Distribution of visitor work tours by party size</td>
    </tr>
    <tr>
        <td>Recreate</td>
        <td>Distribution of visitor recreation tours by party size</td>
    </tr>
    <tr>
        <td>Dining</td>
        <td>Distribution of visitor dining tours by party size</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_auto"></a>
### Visitor Auto Availability
### `VISITOR_AUTOAVAILABLE.CSV`
<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>autoAvailable</td>
        <td>Is auto available for visitor tour?</td>
    </tr>
    <tr>
        <td>Work</td>
        <td>Percentage of visitor work tours where auto is available</td>
    </tr>
    <tr>
        <td>recreate</td>
        <td>Percentage of visitor recreation tours where auto is available</td>
    </tr>
    <tr>
        <td>dining</td>
        <td>Percentage of visitor dining out tours where auto is available</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_income"></a>
### Visitor Income Distribution
### `VISITOR_INCOME.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Income</td>
        <td>
            Visitor income:<br>
            0 = < $30K<br>
            1 = $30K-$60K<br>
            2 = $60K-100K<br>
            3 = $100K-$150K<br>
            4 = $150K+
        </td>
    </tr>
    <tr>
        <td>Work</td>
        <td>Distribution of visitors work tours by income</td>
    </tr>
    <tr>
        <td>recreate</td>
        <td>Distribution of visitor recreation tours by income</td>
    </tr>
    <tr>
        <td>dining</td>
        <td>Distribution of visitor dining tours by income</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_tod"></a>
### Visitor Tour Time of Day Distribution
### `VISITOR_TOURTOD.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Visitor tour purpose:<br>
            0 = Work<br>
            1 = Recreation<br>
            2 = Dining Out
        </td>
    </tr>
    <tr>
        <td>EntryPeriod</td>
        <td>
            Entry Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>ReturnPeriod</td>
        <td>
            Return Period:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of visitor tours by time of day</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_stop"></a>
### Visitor Stop Frequency Distribution
### `VISITOR_STOPFREQUENCY.CSV`

<table>
    <tr>
        <td>Column Name</td>
        <td>Description</td>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Visitor tour purpose:<br>
            0 = Work<br>
            1 = Recreation<br>
            2 = Dining Out
        </td>
    </tr>
    <tr>
        <td>DurationLo</td>
        <td>Lower bound of tour duration</td>
    </tr>
    <tr>
        <td>DurationHi</td>
        <td>Upper bound of tour duration</td>
    </tr>
    <tr>
        <td>Outbound</td>
        <td>Number of stops on the outbound (0, 1+)</td>
    </tr>
    <tr>
        <td>Inbound</td>
        <td>Number of stops on the inbound (0, 1, 2, 3+)</td>
    </tr>
    <tr>
        <td>Percent</td>
        <td>Distribution of tours by purpose, duration, number of outbound/inbound stops</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_stop_purpose"></a>
### Visitor Stop Purpose Distribution
### `VISITOR_STOPPURPOSE.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Purpose</td>
        <td>
            Visitor tour purpose:<br>
            0 = Work<br>
            1 = Recreation<br>
            2 = Dining Out
        </td>
    </tr>
    <tr>
        <td>Inbound</td>
        <td>Boolean for whether stop is inbound (0=No, 1=Yes)</td>
    </tr>
    <tr>
        <td>StopNum</td>
        <td>Stop number on tour</td>
    </tr>
    <tr>
        <td>Multiple</td>
        <td>Boolean for whether there are multiple stops on tour (0=No, 1=Yes)</td>
    </tr>
    <tr>
        <td>StopPurp0</td>
        <td>Distribution of Work stops</td>
    </tr>
    <tr>
        <td>StopPurp1</td>
        <td>Distribution of School stops</td>
    </tr>
    <tr>
        <td>StopPurp2</td>
        <td>Distribution of Cargo stops</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_out_stop_dur"></a>
### Visitor Outbound Stop Duration Distribution
### `VISITOR_OUTBOUNDSTOPDURATION.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>RemainingLow</td>
        <td>
            Lower bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>RemainingHigh</td>
        <td>
            Upper bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Stop</td>
        <td>Stop number on tour (1, 2, or 3)</td>
    </tr>
    <tr>
        <td>0</td>
        <td>Probability that stop departure is in same period as last outbound trip</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Probability that stop departure is in last outbound trip period + 1</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Probability that stop departure is in last outbound trip period + 2</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Probability that stop departure is in last outbound trip period + 3</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Probability that stop departure is in last outbound trip period + 4</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Probability that stop departure is in last outbound trip period + 5</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Probability that stop departure is in last outbound trip period + 6</td>
    </tr>
    <tr>
        <td>7</td>
        <td>Probability that stop departure is in last outbound trip period + 7</td>
    </tr>
    <tr>
        <td>8</td>
        <td>Probability that stop departure is in last outbound trip period + 8</td>
    </tr>
    <tr>
        <td>9</td>
        <td>Probability that stop departure is in last outbound trip period + 9</td>
    </tr>
    <tr>
        <td>10</td>
        <td>Probability that stop departure is in last outbound trip period + 10</td>
    </tr>
    <tr>
        <td>11</td>
        <td>Probability that stop departure is in last outbound trip period + 11</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_in_stop_dur"></a>
### Visitor Inbound Stop Duration Distribution
### `VISITOR_INBOUNDSTOPDURATION.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>RemainingLow</td>
        <td>
            Lower bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>RemainingHigh</td>
        <td>
            Upper bound of remaining half hour periods after last scheduled trip:<br>
            1 = Before 5:00AM<br>
            2 = 5:00AM-5:30AM<br>
            3 through 39 is every half hour time slots<br>
            40 = After 12:00AM
        </td>
    </tr>
    <tr>
        <td>Stop</td>
        <td>Stop number on tour (1, 2, or 3)</td>
    </tr>
    <tr>
        <td>0</td>
        <td>Probability that stop departure period is same as tour arrival period</td>
    </tr>
    <tr>
        <td>-1</td>
        <td>Probability that stop departure period is tour arrival period - 1</td>
    </tr>
    <tr>
        <td>-2</td>
        <td>Probability that stop departure period is tour arrival period – 2</td>
    </tr>
    <tr>
        <td>-3</td>
        <td>Probability that stop departure period is tour arrival period – 3</td>
    </tr>
    <tr>
        <td>-4</td>
        <td>Probability that stop departure period is tour arrival period – 4</td>
    </tr>
    <tr>
        <td>-5</td>
        <td>Probability that stop departure period is tour arrival period – 5</td>
    </tr>
    <tr>
        <td>-6</td>
        <td>Probability that stop departure period is tour arrival period – 6</td>
    </tr>
    <tr>
        <td>-7</td>
        <td>Probability that stop departure period is tour arrival period - 7</td>
    </tr>
    <tr>
        <td>-8</td>
        <td>Probability that stop departure period is tour arrival period - 8</td>
    </tr>
    <tr>
        <td>-9</td>
        <td>Probability that stop departure period is tour arrival period - 9</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="truck_trip"></a>
### Truck Trip Rate Table
### `TRUCKTRIPRATES.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>RegionType</td>
        <td>Region (1 through 8)</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Households
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Households</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Ag/Min/Constr
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Agriculture, Mining, and Construction</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Retail
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Retail</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Government
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Government</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Manufacturing
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Manufacturing</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Transp/Utilities
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Transportation Utilities</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Wholesale
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Wholesale</td>
    </tr>
    <tr>
        <td>&lt;&lt;PA&gt;&gt;_&lt;&lt;Truck Type&gt;&gt;_Other
        </td>
        <td>Truck Productions/Attractions (P/A) for Truck type (L, M, or H) for Other</td>
    </tr>
    <tr>
        <td colspan="2">
            <i>
                Note: &lt;&lt;PA&gt;&gt;> TG = Truck Productions, TA = Truck Attractions, &lt;&lt;Truck Type&gt;&gt; L = Light Heavy Duty, M = Medium Heavy Duty, H = Heavy Heavy Duty
            </i>
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="truck_external_internal"></a>
### Truck Model Regional External to Internal Trips by Year
### `REGIONALEITRIPS<YEAR>.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>fromZone</td>
        <td>Zone trucks coming from</td>
    </tr>
    <tr>
        <td>EITrucks</td>
        <td>Number of External to Internal Truck Trips</td>
    </tr>
    <tr>
        <td colspan="2">
            <i>
                Note: &lt;year&gt; designates the year for data file
            </i>
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="truck_internal_external"></a>
### Truck Model Regional Internal to External Trips by Year
### `REGIONALIETRIPS<YEAR>.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>toZone</td>
        <td>Zone trucks going to</td>
    </tr>
    <tr>
        <td>IETrucks</td>
        <td>Number of Internal to External Truck Trips</td>
    </tr>
    <tr>
        <td colspan="2">
            <i>
                Note: &lt;year&gt; designates the year for data file
            </i>
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="truck_external_external"></a>
### Truck Model Regional External to External Trips by Year
### `REGIONALEETRIPS<YEAR>.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>fromZone</td>
        <td>Zone trucks coming from</td>
    </tr>
    <tr>
        <td>toZone</td>
        <td>Zone trucks going to</td>
    </tr>
    <tr>
        <td>EETrucks</td>
        <td>Number of External to External Truck Trips</td>
    </tr>
    <tr>
        <td colspan="2">
            <i>
                Note: &lt;year&gt; designates the year for data file
            </i>
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="special_generator"></a>
### Special Generator Data
### `SPECIALGENERATORS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
        <td>TAZ</td>
        <td>Zone</td>
    </tr>
    <tr>
        <td>Type</td>
        <td>Type of special generator (Military employees, Daily air mail tons, daily cruise ships)</td>
    </tr>
    <tr>
        <td>Y&lt;&lt;year&gt;&gt;</td>
        <td>
            Number of trips for &lt;&lt;year&gt;&gt;, year is between 2000 and 2050 <br>
            Year - columns correspond to the type
        </td>
    </tr>
    <tr>
        <td>trkProduction</td>
        <td>Rate </td>
    </tr>
    <tr>
        <td>trkAttraction</td>
        <td>Rate </td>
    </tr>
    <tr>
        <td>lhdShare</td>
        <td>Light heavy duty share truck trips</td>
    </tr>
    <tr>
        <td>mhdShare</td>
        <td>Medium heavy duty share truck trips</td>
    </tr>
    <tr>
        <td>hhdShare</td>
        <td>Heavy heavy duty share truck trips</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="temporary_transponder"></a>
### Temporary Static Transponder Model Input
### `TEMPORARYSTATICINPUT.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>TAZ</td>
        <td>TAZ ID</td>
    </tr>
    <tr>
        <td>AVGTTS</td>
        <td>Average travel time savings in minutes</td>
    </tr>
    <tr>
        <td>DIST</td>
        <td>Distance to facility in miles</td>
    </tr>
    <tr>
        <td>PCTDETOUR</td>
        <td></td>
    </tr>
</table>

<a href="#top">Go To Top</a>

<a id="mapping_luz_taz"></a>
### Mapping Table Between LUZ and TAZ
### `LUZTOTAZSERIES13.XLS`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>luz_id</td>
        <td>Land Use Zone ID</td>
    </tr>
    <tr>
        <td>taz</td>
        <td>Traffic Analysis Zone (TAZ), which is the representative TAZ of the LUZ where it is located for purpose to create the LUZ skim using the TAZ skims</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

### Transit Access Points
### `tapcov.dbf`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>AREA</td>
		<td></td>
	</tr>
	<tr>
		<td>PERIMETER</td>
		<td></td>
	</tr>
	<tr>
		<td>TAPCOV_</td>
		<td></td>
	</tr>
	<tr>
		<td>TAPCOV_ID</td>
		<td></td>
	</tr>
	<tr>
		<td>XNM1</td>
		<td>Program assigned cross street name.</td>
	</tr>
	<tr>
		<td>XNM2</td>
		<td>Program assigned cross street name.</td>
	</tr>
	<tr>
		<td>TEMP</td>
		<td>Temporary variable.</td>
	</tr>
	<tr>
		<td>X_COORD</td>
		<td>X coordinate in California State Plane coordinate system (in feet).</td>
	</tr>
	<tr>
		<td>Y_COORD</td>
		<td>Y coordinate in California State Plane coordinate system (in feet).</td>
	</tr>
	<tr>
		<td>Z_COORD</td>
		<td>Z coordinate - evalation (in feet).</td>
	</tr>
	<tr>
		<td>IUCNT</td>
		<td>Program assigned initial/upgrade control for plotting.</td>
	</tr>
	<tr>
		<td>SPHERE</td>
		<td>
			Jurisdiction sphere of influence, where:<br>
			100 = Carlsbad<br>
            200 = Chula Vista<br>
            300 = Coronado<br>
            400 = Del Mar<br>
            500 = El Cajon<br>
            600 = Encinitas<br>
            700 = Escondido<br>
            800 = Imperial Beach<br>
            900 = La Mesa<br>
            1000 = Lemon Grove<br>
            1100 = National City<br>
            1200 = Oceanside<br>
            1300 = Poway<br>
            1400-1499 = City of San Diego Planning Areas<br>
            1500 = San Marcos<br>
            1600 = Santee<br>
            1700 = Solona Beach<br>
            1800 = Vista<br>
            1900-1999 = County of San Diego Planning Areas
		</td>
	</tr>
	<tr>
		<td>HNODE</td>
		<td>Unique node number for Tranplan highway models.</td>
	</tr>
	<tr>
		<td>IYR</td>
		<td>Initial year that node first exists.</td>
	</tr>
	<tr>
		<td>IJUR</td>
		<td>
			Initial intersection control jurisdiction where:<br>
            1 = State facilities<br>
            2 = Congestion Management Plan (CMP)<br>
            3 = Regional Arterial System (RAS)<br>
            4 = Regionally Significant Arterials<br>
            5 = Local facilities
		</td>
	</tr>
	<tr>
		<td>ICNT</td>
		<td>
			Intersection control type where:<br>
            0 = No Control<br>
            1 = Traffic Control<br>
            2 = All-Way Stop Sign<br>
            3 = Two-Way Stop Sign<br>
            4 = Ramp Meter<br>
            5 = Ramp Meter with HOV lane meter<br>
            6 = Light Rail Crossing<br>
            7 = Toll Booth<br>
            8 = Prevent Control
		</td>
	</tr>
	<tr>
		<td>TAP</td>
		<td>
			Transit Access Point, where:<br>
			0 = Not a transit access point<br>
			1-2500 = Transit access point
		</td>
	</tr>
	<tr>
		<td>TNODE</td>
		<td>Unique node number for Tranplan transit models.</td>
	</tr>
	<tr>
		<td>FZONE4</td>
		<td>Fare zone for commuter rail.</td>
	</tr>
	<tr>
		<td>FZONE6</td>
		<td>Fare zone for limited bus.</td>
	</tr>
	<tr>
		<td>FZONE7</td>
		<td>Fare zone for express bus.</td>
	</tr>
	<tr>
		<td>ISTOP</td>
		<td>
			Initial stop type, where:<br>
            0,1 = No Stop<br>
            4 = Commuter Rail<br>
            5 = Light Rail<br>
            6 = Yellow Car BRT<br>
            7 = Red Car BRT<br>
            8 = Limited Express<br>
            9 = Express<br>
            10 = Local
		</td>
	</tr>
	<tr>
		<td>IPARK</td>
		<td>NO LONGER VALID</td>
	</tr>
	<tr>
		<td>ITT</td>
		<td>
			Initial timed-transfer conditions, where:<br>
            0 = Route not timed<br>
            1 = Routes timed<br>
            7 = San Ysidro Border
		</td>
	</tr>
	<tr>
		<td>USTOP</td>
		<td>Upgrade stope type.</td>
	</tr>
	<tr>
		<td>UPARK</td>
		<td>NO LONGER VALID.</td>
	</tr>
	<tr>
		<td>WVOL</td>
		<td>Walk Access On/Offs; not used in input.</td>
	</tr>
	<tr>
		<td>AVOL</td>
		<td>Auto Access On/Offs; not used in input.</td>
	</tr>
	<tr>
		<td>XVOL</td>
		<td>Transfer Access On/Offs; not used in input.</td>
	</tr>
	<tr>
		<td>TVOL</td>
		<td>Total Access On/Offs; not used in input.</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Transit Mode Parameters
### `MODE5TOD.dbf`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MODE_NAME</td>
		<td>
			Line haul mode name:<br>
            Transfer<br>
            Center City Walk<br>
            Walk Access<br>
            Commuter Rail<br>
            Light Rail<br>
            Regional BRT (Yellow)<br>
            Regional BRT (Red)<br>
            Limited Express<br>
            Express<br>
            Local
		</td>
	</tr>
	<tr>
		<td>MODE_ID</td>
		<td>
			Mode ID<br>
            1 = Transfer<br>
            2 = Center City Walk<br>
            3 = Walk Access<br>
            4 = Commuter Rail<br>
            5 = Light Rail<br>
            6 = Regional BRT (Yellow)<br>
            7 = Regional BRT (Red)<br>
            8 = Limited Express<br>
            9 = Express<br>
            10 = Local
		</td>
	</tr>
	<tr>
		<td>PREMODE</td>
		<td>
			Premium Transit mode?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>EXPBSMODE</td>
		<td>
			Express bus mode?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>LOCMODE</td>
		<td>
			Local bus mode?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
        <td>OP_TRNTIME</td>
        <td>
            Off peak transcad matrix used by mode:<br>
            *oploctime<br>
            *oppretime
        </td>
    </tr>
    <tr>
        <td>AM_TRNTIME</td>
        <td>
            AM peak transcad matrix used by mode:<br>
            *amloctime<br>
            *ampretime
        </td>
    </tr>
    <tr>
        <td>PM_TRNTIME</td>
        <td>
            PM peak transcad matrix used by mode:<br>
            *pmloctime<br>
            *pmpretime
        </td>
    </tr>
    <tr>
        <td>MODE_ACCES</td>
        <td>Mode of access (1)</td>
    </tr>
    <tr>
        <td>MODE_EGRES</td>
        <td>Mode of egress (1)</td>
    </tr>
    <tr>
        <td>WT_IVTPK</td>
        <td>Weight for peak in-vehicle time: 1, 1.5, or 1.8</td>
    </tr>
    <tr>
        <td>WT_FWTPK</td>
        <td>Weight for peak first wait time: 1, 1.5</td>
    </tr>
    <tr>
        <td>WT_XWTPK</td>
        <td>Weight for peak transfer wait time: 1, 3</td>
    </tr>
    <tr>
        <td>WT_FAREPK</td>
        <td>Weight for peak fare: 0.46, 0.60, 0.63, 0.67, 1</td>
    </tr>
    <tr>
        <td>WT_IVTOP</td>
        <td>Weight for off-peak in-vehicle time: 1, 1.5, or 1.6</td>
    </tr>
    <tr>
        <td>WT_FWTOP</td>
        <td>Weight for off-peak first wait time: 1, 1.5</td>
    </tr>
    <tr>
        <td>WT_XWTOP</td>
        <td>Weight for off-peak transfer wait time: 1, 3</td>
    </tr>
    <tr>
        <td>WT_FAREOP</td>
        <td>Weight for off-peak fare: 0.23, 0.51, 0.52, 0.54, 0.58, 1</td>
    </tr>
    <tr>
        <td>FARE</td>
        <td>Transit fare: $0, $1.25, $1.50, $2.50, $3.00, $3.50</td>
    </tr>
    <tr>
        <td>DWELLTIME</td>
        <td>Dwell time: 0, 0.3, 0.5</td>
    </tr>
    <tr>
        <td>FARETYPE</td>
        <td>
            Fare Type:<br>
            1 = Bus<br>
            2 = Rail
        </td>
    </tr>
    <tr>
        <td>FAREFIELD</td>
        <td>
            Fare Field:<br>
            coaster fare<br>
            lightrail fare
        </td>
    </tr>
    <tr>
        <td>CRMODE</td>
        <td>Boolean if Commuter rail available</td>
    </tr>
    <tr>
        <td>LRMODE</td>
        <td>Boolean if light rail available</td>
    </tr>
    <tr>
        <td>XFERPENTM</td>
        <td>Transfer Penalty time: 5 minutes</td>
    </tr>
    <tr>
        <td>WTXFERTM</td>
        <td>Transfer Wait time: 1 minute</td>
    </tr>
    <tr>
        <td>TRNTIME_EA</td>
        <td>Early AM transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_AM</td>
        <td>AM transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_MD</td>
        <td>Midday transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_PM</td>
        <td>PM transit time impedance</td>
    </tr>
    <tr>
        <td>TRNTIME_EV</td>
        <td>Evening transit time impedance</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

### Fares to Coaster
### `special_fares.txt`

```
boarding_cost:
   base: 
       - {line: "398104", cost: 3.63}
       - {line: "398204", cost: 3.63}
   stop_increment:
       - {line: "398104", stop: "SORRENTO VALLEY", cost: 0.46}
       - {line: "398204", stop: "SORRENTO VALLEY", cost: 0.46}
in_vehicle_cost: 
   - {line: "398104", from: "SOLANA BEACH", cost: 0.45}
   - {line: "398104", from: "SORRENTO VALLEY", cost: 0.45}
   - {line: "398204", from: "OLD TOWN",  cost: 0.45}
   - {line: "398204", from: "SORRENTO VALLEY", cost: 0.45}
day_pass: 4.54
regional_pass: 10.90
```

<a href="#top">Go To Top</a>

### Cross Border Model Tour Purpose Distribution
### `CROSSBORDER_TOURPURPOSE_CONTROL.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Purpose</td>
		<td>
			Cross border tour purpose, where:<br>
			0 = Work<br>
			1 = School<br>
			2 = Cargo<br>
			3 = Shop<br>
			4 = Visit<br>
			5 = Other
		</td>
	</tr>
	<tr>
		<td>Description</td>
		<td>Description of cross border tour purpose.</td>
	</tr>
	<tr>
		<td>0</td>
		<td></td>
	</tr>
	<tr>
		<td>1</td>
		<td></td>
	</tr>
	<tr>
		<td>2</td>
		<td></td>
	</tr>
	<tr>
		<td>3</td>
		<td></td>
	</tr>
	<tr>
		<td>4</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Zone Centroid Coordinates
### TAZCENTROIDS_CVM.CSV

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>taz</td>
		<td>TAZ ID for Centroids</td>
	</tr>
	<tr>
		<td>x_coord_spft</td>
		<td>X coordinate for centroid in state plane feet.</td>
	</tr>
	<tr>
		<td>y_coord_spft</td>
		<td>Y coordinate for centroid in state plane feet.</td>
	</tr>
	<tr>
		<td>x_coord_albers</td>
		<td>X coordinate for centroid in albers.</td>
	</tr>
	<tr>
		<td>y_coord_albers</td>
		<td>Y coordinate for centroid in albers.</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Commercial Vehicle Model Parameters
*Typical structure for Commercial Vehicle Model Parameters file*

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Model</td>
		<td></td>
	</tr>
	<tr>
		<td>Alternative</td>
		<td></td>
	</tr>
	<tr>
		<td>Matrix</td>
		<td></td>
	</tr>
	<tr>
		<td>Index1</td>
		<td></td>
	</tr>
	<tr>
		<td>Index2</td>
		<td></td>
	</tr>
	<tr>
		<td>Value</td>
		<td></td>
	</tr>
	<tr>
		<td>Comment</td>
		<td></td>
	</tr>
	<tr>
		<td>Comment2</td>
		<td></td>
	</tr>
	<tr>
		<td>Comment3</td>
		<td></td>
	</tr>
	<tr>
		<td>Comment4</td>
		<td></td>
	</tr>
	<tr>
		<td>Comment5</td>
		<td></td>
	</tr>
	<tr>
		<td>End</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Parameters by Scenario Years
### `PARAMETERSBYYEARS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>year</td>
		<td>Scenario build year</td>
	</tr>
	<tr>
		<td>aoc.fuel</td>
		<td>Auto operating fuel cost</td>
	</tr>
	<tr>
		<td>aoc.maintenance</td>
		<td>Auto operating maitenance cost</td>
	</tr>
	<tr>
		<td>airport.SAN.enplanements</td>
		<td>San Diego International Airport enplanements</td>
	</tr>
	<tr>
		<td>airport.SAN.connecting</td>
		<td>San Diego International Airport connecting passengers</td>
	</tr>
	<tr>
		<td>airport.SAN.airportMgra</td>
		<td>MGRA San Diego International Airport is located in</td>
	</tr>
	<tr>
		<td>airport.CBX.enplanements</td>
		<td>Cross Border Express Terminal (Tijuana International Airport) enplanements</td>
	</tr>
	<tr>
		<td>airport.CBX.connecting</td>
		<td>Cross Border Express Terminal (Tijuana International Airport) connecting passengers</td>
	</tr>
	<tr>
		<td>airport.CBX.airportMgra</td>
		<td>MGRA Cross Border Express Terminal is located in</td>
	</tr>
	<tr>
		<td>crossBorder.tours</td>
		<td>Number of cross border tours</td>
	</tr>
	<tr>
		<td>crossBorders.sentriShare</td>
		<td>Share of cross border tours that are SENTRI</td>
	</tr>
    <tr>
        <td>taxi.baseFare</td>
        <td>Initial taxi fare</td>
    </tr>
    <tr>
        <td>taxi.costPerMile</td>
        <td>Taxi cost per mile</td>
    </tr>
    <tr>
        <td>taxi.cosPerMinute</td>
        <td>Taxi cost per minute</td>
    </tr>
    <tr>
        <td>TNC.single.baseFare</td>
        <td>Initial TNC fare for single ride</td>
    </tr>
    <tr>
        <td>TNC.single.costPerMile</td>
        <td>TNC cost per mile for single ride</td>
    </tr>
    <tr>
        <td>TNC.single.costPerMinute</td>
        <td>TNC cost per minute for single ride</td>
    </tr>
    <tr>
        <td>TNC.single.costMinimum</td>
        <td>TNC minimum cost for single ride</td>
    </tr>
    <tr>
        <td>TNC.shared.baseFare</td>
        <td>Initial TNC fare for shared ride</td>
    </tr>
    <tr>
        <td>TNC.shared.costPerMile</td>
        <td>TNC cost per mile for shared ride</td>
    </tr>
    <tr>
        <td>TNC.shared.costPerMinute</td>
        <td>TNC cost per minute for shared ride</td>
    </tr>
    <tr>
        <td>TNC.shared.costMinimum</td>
        <td>TNC minimum cost for shared ride</td>
    </tr>
    <tr>
        <td>Mobility.AV.RemoteParkingCostPerHour</td>
        <td>Remote parking cost per hour for autonomous vehicles</td>
    </tr>
    <tr>
        <td>active.micromobility.variableCost</td>
        <td>Variable cost for micromobility</td>
    </tr>
    <tr>
        <td>active.micromobility.fixedCost</td>
        <td>Fixed cost for micromobility</td>
    </tr>
    <tr>
        <td>active.microtransit.fixedCost</td>
        <td>Fixed cost for microtransit</td>
    </tr>
    <tr>
        <td>Mobility.AV.Share</td>
        <td>The share of vehicles assumed to be autonomous vehicles in the vehicle fleet</td>
    </tr>
    <tr>
        <td>smartSignal.factor.LC</td>
        <td></td>
    </tr>
    <tr>
        <td>smartSignal.factor.MA</td>
        <td></td>
    </tr>
    <tr>
        <td>smartSignal.factor.PA</td>
        <td></td>
    </tr>
    <tr>
        <td>atdm.factor</td>
        <td></td>
    </tr>
</table>

<a href="#top">Go To Top</a>

### Files by Scenario Years
### `FILESBYYEARS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>year</td>
        <td>Scenario build year</td>
    </tr>
    <tr>
        <td>crossborder.dc.soa.alts.file</td>
        <td>Crossborder model destination choice alternatives file</td>
    </tr>
    <tr>
        <td>crossBorder.dc.uec.file</td>
        <td>Crossborder model destination choice UEC file</td>
    </tr>
    <tr>
        <td>uwsl.dc.uec.file</td>
        <td>Tour destination choice UEC file</td>
    </tr>
    <tr>
        <td>nmdc.uec.file</td>
        <td>Non-mandatory tour destination choice UEC file</td>
    </tr>
    <tr>
        <td>crossBorder.tour.mc.uec.file</td>
        <td>Crossborder model tour mode choice UEC file</td>
    </tr>
    <tr>
        <td>visualizer.reference.path</td>
        <td>Path to reference scenario for SANDAG ABM visualizer</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

### Arrival and Departure Distribution by Non-Mandatory Tour Purpose
### `NON_MAND_TOURS_ARRDEP_DISTBN.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Purpose</td>
		<td></td>
	</tr>
	<tr>
		<td>OutboundPeriod</td>
		<td></td>
	</tr>
	<tr>
		<td>ReturnPeriod</td>
		<td></td>
	</tr>
	<tr>
		<td>Percent</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Zonal Data for Commercial Vehicle Model
### `ZONAL PROPERTIES CVM.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
	<tr>
		<td>TAZ</td>
		<td>TAZ ID</td>
	</tr>
	<tr>
		<td>Pop</td>
		<td></td>
	</tr>
	<tr>
		<td>Income</td>
		<td></td>
	</tr>
	<tr>
		<td>Area_SqMi</td>
		<td></td>
	</tr>
	<tr>
		<td>x-meters</td>
		<td></td>
	</tr>
	<tr>
		<td>y-meters</td>
		<td></td>
	</tr>
	<tr>
		<td>EmpDens</td>
		<td></td>
	</tr>
	<tr>
		<td>PopDens</td>
		<td></td>
	</tr>
	<tr>
		<td>TotEmp</td>
		<td></td>
	</tr>
	<tr>
		<td>Military</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_IN</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_RE</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_SV</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_TH</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_WH</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_GO</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_LU_Type</td>
		<td></td>
	</tr>
	<tr>
		<td>SqrtArea</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_LU_Low</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_LU_Res</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_LU_Ret</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_LU_Ind</td>
		<td></td>
	</tr>
	<tr>
		<td>CVM_LU_Emp</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_LU_Lo</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_LU_Re</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_LU_RC</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_LU_In</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_LU_EN</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Tour Access Data for Commercial Vehicle Model
### `CVMTOURSACCESS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Taz</td>
        <td>TAZ ID</td>
    </tr>
    <tr>
        <td>Acc_HE</td>
        <td> </td>
    </tr>
    <tr>
        <td>Acc_HP</td>
        <td> </td>
    </tr>
    <tr>
        <td>Acc_LE</td>
        <td> </td>
    </tr>
    <tr>
        <td>Acc_LP</td>
        <td> </td>
    </tr>
    <tr>
        <td>Acc_ME</td>
        <td> </td>
    </tr>
    <tr>
        <td>Acc_MP</td>
        <td> </td>
    </tr>
    <tr>
        <td>EmpDensCap</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>FA_ToursEmp</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>GO_ToursEmp</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>IN_ToursEmp</td>
        <td> </td>
    </tr>
    <tr>
        <td>LnJobs30</td>
        <td> </td>
    </tr>
    <tr>
        <td>Over3K_GO</td>
        <td> </td>
    </tr>
    <tr>
        <td>Over3K_IN</td>
        <td> </td>
    </tr>
    <tr>
        <td>Over3K_RE</td>
        <td> </td>
    </tr>
    <tr>
        <td>Over3K_SV</td>
        <td> </td>
    </tr>
    <tr>
        <td>Over3K_TH</td>
        <td> </td>
    </tr>
    <tr>
        <td>Over3K_WH</td>
        <td> </td>
    </tr>
    <tr>
        <td>PctGO</td>
        <td> </td>
    </tr>
    <tr>
        <td>PctIN</td>
        <td> </td>
    </tr>
    <tr>
        <td>PctRE</td>
        <td> </td>
    </tr>
    <tr>
        <td>PctSV</td>
        <td> </td>
    </tr>
    <tr>
        <td>PctTH</td>
        <td> </td>
    </tr>
    <tr>
        <td>PctWH</td>
        <td> </td>
    </tr>
    <tr>
        <td>PopDensCap</td>
        <td> </td>
    </tr>
    <tr>
        <td>REZone</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>RE_ToursEmp</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>SV_ToursEmp</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>TH_ToursEmp</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_AM</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_MD</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_OE</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_OL</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_PM</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_Ship</td>
        <td> </td>
    </tr>
    <tr>
        <td>WH_ToursEmp</td>
        <td> </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

### TAPs at Mobility Hubs
### `MOBILITYHUBTAPS.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <td>Decription</td>
    </tr>
    <tr>
        <td>TAP</td>
        <td>TAP ID</td>
    </tr>
    <tr>
        <td>XNM1</td>
        <td></td>
    </tr>
    <tr>
        <td>XNM2</td>
        <td></td>
    </tr>
    <tr>
        <td>TNODE</td>
        <td></td>
    </tr>
    <tr>
        <td>ISTOP</td>
        <td></td>
    </tr>
    <tr>
        <td>FID_MoHubs</td>
        <td>Mobility Hub field ID</td>
    </tr>
    <tr>
        <td>MoHubName</td>
        <td>Mobility Hub name</td>
    </tr>
    <tr>
        <td>MoHubType</td>
        <td>
            Mobility Hub type:<br>
            Suburban<br>
            Coastal<br>
            Gateway<br>
            Major Employment Center<br>
            Urban
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

### MGRAs at Mobility Hubs
### `MOBILITYHUBMGRA.CSV`

<table>
    <tr>
        <th>Column Name</th>
        <td>Decription</td>
    </tr>
    <tr>
        <td>MGRA</td>
        <td>MGRA ID</td>
    </tr>
    <tr>
        <td>MoHubName</td>
        <td>Mobility Hub name</td>
    </tr>
    <tr>
        <td>MoHubType</td>
        <td>
            Mobility Hub type:<br>
            Suburban<br>
            Coastal<br>
            Gateway<br>
            Major Employment Center<br>
            Urban
        </td>
    </tr>
</table>

<a href="#top">Go To Top</a>

[Next Section: Output Files](output-files)