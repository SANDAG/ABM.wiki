The table below contains brief descriptions of the input files required to execute the SANDAG travel model. See the [Input Files Data Dictionary](input-files-data-dictionary) appendix for more details on all variables in each input file.

<table>
    <tr>
        <th>File Name</th>
        <th>Purpose</th>
        <th>File Type</th>
        <th>Category</th>
        <th>Prepared By</th>
        <th>Vary Across Scenarios</th>
    </tr>
    <tr>
        <td><code>mgra13_based_input####.csv</code></td>
        <td>Land use forecast of the size and structure of the region’s economy and corresponding demographic forecast</td>
        <td>CSV</td>
        <td>Land Use</td>
        <td>Land Use Modelers, Transportation Modelers, and GIS</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>activity_code_indcen_acs.csv</code></td>
        <td>PECAS activity code categories mapping to Census industry codes; This is used for military occupation mapping.</td>
        <td>CSV</td>
        <td>Land Use</td>
        <td>Land Use Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>pecas_occ_occsoc_acs.csv</code></td>
    	<td>PECAS activity code categories mapping to Census industry codes</td>
    	<td>CSV</td>
    	<td>Land Use</td>
    	<td>Lande Use Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>externalZones.xls</code></td>
        <td>List of external LUZs</td>
        <td>Excel File</td>
        <td>Land Use</td>
        <td>Land Use Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>households.csv</code></td>
        <td>Synthetic households</td>
        <td>CSV</td>
        <td>PopSyn Data</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>persons.csv</code></td>
        <td>Synthetic persons</td>
        <td>CSV</td>
        <td>PopSyn Data</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>hwycov.e00</code></td>
        <td>Highway network from GIS</td>
        <td>ESRI input exchange</td>
        <td>Network: Highway</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>turns.csv</code></td>
        <td>Highway network turns file</td>
        <td>CSV</td>
        <td>Network: Highway</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>LINKTYPETURNS.dbf</code></td>
        <td>Highway network link type turns table</td>
        <td>DBF</td>
        <td>Network: Highway</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>LINKTYPETURNSCST.DBF</code></td>
    	<td></td>
    	<td>DBF</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
        <td><code>vehicle_class_toll_factors.csv</code></td>
        <td>Relative toll values by six vehicle classes by Facility name. 
            Used to identify "free for HOV" type managed lane facilties.</td>
        <td>CSV</td>
        <td>Network: Highway</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>off_peak_toll_factors.csv</code></td>
        <td>Relative toll values for the three off-peak times-of-day (EA, MD, EV) by Facility name. 
            Multiplied together with the values from vehicle_class_toll_factors.csv to get the final toll.</td>
        <td>CSV</td>
        <td>Network: Highway</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>vehicle_class_availability.csv</code></td>
        <td>The availability / unavailability of six vehicle classes for five times-of-day by facility name.</td>
        <td>CSV</td>
        <td>Network: Highway</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>trcov.e00</code></td>
        <td>Transit link layer from GIS</td>
        <td>ESRI input exchange</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>trlink.csv</code></td>
        <td>Transit route with a list of links file</td>
        <td>CSV</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>trrt.csv</code></td>
        <td>Transit route attribute file</td>
        <td>CSV</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>trstop.csv</code></td>
        <td>Transit stop attribute file</td>
        <td>TCSV</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>MODE5TOD.dbf</code></td>
        <td>Transit mode parameters table</td>
        <td>DBF</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>modexfer.dbf</code></td>
        <td>Transit mode transfer prohibition table</td>
        <td>DBF</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>timexfer.csv</code></td>
        <td>Transit timed transfers between routes table</td>
        <td>CSV</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>special_fares.txt</code></td>
        <td>Fares to coaster</td>
        <td>Text File</td>
        <td>Network: Transit</td>
        <td>Transportation Modelers</td>
        <td>No</td>
    </tr>
    <tr>
        <td><code>SANDAG_Bike_Net.dbf</code></td>
        <td>Bike network links</td>
        <td>DBF</td>
        <td>Network: Bike Network</td>
        <td>GIS</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>SANDAG_Bike_Node.dbf</code></td>
        <td>Bike network nodes</td>
        <td>DBF</td>
        <td>Network: Bike Network</td>
        <td>GIS</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>accessam.csv</code></td>
        <td>Specifies TAPs within drive distance from TAZS for AM period.</td>
        <td>Space Delimited Text File</td>
        <td>Network: Auxiliary Data</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>tap.ptype</code></td>
        <td>TAP Parking type file</td>
        <td>Space Delimited Text File</td>
        <td>Network: Auxiliary Data</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
    	<td><code>zone.term</code></td>
    	<td>TAZ terminal times</td>
    	<td>Space Delimited Text File</td>
    	<td>Network: Auxiliary Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>zone.park</code></td>
    	<td></td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
        <td><code>accessibilities.csv</code><br> (<i>not saved in inputs, instead, produced at the beginning of a CT-RAMP model run</i>)</td>
        <td>Origin-based accessibilities</td>
        <td>CSV</td>
        <td>Intermediate file</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td><code>bikeTazLogsum.csv</code></td>
        <td>Bike TAZ logsum</td>
        <td>CSV</td>
        <td>Intermediate: Calculated Accessibilities Data</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>bikeMgraLogsum.csv</code></td>
        <td>Bike MGRA logsum</td>
        <td>CSV</td>
        <td>Intermediate: Calculated Accessibilities Data</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>walkMgraEquivMinutes.csv</code><br> (<i>not saved in inputs, instead, run at the beginning of a model run</i>)</td>
        <td>Walk, in minutes, between MGRAs</td>
        <td>CSV</td>
        <td>Intermediate: Calculated Accessibilities Data</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td><code>walkMgraTapEquivMinutes.csv</code><br> (<i>not saved in inputs, instead, run at the beginning of a model run</i>)</td>
        <td>Walk, in minutes, between MGRAs and TAPs</td>
        <td>CSV</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
    	<td><code>transponderModelAccessibilities.csv</code><br> (<i>not saved in inputs, instead, run at the beginning of a model run</i>)</td>
    	<td>Accessibility input file for transponder model</td>
    	<td>CSV</td>
    	<td>Intermediate: Calculated Accessibilities Data</td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
        <td><code>airport_purpose.csv</code></td>
        <td>Airport model tour purpose frequency table</td>
        <td>CSV</td>
        <td>Special Market: Airport Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>airport_party.csv</code></td>
        <td>Airport model party type frequency table</td>
        <td>CSV</td>
        <td>Special Market: Airport Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>airport_nights.csv</code></td>
        <td>Airport model trip duration frequency table</td>
        <td>CSV</td>
        <td>Special Market: Airport Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>airport_income.csv</code></td>
        <td>Airport model trip income distribution table</td>
        <td>CSV</td>
        <td>Special Market: Airport Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>airport_departure.csv</code></td>
        <td>Airport model time-of-day distribution for departing trips</td>
        <td>CSV</td>
        <td>Special Market: Airport Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>airport_arrival.csv</code></td>
        <td>Airport model time-of-day distribution for arriving trips</td>
        <td>CSV</td>
        <td>Special Market: Airport Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>AM.csv</code></td>
    	<td>Commercial vehicle model parameters file for AM period </td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>commVehFF.csv</code></td>
        <td>Commercial Vehicle Model friction factors</td>
        <td>CSV</td>
        <td>Commercial Vehicle Data</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>crossBorder_tourPurpose_control.csv</code></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_tourPurpose_nonSENTRI.csv</code></td>
        <td>Cross Border Model tour purpose distribution for Non-SENTRI tours</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_tourPurpose_SENTRI.csv</code></td>
        <td>Cross Border Model tour purpose distribution for SENTRI tours</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_tourEntryAndReturn.csv</code></td>
        <td>Cross Border Model tour entry and return time-of-day distribution</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_supercolonia.csv</code></td>
        <td>Cross Border Model distance from Colonias to border crossing locations</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_pointOfEntryWaitTime.csv</code></td>
        <td>Cross Border Model wait times at border crossing locations table</td>
        <td>CSV</td>
        <td>Special Market: Border Patrol</td>
        <td>GIS - Pat L vtsql</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_stopFrequency.csv</code></td>
        <td>Cross Border Model stop frequency data</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_stopPurpose.csv</code></td>
        <td>Cross Border Model stop purpose distribution</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_outboundStopDuration.csv</code></td>
        <td>Cross Border Model time-of-day offsets for outbound stops</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>crossBorder_inboundStopDuration.csv</code></td>
        <td>Cross Border Model time-of-day offsets for inbound stops</td>
        <td>CSV</td>
        <td>Special Market: Cross Border Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>externalExternalTrips.csv</code><br> (<i>raw inputs have these by year</i>)</td>
        <td>External origin-destination station trip matrix</td>
        <td>CSV</td>
        <td>Special Market: Derived from SCAG Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>externalInternalControlTotals.csv</code><br> (<i>raw inputs have these by year</i>)</td>
        <td>External Internal station control totals read by GISDK</td>
        <td>CSV</td>
        <td>Special Market: Derived from SCAG Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>internalExternal_tourTOD.csv</code></td>
        <td>Internal-External Model tour time-of-day frequency distribution</td>
        <td>CSV</td>
        <td>Special Market: Derived from SCAG Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>specialEvent_eventData.csv</code></td>
        <td>Special events model event data</td>
        <td>CSV</td>
        <td>Special Market: Special Event Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>specialEvent_partySize.csv</code></td>
        <td>Special events model party size frequency distribution</td>
        <td>CSV</td>
        <td>Special Market: Special Event Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>specialEvent_income.csv</code></td>
        <td>Special events model income distribution</td>
        <td>CSV</td>
        <td>Special Market: Special Event Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>specialGenerators.csv</code></td>
        <td></td>
        <td>CSV</td>
        <td></td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_businessFrequency.csv</code></td>
        <td>Visitor model tour frequency distribution for business travelers</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_personalFrequency.csv</code></td>
        <td>Visitor model tour frequency distribution for personal travelers</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_partySize.csv</code></td>
        <td>Visitor model party size distribution</td>
        <td>CSV</td>
        <td>Special Market: Visior Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_autoAvailable.csv</code></td>
        <td>Visitor model auto availability distribution</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_income.csv</code></td>
        <td>Visitor model income distribution</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_tourTOD.csv</code></td>
        <td>Visitor model tour time-of-day distribution</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_stopFrequency.csv</code></td>
        <td>Visitor model stop frequency distribution</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_stopPurpose.csv</code></td>
        <td>Visitor model stop purpose distribution</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_outboundStopDuration.csv</code></td>
        <td>Visitor model time-of-day offsets for outbound stops</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>visitor_inboundStopDuration.csv</code></td>
        <td>Visitor model time-of-day offsets for inbound stops</td>
        <td>CSV</td>
        <td>Special Market: Visitor Survey</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>TruckTripRates.csv</code></td>
        <td>Truck model data: Truck trip rates</td>
        <td>CSV</td>
        <td>Truck Inputs</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>regionalEItrips<year>.csv</code></td>
        <td>Truck model data: Truck external to internal data</td>
        <td>CSV</td>
        <td>Truck Inputs</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>regionalIEtrips<year>.csv</code></td>
        <td>Truck model data: Truck internal to external data</td>
        <td>CSV</td>
        <td>Truck Inuts</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>regionalEEtrips<year>.csv</code></td>
        <td>Truck model data: Truck external to external data</td>
        <td>CSV</td>
        <td>Truck Inputs</td>
        <td>Transportation Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><code>specialGenerators.csv</code></td>
        <td>Truck model data: Truck special generator data</td>
        <td>CSV</td>
        <td>Truck Inputs</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
        <td><code>luzToTazSeries13.xls</code></td>
        <td>Mapping between LUZ to TAZ</td>
        <td>Excel File</td>
        <td>GIS</td>
        <td>GIS</td>
        <td></td>
    </tr>
    <tr>
        <td><code>trip_XX.omx</code></td>
        <td>Warm start trip table; XX is the TOD (EA, AM, MD, PM, and EV)</td>
        <td>OMX</td>
        <td>Warm Start Trip Tables</td>
        <td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>CVMToursAccess.csv</code></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
    	<td><code>EmfacToSandagVehcode.csv</code></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
    	<td><code>Non_Mand_Tours_ArrDep_Distbn.csv</code></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
    	<td><code>parametersByYears.csv</code></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
    	<td><code>passes.csv</code></td>
    	<td></td>
    	<td>CSV</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
    <tr>
    	<td><code>tapcov.dbf</code></td>
    	<td></td>
    	<td>DBF</td>
    	<td>Network: Transit</td>
    	<td>Network Modelers</td>
        <td>Yes</td>
    </tr>
    <tr>
    	<td><code>tazcentroids_cvm.csv</code></td>
    	<td>Zone centroid coordinates in state plane feet and albers</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>FA.csv</code></td>
    	<td>Commercial vehicle model parameters file for fleet allocator (FA) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>GO.csv</code></td>
    	<td>Commercial vehicle model parameters file for government/ office (GO) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>IN.csv</code></td>
    	<td>Commercial vehicle model parameters file for industrial (IN) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>MD.csv</code></td>
    	<td>Commercial vehicle model parameters file for mid-day (MD) period</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>OE.csv</code></td>
    	<td>Commercial vehicle model parameters file for off-peak early (OE) period</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>OL.csv</code></td>
    	<td>Commercial vehicle model parameters file for off-peak late (OL) period</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>FA.csv</code></td>
    	<td>Commercial vehicle model parameters file for fleet allocator (FA) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>PM.csv</code></td>
    	<td>Commercial vehicle model parameters file for PM period</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>RE.csv</code></td>
    	<td>Commercial vehicle model parameters file for retail (RE) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modeler</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>SV.csv</code></td>
    	<td>Commercial vehicle model parameters file for service (SV) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>

    <tr>
    	<td><code>TH.csv</code></td>
    	<td>Commercial vehicle model parameters file transport and handling (TH) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>WH.csv</code></td>
    	<td>Commercial vehicle model parameters file wholesale (WH) industry</td>
    	<td>CSV</td>
    	<td>Commercial Vehicle Data</td>
    	<td>Transportation Modelers</td>
        <td></td>
    </tr>
    <tr>
    	<td><code>Zonal Properties CVM.csv</code><br> (<i>not saved in inputs, instead, run at the beginning of a model run</i>)</td>
    	<td>Zonal data for commercial vehicle model</td>
    	<td>CSV</td>
    	<td>Intermediate: Calculated zonal Data</td>
    	<td></td>
        <td>Yes</td>
    </tr>
    <tr>
    	<td><code>zone.park</code></td>
    	<td></td>
    	<td>TERM</td>
    	<td></td>
    	<td></td>
        <td></td>
    </tr>
</table>

<a href="#top">Go To Top</a>

[Next Section: Properties File](properties-file)