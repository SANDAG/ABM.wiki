The SANDAG AB model system is controlled by a properties file, [sandag_abm.properties](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/sandag_abm.properties) (see [System Design](system-design) for an overview of the model components). The table below identifies, describes, and provides an example for each of the variables expected to be in the properties file. After initially configuring the travel model (see [Setup and Configuration](setup-and-configuration) for details), only a handful of these properties will be modified for a typical scenario analysis. The primary use for many of the properties is to facilitate software execution when calibrating the travel model and/or to locate and fix software bugs. Comments preceded with a pound (#) sign are ignored by the Java software. 

When creating scenarios for different years, refer to the [Year Speciifc Properties](year-specific-properties) page for a complete list of model properties that vary across years. 

### Properties File Contents
* <a href="#cluster_properties">Cluster Properties</a>
* <a href="#run_properties">Run Properties: Model Component Switches</a>
* <a href="#logging_properties">Logging Properties</a>
* <a href="#path_properties">Path Properties</a>
* <a href="#scenario_properties">Scenario Properties</a>
* Emerging Mobility
    * <a href="#av_mobility">AV Mobility Scenario Parameters</a>
    * <a href="#taxi_tnc_cost">Taxi and TNC Cost and Wait Time Parameters</a>
    * <a href="#taxi_tnc_conv_factors">Taxi and TNC Vehicle Trip Conversion Factors</a>
    * <a href="#maas_routing">MAAS Routing Model Properties</a>
* <a href="#core_model">Core Model Run Properties: Control Steps Run in Core Model</a>
* <a href="#input_properties">Input Properties</a>
* <a href="#output_properties">Output Properties</a>
* <a href="#core_model_uec">Core Model UECs</a>
* <a href="#ie_model">IE Model Settings</a>
* <a href="#cross_border_model">Cross-Border Model Settings</a>
* <a href="#visitor_model">Visitor Model Settings</a>
* <a href="#san_airport_model">SAN Airport Model Settings</a>
* <a href="#cbx_airport_model">CBX Airport Model Settings</a>
* <a href="#truck_model">Truck Model Settings</a>
* <a href="#comm_veh">Commercial Vehicle Model Settings</a>
* <a href="#report_section">Report Section</a>
* <a href="#trip_table">Trip Table Settings</a>
* <a href="#active_transportation">Active Transportation Model Settings</a>
* <a href="#summit_settings">Summit Settings</a>
* <a href="#taps_creation">TAPs Creation Settings</a>
* <a href="#special_event">Special Event Model Settings</a>
* <a href="#military_adj">Military Adjustment Section</a>
* <a href="#transit_shed">Transit Shed Properties</a>
* <a href="#smart_signal">Smart Signal Properties</a>
* <a href="#atdm">ATDM Properties</a>
* <a href="#local_drive">Local Drive Run Settings</a>
* <a href="#visualizer">Visualizer Settings</a>

<table>
    <tr>
        <th>Purpose</th>
        <th>Expected Data Type</th>
        <th>Example Value</th>
        <th>Purpose</th>
    </tr>
    <tr>
    	<td>version</td>
    	<td>String</td>
    	<td></td>
    	<td>ABM version</td>
    </tr>
    <tr>
        <td colspan="4"><a id="cluster_properties"><b>Cluster Properties</b><br><i>Modify when changing cluster configuration or moving to new cluster</i> (properties for java processes) </a></td>
    </tr>
    <tr>
        <td>RunModel.MatrixServerAddress</td>
        <td>String</td>
        <td>172.16.34.30</td>
        <td>Matrix server address</td>
    </tr>
    <tr>
        <td>RunModel.MatrixServerPort</td>
        <td>Integer</td>
        <td>1191</td>
        <td>Matrix server port number</td>
    </tr>
    <tr>
        <td>RunModel.HouseholdServerAddress</td>
        <td>String</td>
        <td>172.16.34.30</td>
        <td>Household server address</td>
    </tr>
    <tr>
        <td>RunModel.HouseholdServerPort</td>
        <td>Integer</td>
        <td>1129</td>
        <td>Household server port number</td>
    </tr>
    <tr>
        <td colspan="4"><a id="run_properties"><b>Run Properties</b><br><i>Model Component Switches</i> (switches to turn on/off model steps)</p></td>
    </tr>
    <tr>
        <td>sample_rates</td>
        <td>String</td>
        <td>0.2, 0.5, 1.0</td>
        <td>CT-RAMP Sample rate</td>
    </tr>
    <tr>
        <td>convergence</td>
        <td>Float</td>
        <td>0.0005</td>
        <td>Highway assignment convergence criteria</td>
    </tr>
    <tr>
        <td>RunModel.useLocalDrive</td>
        <td>Boolean</td>
        <td>false</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.skipInitialization</td>
        <td>Boolean</td>
        <td>false</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.deleteAllMatrices</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.skip4Ds</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.skipCopyWarmupTripTables</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip copying warm start trip tables to output folder</td>
    </tr>
    <tr>
        <td>RunModel.skipCopyBikeLogsum</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip copying bike logsum </td>
    </tr>
    <tr>
        <td>RunModel.skipBikeLogsum </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip creating bike logsum </td>
    </tr>
    <tr>
        <td>RunModel.skipCopyWalkImpedance </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip copying walk impedance to output folder</td>
    </tr>
    <tr>
        <td>RunModel.skipWalkLogsum </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip creating walk logsum in output folder</td>
    </tr>
    <tr>
        <td>RunModel.skipBuildNetwork </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip building network</td>
    </tr>
    <tr>
        <td>RunModel.skipBuildTransitNetwork </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip building transit network</td>
    </tr>
    <tr>
        <td>RunModel.startFromIteration </td>
        <td>Integer</td>
        <td>1</td>
        <td>Iteration to start a model run from</td>
    </tr>
    <tr>
        <td>RunModel.skipHighwayAssignment </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip highway assignment</td>
    </tr>
    <tr>
        <td>RunModel.skipHighwaySkimming </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip highway skimming</td>
    </tr>
    <tr>
        <td>RunModel.skipTransitSkimming </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip transit skimming</td>
    </tr>
    <tr>
        <td>RunModel.skipCoreABM </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip ABM core model (CT-RAMP and internal-external model)</td>
    </tr>
    <tr>
        <td>RunModel.skipOtherSimulateModel </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip non-core simulated models (airport models cross-border modeland visitor model)</td>
    </tr>
    <tr>
        <td>RunModel.skipMAASModel</td>
        <td>Boolean</td>
        <td>true, true, true</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.skipSpecialEventModel </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip special event model</td>
    </tr>
    <tr>
        <td>RunModel.skipCTM </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip commercial travel model</td>
    </tr>
    <tr>
        <td>RunModel.skipEI </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip external-internal model</td>
    </tr>
    <tr>
        <td>RunModel.skipExternalExternal</td>
        <td>Boolean</td>
        <td>true, true, true</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.skipTruck </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip truck model</td>
    </tr>
    <tr>
        <td>RunModel.skipTripTableCreation </td>
        <td>Boolean</td>
        <td>false, false, false</td>
        <td>Skip creating trip tables</td>
    </tr>
    <tr>
        <td>RunModel.skipFinalHighwayAssignment</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip final highway assignment</td>
    </tr>
    <tr>
        <td>RunModel.skipFinalTransitAssignment</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip final transit assignment</td>
    </tr>
    <tr>
        <td>RunModel.collapseOnOffByRoute</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip collapsing transit on-off by route tables</td>
    </tr>
    <tr>
        <td>RunModel.skipFinalHighwaySkimming</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip final highway skimming</td>
    </tr>
    <tr>
        <td>RunModel.skipFinalTransitSkimming</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip final transit skimming</td>
    </tr>
    <tr>
        <td>RunModel.skipLUZSkimCreation </td>
        <td>Boolean</td>
        <td>true</td>
        <td>Skip creating land use skims</td>
    </tr>
    <tr>
        <td>RunModel.skipVisualizer</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.skipDataExport</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip data exporting</td>
    </tr>
    <tr>
        <td>RunModel.skipDataLoadRequest</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip data loading request</td>
    </tr>
    <tr>
        <td>RunModel.skipDeleteIntermediateFiles </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Skip deleting intermediate files</td>
    </tr>
    <tr>
        <td>RunModel.MatrixPrecision</td>
        <td>Float</td>
        <td>0.0005</td>
        <td>Matrix precision</td>
    </tr>
    <tr>
        <td>RunModel.minSpaceOnC</td>
        <td>Integer</td>
        <td>50</td>
        <td>Minimum space (MB) on C drive</td>
    </tr>
    <tr>
        <td colspan="4"><a id="logging_properties"><b>Logging Properties</b><br><i>Use for tracing households or agents through simulation</i></b></a></td>
    </tr>
    <tr>
        <td>Trace</td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or False whether to trace zones</td>
    </tr>
    <tr>
        <td>Trace.otaz </td>
        <td>Integer</td>
        <td>1638</td>
        <td>Specify which origin taz to trace</td>
    </tr>
    <tr>
        <td>Trace.dtaz </td>
        <td>Integer</td>
        <td>2447</td>
        <td>Specify which destination taz to trace</td>
    </tr>
    <tr>
        <td>Seek </td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or False whether to seek households</td>
    </tr>
    <tr>
        <td>Process.Debug.HHs.Only </td>
        <td>Boolean</td>
        <td>false</td>
        <td>True of False whether to debug households</td>
    </tr>
    <tr>
        <td>Debug.Trace.HouseholdIdList</td>
        <td>String</td>
        <td>566425</td>
        <td>Specify which household IDs to trace</td>
    </tr>
    <tr>
        <td>internalExternal.seek </td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or false to seek Internal External trip model</td>
    </tr>
    <tr>
        <td>internalExternal.trace </td>
        <td>Integer</td>
        <td>1</td>
        <td>Specify what zone to trace for internal external trip model</td>
    </tr>
    <tr>
        <td>crossBorder.seek </td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or False to seek Cross Border Model</td>
    </tr>
    <tr>
        <td>crossBorder.trace </td>
        <td>Integer</td>
        <td>12</td>
        <td>Specify what zone to trace for Cross Border model</td>
    </tr>
    <tr>
        <td>visitor.seek </td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or False to seek Visitor Model</td>
    </tr>
    <tr>
        <td>visitor.trace </td>
        <td>Integer</td>
        <td>742</td>
        <td>Specify what zone to trace for Visitor model</td>
    </tr>
    <tr>
        <td>specialEvent.seek</td>
        <td>Boolean</td>
        <td>false</td>
        <td>True of false to see special event model</td>
    </tr>
    <tr>
        <td>specialEvent.trace</td>
        <td>Integer</td>
        <td>5855</td>
        <td>Specify what zone to trace for special event model</td>
    </tr>
    <tr>
        <td>tripTable.trace</td>
        <td>Integer</td>
        <td>4384</td>
        <td>Trace trip table creation by TAZ (to/from). This only applies to SD resident model.</td>
    </tr>
    <tr>
        <td>RunModel.LogResults </td>
        <td>Boolean</td>
        <td>true</td>
        <td>Log results into a text file</td>
    </tr>
    <tr>
        <td colspan="4"><a id="path_properties"><b>Path Properties</b><br><i>Modify as needed when copy release to a local run folder</i></b></a></td>
    </tr>
    <tr>
        <td>Project.Directory</td>
        <td>String</td>
        <td>%project.folder%/</td>
        <td>Project.Directory</td>
    </tr>
    <tr>
        <td>generic.path </td>
        <td>String</td>
        <td>%project.folder%/input/</td>
        <td>Inputs folder</td>
    </tr>
    <tr>
        <td>scenario.path </td>
        <td>String</td>
        <td>%project.folder%/</td>
        <td>scenario folder</td>
    </tr>
    <tr>
        <td>skims.path </td>
        <td>String</td>
        <td>%project.folder%/output/</td>
        <td>outputs folder</td>
    </tr>
    <tr>
        <td>uec.path </td>
        <td>String</td>
        <td>%project.folder%/uec/</td>
        <td>UEC folder</td>
    </tr>
    <tr>
        <td>report.path</td>
        <td>String</td>
        <td>%project.folder%/report/</td>
        <td>Report folder</td>
    </tr>
    <tr>
        <td>Visitor.run.concurrent</td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or false to run visitor model concurrently</td>
    </tr>
    <tr>
        <td>Visitor.concurrent.parallelism</td>
        <td>Integer</td>
        <td>5</td>
        <td>Number of threads for visitor model</td>
    </tr>
    <tr>
        <td colspan="4"><a id="scenario_properties"><b>Scenario Properties</b><br><i>Modify when running new scenario, if necessary</i></a></td>
    </tr>
    <tr>
        <td>mgra.socec.file </td>
        <td>String</td>
        <td>input/mgra13_based_input${year}.csv</td>
        <td>location of mgra land use file</td>
    </tr>
    <tr>
        <td>scenarioYear</td>
        <td>String</td>
        <td>${year}</td>
        <td>Scenario year</td>
    </tr>
    <tr>
        <td>aoc.fuel </td>
        <td>String</td>
        <td>${aoc.fuel}</td>
        <td>Auto operating costs: Fuel cost</td>
    </tr>
    <tr>
        <td>aoc.maintenance </td>
        <td>String</td>
        <td>${aoc.maintenance}</td>
        <td>Auto operating costs: Maintenance cost</td>
    </tr>
    <tr>
        <td>crossBorder.run.concurrent</td>
        <td>Boolean</td>
        <td>True</td>
        <td>Cross border model is run using Java 7 Fork\Join Framework. </td>
    </tr>
    <tr>
        <td>crossBorder.concurrent.parallelism</td>
        <td>Integer</td>
        <td>8</td>
        <td>Parallelism controls number of simultaneous threads</td>
    </tr>
    <tr>
        <td>crossBorder.tours</td>
        <td>Integer</td>
        <td>${crossBorder.tours</td>
        <td>Number of tours</td>
    </tr>
    <tr>
        <td>crossBorder.sentriShare</td>
        <td>Float</td>
        <td>0.1826</td>
        <td>Share of tours that are SENTRI</td>
    </tr>
    <tr>
        <td>visitor.hotel.occupancyRate </td>
        <td>Float</td>
        <td>0.7</td>
        <td>specify Hotel occupancy rate</td>
    </tr>
    <tr>
        <td>visitor.household.occupancyRate </td>
        <td>Float</td>
        <td>0.018</td>
        <td>Specify household/residential occupancy rate</td>
    </tr>
    <tr>
        <td>visitor.hotel.businessPercent </td>
        <td>Float</td>
        <td>0.3</td>
        <td>Specify proportion of hotel visitors on business trip</td>
    </tr>
    <tr>
        <td>visitor.household.businessPercent </td>
        <td>Float</td>
        <td>0.04</td>
        <td>Specify proportion of household/residential visitors on business trip</td>
    </tr>
    <tr>
        <td>airport.SAN.enplanements </td>
        <td>Long Integer</td>
        <td>${airport.SAN.enplanements}</td>
        <td>Specify number of enplanements for SAN airport</td>
    </tr>
    <tr>
        <td>airport.SAN.connecting </td>
        <td>Long Integer</td>
        <td>${airport.SAN.connecting}</td>
        <td>Specify number of connecting flights (transfers) for SAN airport</td>
    </tr>
    <tr>
        <td>airport.SAN.annualizationFactor </td>
        <td>Integer</td>
        <td>365</td>
        <td>Specify annualization factor for SAN airport</td>
    </tr>
    <tr>
        <td>airport.SAN.averageSize </td>
        <td>Float</td>
        <td>1.7</td>
        <td>Specify travel average party size for SAN airport</td>
    </tr>
    <tr>
        <td>airport.SAN.airportMgra </td>
        <td>Integer</td>
        <td>${airport.SAN.airportMgra}</td>
        <td>Specify SAN Airport MGRA #</td>
    </tr>
    <tr>
        <td>Airport.CBX.enplanements </td>
        <td>Long Integer</td>
        <td>${airport.CBX .enplanements}</td>
        <td>Specify number of enplanements for CBX airport</td>
    </tr>
    <tr>
        <td>Airport.CBX.connecting </td>
        <td>Long Integer</td>
        <td>${airport.CBX .connecting}</td>
        <td>Specify number of connecting flights (transfers) for CBX airport</td>
    </tr>
    <tr>
        <td>airport.CBX.annualizationFactor </td>
        <td>Integer</td>
        <td>365</td>
        <td>Specify annualization factor for CBX airport</td>
    </tr>
    <tr>
        <td>airport.CBX.averageSize </td>
        <td>Float</td>
        <td>2.2</td>
        <td>Specify travel average party size for CBX airport</td>
    </tr>
    <tr>
        <td>airport.CBX.airportMgra </td>
        <td>Integer</td>
        <td>${airport.CBX .airportMgra}</td>
        <td>Specify CBX Airport MGRA #</td>
    </tr>
    <tr>
        <td>truck.FFyear </td>
        <td>Integer</td>
        <td>${year}</td>
        <td>Specify the year that the truck model is being run for</td>
    </tr>
    <tr>
        <td colspan="4"><a id="emerging_mobility"><b>Emerging Mobility Section</b><br><i>Modify when changing AV, TNC and Micromobility Assumptions</i></a></td>
    </tr>
    <tr>
        <td colspan="4"><a id="av_mobility"><b>AV Mobility Scenario Parameters</b></a></td>
    </tr>
    <tr>
        <td>Mobility.AV.Share</td>
        <td>Float</td>
        <td>0.0</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.ProbabilityBoost.AutosLTDrivers</td>
        <td>Float</td>
        <td>1.2</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.ProbabilityBoost.AutosGEDrivers</td>
        <td>Float</td>
        <td>1.1</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.IVTFactor</td>
        <td>Float</td>
        <td>0.75</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.ParkingCostFactor</td>
        <td>Float</td>
        <td>0.5</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.CostPerMileFactor</td>
        <td>Float</td>
        <td>0.7</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.TerminalTimeFactor</td>
        <td>Float</td>
        <td>0.65</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.MinimumAgeDriveAlone</td>
        <td>Integer</td>
        <td>13</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.TNC.shared.IVTFactor</td>
        <td>Float</td>
        <td>1.25</td>
        <td></td>
    </tr>
    <tr>
        <td>crossBorder.avShare</td>
        <td>Float</td>
        <td>0.0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="taxi_tnc_cost"><b>Taxi and TNC Cost and Wait Time Parameters</b></a></td>
    </tr>
    <tr>
        <td>taxi.baseFare</td>
        <td>Float</td>
        <td>2.2</td>
        <td></td>
    </tr>
    <tr>
        <td>taxi.costPerMile</td>
        <td>Float</td>
        <td>2.3</td>
        <td></td>
    </tr>
    <tr>
        <td>taxi.costPerMinute</td>
        <td>Float</td>
        <td>0.1</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.baseFare</td>
        <td>Float</td>
        <td>2.2</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.costPerMile</td>
        <td>Float</td>
        <td>1.33</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.costPerMinute</td>
        <td>Float</td>
        <td>0.24</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.costMinimum</td>
        <td>Float</td>
        <td>7.2</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.baseFare</td>
        <td>Float</td>
        <td>2.2</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.costPerMile</td>
        <td>Float</td>
        <td>0.44</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.costPerMinute</td>
        <td>Float</td>
        <td>0.08</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.costMinimum</td>
        <td>Float</td>
        <td>3.0</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.waitTime.mean</td>
        <td>Float</td>
        <td>10.3,8.5,8.4,6.3,4.7</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.waitTime.sd</td>
        <td>Float</td>
        <td>4.1,4.1,4.1,4.1,4.1</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.waitTime.mean</td>
        <td>Float</td>
        <td>15.0,15.0,11.0,8.0,7.0</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.waitTime.sd</td>
        <td>Float</td>
        <td>4.1,4.1,4.1,4.1,4.1</td>
        <td></td>
    </tr>
    <tr>
        <td>Taxi.waitTime.mean</td>
        <td>Float</td>
        <td>26.5,17.3,13.3,9.5,5.5</td>
        <td></td>
    </tr>
    <tr>
        <td>Taxi.waitTime.sd</td>
        <td>Float</td>
        <td>6.4,6.4,6.4,6.4,6.4</td>
        <td></td>
    </tr>
    <tr>
        <td>WaitTimeDistribution.EndPopEmpPerSqMi</td>
        <td>Integer</td>
        <td>500,2000,5000,15000,9999999999</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="taxi_tnc_conv_factors"><b>Taxi and TNC Vehicle Trip Conversion Factors</b></a></td>
    </tr>
    <tr>
        <td>Taxi.da.share</td>
        <td>Float</td>
        <td>0.0</td>
        <td></td>
    </tr>
    <tr>
        <td>Taxi.s2.share</td>
        <td>Float</td>
        <td>0.9</td>
        <td></td>
    </tr>
    <tr>
        <td>Taxi.s3.share</td>
        <td>Float</td>
        <td>0.1</td>
        <td></td>
    </tr>
    <tr>
        <td>Taxi.passengersPerVehicle</td>
        <td>Float</td>
        <td>1.1</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.da.share</td>
        <td>Float</td>
        <td>0.0</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.s2.share</td>
        <td>Float</td>
        <td>0.8</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.s3.share</td>
        <td>Float</td>
        <td>0.2</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.single.passengersPerVehicle</td>
        <td>Float</td>
        <td>1.2</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.da.share</td>
        <td>Float</td>
        <td>0.0</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.s2.share</td>
        <td>Float</td>
        <td>0.3</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.s3.share</td>
        <td>Float</td>
        <td>0.7</td>
        <td></td>
    </tr>
    <tr>
        <td>TNC.shared.passengersPerVehicle</td>
        <td>Float</td>
        <td>2.0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="maas_routing"><b>MAAS Routing Model Properties</b></a></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.maxDistanceForPickup</td>
        <td>Integer</td>
        <td>5</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.maxDiversionTimeForPickup</td>
        <td>Integer</td>
        <td>5</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.minutesPerSimulationPeriod</td>
        <td>Integer</td>
        <td>5</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.maxPassengers</td>
        <td>Integer</td>
        <td>6</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.maxWalkDistance</td>
        <td>Float</td>
        <td>0.15</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.vehicletrip.output.file</td>
        <td>String</td>
        <td>output/TNCTrips.csv</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.vehicletrip.output.matrix</td>
        <td>String</td>
        <td>output/TNCVehicleTrips</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.routeIntrazonal</td>
        <td>Boolean</td>
        <td>false</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.Modes</td>
        <td>Integer</td>
        <td>0,0,0,0,0,0,0,0,0,0,1,1,1,0</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.SharedEligible</td>
        <td>Integer</td>
        <td>0,0,0,0,0,0,0,0,0,0,0,0,1,0</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.maxDistanceBeforeRefuel</td>
        <td>Integer</td>
        <td>300</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.RoutingModel.timeRequiredForRefuel</td>
        <td>Integer</td>
        <td>15</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocationModel.vehicletrip.output.file</td>
        <td>String</td>
        <td>output/householdAVTrips.csv</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocationModel.vehicletrip.output.matrix</td>
        <td>String</td>
        <td>output/emptyAVTrips</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocation.uec.file</td>
        <td>String</td>
        <td>AutonomousVehicleAllocationChoice.xls</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocation.data.page</td>
        <td>Integer</td>
        <td>0</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocation.vehiclechoice.model.page</td>
        <td>Integer</td>
        <td>1</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocation.parkingchoice.model.page</td>
        <td>Integer</td>
        <td>2</td>
        <td></td>
    </tr>
    <tr>
        <td>Maas.AVAllocation.triputility.model.page</td>
        <td>Integer</td>
        <td>3</td>
        <td></td>
    </tr>
    <tr>
        <td>Mobility.AV.RemoteParkingCostPerHour</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="core_model"><b>Core Model Run Properties</b><br><i>Control Steps Run in Core Model</i></a></td>
    </tr>
    <tr>
        <td>Model.Random.Seed </td>
        <td>Integer</td>
        <td>1</td>
        <td>Starting value for model random seed number (added to household IDs to create unique random number for each household)</td>
    </tr>
    <tr>
        <td>RunModel.Clear.MatrixMgr.At.Start</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Clear matrix manager at the start of run</td>
    </tr>
    <tr>
        <td>acc.read.input.file</td>
        <td>Boolean</td>
        <td>false</td>
        <td></td>
    </tr>
    <tr>
        <td>UsualWorkLocationChoice.ShadowPrice.Input.File </td>
        <td>String</td>
        <td>input/ ${workShadowPricing.iteration}</td>
        <td>File Name Work Location shadow price</td>
    </tr>
    <tr>
        <td>UsualSchoolLocationChoice.ShadowPrice.Input.File </td>
        <td>String</td>
        <td>input/ ${schoolShadowPricing.iteration}</td>
        <td>File Name School Location shadow price</td>
    </tr>
    <tr>
        <td>uwsl.ShadowPricing.Work.MaximumIterations </td>
        <td>Integer</td>
        <td>1</td>
        <td>maximum number of iterations for work shadow price</td>
    </tr>
    <tr>
        <td>uwsl.ShadowPricing.School.MaximumIterations </td>
        <td>Integer</td>
        <td>1</td>
        <td>maximum number of iterations for school shadow price</td>
    </tr>
    <tr>
        <td>uwsl.ShadowPricing.OutputFile </td>
        <td>String</td>
        <td>output/ShadowPricingOutput.csv</td>
        <td>output file name for shadow price</td>
    </tr>
    <tr>
        <td>uwsl.run.workLocChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component</td>
    </tr>
    <tr>
        <td>uwsl.run.schoolLocChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component</td>
    </tr>
    <tr>
        <td>uwsl.write.results </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True of False whether to write out usual work and school location results</td>
    </tr>
    <tr>
        <td>uwsl.use.new.soa </td>
        <td>Boolean</td>
        <td>false</td>
        <td>true or false whether to use new soa for the work/school DC model</td>
    </tr>
    <tr>
        <td>nmdc.use.new.soa </td>
        <td>Boolean</td>
        <td>false</td>
        <td>true or false whether to use new soa for the non-mandatory DC models</td>
    </tr>
    <tr>
        <td>slc.use.new.soa </td>
        <td>Boolean</td>
        <td>false</td>
        <td>true or false whether to use new soa for the stop location choice models</td>
    </tr>
    <tr>
        <td>distributedTimeCoefficients</td>
        <td>Boolean</td>
        <td>True</td>
        <td>True or false whether to use distributed time coefficients</td>
    </tr>
    <tr>
        <td>timeDistribution.mean.work</td>
        <td>Float</td>
        <td>1.0</td>
        <td>Mean of time distribution for work purpose</td>
    </tr>
    <tr>
        <td>timeDistribution.standardDeviation.work</td>
        <td>Float</td>
        <td>0.7</td>
        <td>Standard deviation of time distribution for work purpose</td>
    </tr>
    <tr>
        <td>timeDistribution.mean.nonWork</td>
        <td>Float</td>
        <td>1.0</td>
        <td>Mean of time distribution for non-work purpose</td>
    </tr>
    <tr>
        <td>timeDistribution.standardDeviation.nonWork</td>
        <td>Float</td>
        <td>0.6</td>
        <td>Standard deviation of time distribution for non-work purpose</td>
    </tr>
    <tr>
        <td>timeDistribution.randomSeed</td>
        <td>Integer</td>
        <td>2301832</td>
        <td>Random seed</td>
    </tr>
    <tr>
        <td>valueOfTime.threshold.low</td>
        <td>Float</td>
        <td>8.81</td>
        <td>Lower threshold of value of time ($/hr) for skimming assignment modes choice and trip tables</td>
    </tr>
    <tr>
        <td>valueOfTime.threshold.med</td>
        <td>Float</td>
        <td>18.00</td>
        <td>Medium threshold of value of time ($/hr) for skimming assignment modes choice and trip tables</td>
    </tr>
    <tr>
        <td>TourModeChoice.Save.UtilsAndProbs </td>
        <td>Boolean</td>
        <td>true</td>
        <td>Save utilities and probabilities in tour mode choice output files</td>
    </tr>
    <tr>
        <td>distributed.task.packet.size </td>
        <td>Integer</td>
        <td>200</td>
        <td>Distributed task packet size</td>
    </tr>
    <tr>
        <td>RunModel.RestartWithHhServer </td>
        <td>String</td>
        <td>none</td>
        <td>model can be restarted with certain files already generated. Values include 'none' (run whole model), 'uwsl', 'ao', 'stf'</td>
    </tr>
    <tr>
        <td>RunModel.PreAutoOwnership </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.UsualWorkAndSchoolLocationChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.AutoOwnership </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.TransponderChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component– not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.FreeParking </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component– not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.CoordinatedDailyActivityPattern </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component– not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.IndividualMandatoryTourFrequency </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component– not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.MandatoryTourModeChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component– not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.MandatoryTourDepartureTimeAndDuration </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component– not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.SchoolEscortModel</td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or false whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.JointTourFrequency </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.JointTourLocationChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.JointTourDepartureTimeAndDuration </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.JointTourModeChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.IndividualNonMandatoryTourFrequency </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.IndividualNonMandatoryTourLocationChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.IndividualNonMandatoryTourDepartureTimeAndDuration </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.IndividualNonMandatoryTourModeChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.AtWorkSubTourFrequency </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.AtWorkSubTourLocationChoice </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.AtWorkSubTourDepartureTimeAndDuration </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.AtWorkSubTourModeChoice</td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.StopFrequency</td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td>RunModel.StopLocation</td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False whether to run this model component – not functional yet</td>
    </tr>
    <tr>
        <td colspan="4"><a id="input_properties"><b>Input Properties</b></a></td>
    </tr>
    <tr>
        <td>PopulationSynthesizer.InputToCTRAMP.HouseholdFile </td>
        <td>String</td>
        <td>input/households.csv</td>
        <td>Location of popsyn households.csv file</td>
    </tr>
    <tr>
        <td>PopulationSynthesizer.InputToCTRAMP.PersonFile </td>
        <td>String</td>
        <td>input/persons.csv</td>
        <td>Location of popsyn persons.csv file</td>
    </tr>
    <tr>
        <td>PopulationSynthesizer.OccupCodes </td>
        <td>String</td>
        <td>input/pecas_occ_occsoc.csv</td>
        <td>Location of popsyn pecas_occ_occsoc.csv file</td>
    </tr>
    <tr>
        <td>PopulationSynthesizer.IndustryCodes </td>
        <td>String</td>
        <td>input/activity_code_indcen.csv</td>
        <td>Location of popsyn activity_code_indcen.csv file</td>
    </tr>
    <tr>
        <td>PopulationSynthesizer.MilitaryIndustryRange</td>
        <td></td>
        <td>9670, 9870</td>
        <td>Used to recode military occupation. This is necessary because military workers identify themselves as non-military occupations.</td>
    </tr>
    <tr>
        <td>mgra.wlkacc.taps.and.distance.file (not in the inputs)</td>
        <td>String</td>
        <td>input/mgra_tap_walk.prn</td>
        <td>Location of walk access and distance file</td>
    </tr>
    <tr>
        <td>taz.driveaccess.taps.file </td>
        <td>String</td>
        <td>input/accessam.csv</td>
        <td>Location of drive access file</td>
    </tr>
    <tr>
        <td>tap.ptype.file </td>
        <td>String</td>
        <td>input/tap.ptype</td>
        <td>Location of ptype file</td>
    </tr>
    <tr>
        <td>mgra.walkdistance.file (not in the inputs) </td>
        <td>String</td>
        <td>input/mgra_mgra_walk.prn</td>
        <td>Location of mgra walk distance file</td>
    </tr>
    <tr>
        <td>taz.parkingtype.file </td>
        <td>String</td>
        <td>input/zone.park</td>
        <td>Location of parking type file</td>
    </tr>
    <tr>
        <td>taz.terminal.time.file </td>
        <td>String</td>
        <td>input/zone.term</td>
        <td>Location of zonal terminal time file</td>
    </tr>
    <tr>
        <td>maz.tap.tapLines</td>
        <td>String</td>
        <td>Output/tapLines.csv</td>
        <td>Location of tap lines file</td>
    </tr>
    <tr>
        <td colspan="4"><a id="output_properties"><b>Output Properties</b></a></td>
    </tr>
    <tr>
        <td>Results.WriteDataToFiles</td>
        <td>Boolean</td>
        <td>true</td>
        <td>Write data to files</td>
    </tr>
    <tr>
        <td>Results.HouseholdDataFile </td>
        <td>String</td>
        <td>output/householdData.csv</td>
        <td>Output name of household data file</td>
    </tr>
    <tr>
        <td>Results.PersonDataFile </td>
        <td>String</td>
        <td>output/personData.csv</td>
        <td>Output name of person data file</td>
    </tr>
    <tr>
        <td>Results.IndivTourDataFile </td>
        <td>String</td>
        <td>output/indivTourData.csv</td>
        <td>Output name of individual tour data file</td>
    </tr>
    <tr>
        <td>Results.JointTourDataFile </td>
        <td>String</td>
        <td>output/jointTourData.csv</td>
        <td>Output name of joint tour data file</td>
    </tr>
    <tr>
        <td>Results.IndivTripDataFile </td>
        <td>String</td>
        <td>output/indivTripData.csv</td>
        <td>Output name of individual trip data file</td>
    </tr>
    <tr>
        <td>Results.JointTripDataFile </td>
        <td>String</td>
        <td>output/jointTripData.csv</td>
        <td>Output name of joint trip data file</td>
    </tr>
    <tr>
        <td>Results.WriteDataToDatabase </td>
        <td>Boolean</td>
        <td>false</td>
        <td>Write data to a database</td>
    </tr>
    <tr>
        <td>Results.HouseholdTable </td>
        <td>String</td>
        <td>household_data</td>
        <td>Output name of household data file in database</td>
    </tr>
    <tr>
        <td>Results.PersonTable </td>
        <td>String</td>
        <td>person_data</td>
        <td>Output name of person data file in database</td>
    </tr>
    <tr>
        <td>Results.IndivTourTable </td>
        <td>String</td>
        <td>indiv_tour_data</td>
        <td>Output name of individual tour data file in database</td>
    </tr>
    <tr>
        <td>Results.JointTourTable </td>
        <td>String</td>
        <td>joint_tour_data</td>
        <td>Output name of joint tour data file in database</td>
    </tr>
    <tr>
        <td>Results.IndivTripTable </td>
        <td>String</td>
        <td>indiv_trip_data</td>
        <td>Output name of individual trip data file in database</td>
    </tr>
    <tr>
        <td>Results.JointTripTable </td>
        <td>String</td>
        <td>joint_trip_data</td>
        <td>Output name of joint trip data file in database</td>
    </tr>
    <tr>
        <td>Results.AutoTripMatrix </td>
        <td>String</td>
        <td>output/autoTrips</td>
        <td>Output name of auto trip matrix</td>
    </tr>
    <tr>
        <td>Results.TranTripMatrix </td>
        <td>String</td>
        <td>output/tranTrips</td>
        <td>Output name of transit trip matrix</td>
    </tr>
    <tr>
        <td>Results.NMotTripMatrix </td>
        <td>String</td>
        <td>output/nmotTrips</td>
        <td>Output name of non-motorized trip matrix</td>
    </tr>
    <tr>
        <td>Results.OthrTripMatrix </td>
        <td>String</td>
        <td>output/othrTrips</td>
        <td>Output name of other modes trip matrix</td>
    </tr>
    <tr>
        <td>Results.PNRFile </td>
        <td>String</td>
        <td>output/PNRByTAP_Vehicles.csv</td>
        <td>Output name of PNR by TAP Vehicle Trip file</td>
    </tr>
    <tr>
        <td>Results.CBDFile </td>
        <td>String</td>
        <td>output/CBDByMGRA_Vehicles.csv</td>
        <td>Output name of CBD by MGRA Vehicle Trip file</td>
    </tr>
    <tr>
        <td>Results.MatrixType </td>
        <td>String</td>
        <td>OMX</td>
        <td>Matrix type for trip tables</td>
    </tr>
    <tr>
        <td>Results.segmentByTransponderOwnership</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td>Results.AutoOwnership</td>
        <td>String</td>
        <td>output/aoResults.csv</td>
        <td>Auto ownership output file name and location</td>
    </tr>
    <tr>
        <td>read.pre.ao.results</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Read in the old pre-auto ownership results file</td>
    </tr>
    <tr>
        <td>read.pre.ao.filename</td>
        <td>String</td>
        <td>output/aoResults_pre.csv</td>
        <td>Pre auto ownership output file name and location</td>
    </tr>
    <tr>
        <td>Results.UsualWorkAndSchoolLocationChoice</td>
        <td>String</td>
        <td>output/wsLocResults.csv</td>
        <td>Usual work and school location output file name and location</td>
    </tr>
    <tr>
        <td>read.uwsl.results</td>
        <td>Boolean</td>
        <td>false</td>
        <td>Read in the old uwsl results</td>
    </tr>
    <tr>
        <td>read.uwsl.filename</td>
        <td>String</td>
        <td>output/wsLocResults_1.csv</td>
        <td>Old uwsl result file name and location to read in</td>
    </tr>
    <tr>
        <td colspan="4"><a id="core_model_uec"><b>Core Model UECs</b></a></td>
    </tr>
    <tr>
        <td>acc.uec.file </td>
        <td>String</td>
        <td>%project.folder%/uec/Accessibilities.xls</td>
        <td>Accessibilities.xls location</td>
    </tr>
    <tr>
        <td>acc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Accessibilities data page</td>
    </tr>
    <tr>
        <td>acc.sov.offpeak.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Accessibilities SOV offpeak</td>
    </tr>
    <tr>
        <td>acc.sov.peak.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Accessibilities SOV peak</td>
    </tr>
    <tr>
        <td>acc.hov.offpeak.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Accessibilities HOV offpeak</td>
    </tr>
    <tr>
        <td>acc.hov.peak.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Accessibilities HOV peak</td>
    </tr>
    <tr>
        <td>acc.nonmotorized.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Accessibilities non-motorized</td>
    </tr>
    <tr>
        <td>acc.constants.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>Accessibilities constants</td>
    </tr>
    <tr>
        <td>acc.sizeTerm.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Accessibilities size terms</td>
    </tr>
    <tr>
        <td>acc.schoolSizeTerm.page </td>
        <td>Integer</td>
        <td>8</td>
        <td>Accessibilities school size terms</td>
    </tr>
    <tr>
        <td>acc.workerSizeTerm.page </td>
        <td>Integer</td>
        <td>9</td>
        <td>Accessibilities worker size terms</td>
    </tr>
    <tr>
        <td>acc.dcUtility.uec.file </td>
        <td>String</td>
        <td>%project.folder%/uec/Accessibilities_DC.xls</td>
        <td>Accessibilities_DC.xls location</td>
    </tr>
    <tr>
        <td>acc.dcUtility.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>DC Accessibilities data page</td>
    </tr>
    <tr>
        <td>acc.dcUtility.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>DC Accessibilities utility page</td>
    </tr>
    <tr>
        <td>acc.output.file </td>
        <td>String</td>
        <td>input/accessibilities.csv</td>
        <td>accessibilities.csv location</td>
    </tr>
    <tr>
        <td>lu.acc.dcUtility.uec.file </td>
        <td>String</td>
        <td>%project.folder%/uec/Accessibilities_LU_DC.xls</td>
        <td>Accessibilities_LU_DC.xls location</td>
    </tr>
    <tr>
        <td>lu.acc.dcUtility.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>LU DC Accessibilities data page</td>
    </tr>
    <tr>
        <td>lu.acc.dcUtility.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>LU DC Accessibilities utility page</td>
    </tr>
    <tr>
        <td>lu.accessibility.alts.file </td>
        <td>String</td>
        <td>Acc_LU_alts.csv</td>
        <td>LU Accessibilities alternatives</td>
    </tr>
    <tr>
        <td>lu.acc.output.file </td>
        <td>String</td>
        <td>output/luAccessibilities.csv</td>
        <td>luAccessibilities.csv location</td>
    </tr>
    <tr>
        <td>lu.acc.mc.logsums.output.file </td>
        <td>String</td>
        <td>output/luLogsums.csv</td>
        <td>luLogsums.csv location</td>
    </tr>
    <tr>
        <td>lu.acc.simple.averaging.method </td>
        <td>Boolean</td>
        <td>true</td>
        <td>"# set either or both averaging methods to be used to write LU accessibilities files and also requires command line parameter ""-luAcc true"" and acc.read.input.file = false"</td>
    </tr>
    <tr>
        <td>lu.acc.logit.averaging.method </td>
        <td>Boolean</td>
        <td>true</td>
        <td>"# set either or both averaging methods to be used to write LU accessibilities files and also requires command line parameter ""-luAcc true"" and acc.read.input.file = false"</td>
    </tr>
    <tr>
        <td>accessibility.alts.file </td>
        <td>String</td>
        <td>Acc_alts.csv</td>
        <td>Accessibilities alternatives</td>
    </tr>
    <tr>
        <td>acc.mandatory.uec.file </td>
        <td>String</td>
        <td>%project.folder%/uec/MandatoryAccess.xls</td>
        <td>MandatoryAccess.xls location</td>
    </tr>
    <tr>
        <td>acc.mandatory.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Mandatory Access data page</td>
    </tr>
    <tr>
        <td>acc.mandatory.auto.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Mandatory Access auto page</td>
    </tr>
    <tr>
        <td>acc.mandatory.autoLogsum.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Mandatory Access autoLogsum page</td>
    </tr>
    <tr>
        <td>acc.mandatory.bestWalkTransit.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Mandatory Access best Walk Transit page</td>
    </tr>
    <tr>
        <td>acc.mandatory.bestDriveTransit.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Mandatory Access best Drive Transit page</td>
    </tr>
    <tr>
        <td>acc.mandatory.transitLogsum.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Mandatory Access transit logsum page</td>
    </tr>
    <tr>
        <td>ao.uec.file </td>
        <td>String</td>
        <td>AutoOwnership.xls</td>
        <td>File name of auto ownership UEC</td>
    </tr>
    <tr>
        <td>ao.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Auto ownership UEC data page</td>
    </tr>
    <tr>
        <td>ao.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Auto ownership UEC utility page</td>
    </tr>
    <tr>
        <td>uwsl.dc.uec.file </td>
        <td>String</td>
        <td>TourDestinationChoice.xls</td>
        <td>File Name of Tour Destination Choice UEC</td>
    </tr>
    <tr>
        <td>uwsl.dc2.uec.file </td>
        <td>String</td>
        <td>TourDestinationChoice2.xls</td>
        <td>File Name of Tour Destination Choice 2 UEC</td>
    </tr>
    <tr>
        <td>uwsl.soa.uec.file </td>
        <td>String</td>
        <td>DestinationChoiceAlternativeSample.xls</td>
        <td>File Name of Destination Choice Alternative Sample UEC</td>
    </tr>
    <tr>
        <td>uwsl.soa.alts.file </td>
        <td>String</td>
        <td>DestinationChoiceAlternatives.csv</td>
        <td>File name of the alternatives (MGRAs) available to the destination choice models (part of the model design; this should not be changed)</td>
    </tr>
    <tr>
        <td>uwsl.work.soa.SampleSize </td>
        <td>Integer</td>
        <td>30</td>
        <td>Sample size of Work Destination Choice</td>
    </tr>
    <tr>
        <td>uwsl.school.soa.SampleSize </td>
        <td>Integer</td>
        <td>30</td>
        <td>Sample size of School Destination Choice</td>
    </tr>
    <tr>
        <td>work.soa.uec.file </td>
        <td>String</td>
        <td>TourDcSoaDistance.xls</td>
        <td>File Name of Tour Distance DC SOA UEC for Work Purpose includes TAZ Size in the expressions</td>
    </tr>
    <tr>
        <td>work.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>Work Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>work.soa.uec.model </td>
        <td>Integer</td>
        <td>1</td>
        <td>Work Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>univ.soa.uec.file </td>
        <td>String</td>
        <td>TourDcSoaDistanceNoSchoolSize.xls</td>
        <td>File Name of Tour Distance DC SOA UEC for School Purpose; school purposes do not include TAZ Size in the expressions so that the utilities can be stored as exponentiated distance utility matrices for university and then multiplied by the university segment size terms</td>
    </tr>
    <tr>
        <td>univ.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>University Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>univ.soa.uec.model </td>
        <td>Integer</td>
        <td>1</td>
        <td>University Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>hs.soa.uec.file </td>
        <td>String</td>
        <td>TourDcSoaDistanceNoSchoolSize.xls</td>
        <td>File Name of Tour Distance DC SOA UEC for School Purpose; school purposes do not include TAZ Size in the expressions so that the utilities can be stored as exponentiated distance utility matrices for high school and then multiplied by the high school segment size terms</td>
    </tr>
    <tr>
        <td>hs.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>High School Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>hs.soa.uec.model </td>
        <td>Integer</td>
        <td>2</td>
        <td>High School Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>gs.soa.uec.file </td>
        <td>String</td>
        <td>TourDcSoaDistanceNoSchoolSize.xls</td>
        <td>File Name of Tour Distance DC SOA UEC for School Purpose; school purposes do not include TAZ Size in the expressions so that the utilities can be stored as exponentiated distance utility matrices for grade school and then multiplied by the grade school segment size terms</td>
    </tr>
    <tr>
        <td>gs.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>Grade School Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>gs.soa.uec.model </td>
        <td>Integer</td>
        <td>3</td>
        <td>Grade School Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>ps.soa.uec.file </td>
        <td>String</td>
        <td>TourDcSoaDistanceNoSchoolSize.xls</td>
        <td>File Name of Tour Distance DC SOA UEC for School Purpose; school purposes do not include TAZ Size in the expressions so that the utilities can be stored as exponentiated distance utility matrices for preschool and then multiplied by the preschool segment size terms</td>
    </tr>
    <tr>
        <td>ps.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>Preschool Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>ps.soa.uec.model </td>
        <td>Integer</td>
        <td>4</td>
        <td>Preschool Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>tc.choice.avgtts.file </td>
        <td>String</td>
        <td>input/temporaryStaticInputs.csv</td>
        <td>File name of average travel times for transponder ownership</td>
    </tr>
    <tr>
        <td>tc.uec.file </td>
        <td>String</td>
        <td>TransponderOwnership.xls</td>
        <td>File name of transponder ownership UEC</td>
    </tr>
    <tr>
        <td>tc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Transponder ownership UEC data page</td>
    </tr>
    <tr>
        <td>tc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Transponder ownership UEC utility page</td>
    </tr>
    <tr>
        <td>tc.everyone.owns</td>
        <td>Integer</td>
        <td>0</td>
        <td></td>
    </tr>
    <tr>
        <td>fp.uec.file </td>
        <td>String</td>
        <td>ParkingProvision.xls</td>
        <td>File name of parking provision UEC</td>
    </tr>
    <tr>
        <td>fp.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Parking Provision UEC data page</td>
    </tr>
    <tr>
        <td>fp.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Parking Provision UEC utility page</td>
    </tr>
    <tr>
        <td>te.uec.file</td>
        <td>String</td>
        <td>Telecommute.xls</td>
        <td></td>
    </tr>
    <tr>
        <td>te.data.page</td>
        <td>Integer</td>
        <td>0</td>
        <td></td>
    </tr>
    <tr>
        <td>te.model.page</td>
        <td>Integer</td>
        <td>1</td>
        <td></td>
    </tr>
    <tr>
        <td>cdap.uec.file </td>
        <td>String</td>
        <td>CoordinatedDailyActivityPattern.xls</td>
        <td>File name of CDAP UEC</td>
    </tr>
    <tr>
        <td>cdap.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>CDAP UEC data page</td>
    </tr>
    <tr>
        <td>cdap.one.person.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>CDAP UEC utility for one person page</td>
    </tr>
    <tr>
        <td>cdap.two.person.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>CDAP UEC utility for 2 persons page</td>
    </tr>
    <tr>
        <td>cdap.three.person.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>CDAP UEC utility for 3 persons page</td>
    </tr>
    <tr>
        <td>cdap.all.person.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>CDAP UEC utility for All member interation page</td>
    </tr>
    <tr>
        <td>cdap.joint.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>CDAP UEC utility for joint tours page</td>
    </tr>
    <tr>
        <td>imtf.uec.file </td>
        <td>String</td>
        <td>MandatoryTourFrequency.xls</td>
        <td>File name of Mandatory tour frequency UEC</td>
    </tr>
    <tr>
        <td>imtf.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Mandatory tour frequency UEC data page</td>
    </tr>
    <tr>
        <td>imtf.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>mandatory tour frequency UEC utility page</td>
    </tr>
    <tr>
        <td>nonSchool.soa.uec.file </td>
        <td>String</td>
        <td>TourDcSoaDistance.xls</td>
        <td>File Name of Tour Distance DC SOA UEC for Non Work/School Purposes includes TAZ Size in the expressions</td>
    </tr>
    <tr>
        <td>escort.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>Escort Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>escort.soa.uec.model </td>
        <td>Integer</td>
        <td>2</td>
        <td>Escort Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>other.nonman.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>Other Non-mandatory Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>other.nonman.soa.uec.model </td>
        <td>Integer</td>
        <td>3</td>
        <td>Other Non-mandatory Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>atwork.soa.uec.data </td>
        <td>Integer</td>
        <td>0</td>
        <td>At-Work Sub-Tour Distance SOA UEC data page</td>
    </tr>
    <tr>
        <td>atwork.soa.uec.model </td>
        <td>Integer</td>
        <td>4</td>
        <td>At-Work Sub-Tour Distance SOA UEC utility page</td>
    </tr>
    <tr>
        <td>soa.taz.dist.alts.file </td>
        <td>String</td>
        <td>SoaTazDistAlts.csv</td>
        <td>File name of Sample of Alternatives of TAZs</td>
    </tr>
    <tr>
        <td>nmdc.dist.alts.file </td>
        <td>String</td>
        <td>NonMandatoryTlcAlternatives.csv</td>
        <td>File name of non-mandatory tour alternatives</td>
    </tr>
    <tr>
        <td>nmdc.soa.alts.file </td>
        <td>String</td>
        <td>DestinationChoiceAlternatives.csv</td>
        <td>File name of the alternatives (MGRAs) available to the destination choice models (part of the model design; this should not be changed)</td>
    </tr>
    <tr>
        <td>nmdc.soa.SampleSize </td>
        <td>Integer</td>
        <td>30</td>
        <td>Sample size of non-mandatory Destination choice</td>
    </tr>
    <tr>
        <td>nmdc.uec.file2 </td>
        <td>String</td>
        <td>TourDestinationChoice2.xls</td>
        <td>File Name of Tour Destination Choice 2 UEC</td>
    </tr>
    <tr>
        <td>nmdc.uec.file </td>
        <td>String</td>
        <td>TourDestinationChoice.xls</td>
        <td>File Name of Tour Destination Choice UEC</td>
    </tr>
    <tr>
        <td>nmdc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Non-mandatory Tour DC UEC data page</td>
    </tr>
    <tr>
        <td>nmdc.escort.model.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Escort Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.shop.model.page </td>
        <td>Integer</td>
        <td>8</td>
        <td>Shop Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.maint.model.page </td>
        <td>Integer</td>
        <td>9</td>
        <td>Maintenance Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.eat.model.page </td>
        <td>Integer</td>
        <td>10</td>
        <td>Eating Out Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.visit.model.page </td>
        <td>Integer</td>
        <td>11</td>
        <td>Visiting Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.discr.model.page </td>
        <td>Integer</td>
        <td>12</td>
        <td>Discretionary Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.atwork.model.page </td>
        <td>Integer</td>
        <td>13</td>
        <td>At-Work Sub-Tour Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.SampleTODPeriod</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td>nmdc.SampleTODPeriod.file</td>
        <td>String</td>
        <td>input/Non_Mand_Tours_ArrDep_Distbn.csv</td>
        <td></td>
    </tr>
    <tr>
        <td>nmdc.soa.uec.file </td>
        <td>String</td>
        <td>DestinationChoiceAlternativeSample.xls</td>
        <td>File Name of Destination Choice Alternative Sample UEC</td>
    </tr>
    <tr>
        <td>nmdc.soa.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Non-mandatory TOUR SOA UEC data page</td>
    </tr>
    <tr>
        <td>nmdc.soa.escort.model.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>Escort TOUR SOA UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.soa.shop.model.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Shop TOUR SOA UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.soa.maint.model.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Maintenance TOUR SOA UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.soa.eat.model.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Eating Out TOUR SOA UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.soa.visit.model.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Visiting TOUR SOA UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.soa.discr.model.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Discretionary TOUR SOA UEC utility page</td>
    </tr>
    <tr>
        <td>nmdc.soa.atwork.model.page </td>
        <td>Integer</td>
        <td>8</td>
        <td>At-Work Sub-Tour SOA UEC utility page</td>
    </tr>
    <tr>
        <td>school.escort.uec.filename</td>
        <td>String</td>
        <td>SchoolEscorting.xls</td>
        <td>File name of school escorting UEC</td>
    </tr>
    <tr>
        <td>school.escort.alts.file</td>
        <td>String</td>
        <td>SchoolEscortingAlts.csv</td>
        <td>File name of school escorting alternatives</td>
    </tr>
    <tr>
        <td>school.escort.data.sheet</td>
        <td>Integer</td>
        <td>0</td>
        <td>School escorting UEC data sheet index</td>
    </tr>
    <tr>
        <td>school.escort.outbound.model.sheet</td>
        <td>Integer</td>
        <td>1</td>
        <td>School escorting UEC outbound model sheet index</td>
    </tr>
    <tr>
        <td>school.escort.inbound.conditonal.model.sheet</td>
        <td>Integer</td>
        <td>2</td>
        <td>School escorting UEC inbound conditional model sheet index</td>
    </tr>
    <tr>
        <td>school.escort.outbound.conditonal.model.sheet</td>
        <td>Integer</td>
        <td>3</td>
        <td>School escorting UEC outbound conditional model sheet index</td>
    </tr>
    <tr>
        <td>school.escort.RNG.offset</td>
        <td>Integer</td>
        <td>384571483</td>
        <td></td>
    </tr>
    <tr>
        <td>tourModeChoice.uec.file </td>
        <td>String</td>
        <td>TourModeChoice.xls</td>
        <td>File name of Tour Mode choice UEC</td>
    </tr>
    <tr>
        <td>tourModeChoice.maint.model.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Maintenance Tour Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>tourModeChoice.discr.model.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Discretionary Tour Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>tourModeChoice.atwork.model.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>At-Work Sub-Tour Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>tour.utility.ivt.coeffs</td>
        <td>String</td>
        <td>-0.016, -0.016, -0.01, -0.017, -0.015, -0.032</td>
        <td>Tour utility in-vehicle time coefficient by tour purpose (work, univ,  school,  maintenance,  discretionary,  work-based)</td>
    </tr>
    <tr>
        <td>tour.utility.income.coeffs </td>
        <td>String</td>
        <td>-0.625, -0.262, -0.262, -0.262, -0.262, -0.262, </td>
        <td>Tour utility income coefficient by tour purpose (work, univ, school, maintenance, discretionary, work-based)</td>
    </tr>
    <tr>
        <td>tour.utility.income.exponents</td>
        <td>String</td>
        <td>0.6, 0.5, 0.5, 0.5, 0.5, 0.5</td>
        <td>Tour utility income exponents by tour purpose (work, univ, school, maintenance, discretionary, work-based)</td>
    </tr>
    <tr>
        <td>departTime.uec.file </td>
        <td>String</td>
        <td>TourDepartureAndDuration.xls</td>
        <td>File name of Tour TOD Choice UEC</td>
    </tr>
    <tr>
        <td>departTime.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Tour TOD Choice UEC data page</td>
    </tr>
    <tr>
        <td>departTime.work.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Work Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.univ.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>University Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.school.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>School Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.escort.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Escort Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.shop.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Shop Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.maint.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>Maintenance Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.eat.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Eating Out Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.visit.page </td>
        <td>Integer</td>
        <td>8</td>
        <td>Visiting Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.discr.page </td>
        <td>Integer</td>
        <td>9</td>
        <td>Discretionary Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.atwork.page </td>
        <td>Integer</td>
        <td>10</td>
        <td>At-Work Sub-Tour TOD Choice UEC utility page</td>
    </tr>
    <tr>
        <td>departTime.alts.file </td>
        <td>String</td>
        <td>DepartureTimeAndDurationAlternatives.csv</td>
        <td>File name of Departure time and duration alternatives</td>
    </tr>
    <tr>
        <td>jtfcp.uec.file </td>
        <td>String</td>
        <td>JointTourFrequency.xls</td>
        <td>File name of Joint Tour Frequency UEC</td>
    </tr>
    <tr>
        <td>jtfcp.alternatives.file </td>
        <td>String</td>
        <td>JointAlternatives.csv</td>
        <td>File name of joint tour alternatives by purpose and party composition combinations</td>
    </tr>
    <tr>
        <td>jtfcp.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Joint Tour Frequency UEC data page</td>
    </tr>
    <tr>
        <td>jtfcp.freq.comp.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Joint Tour Frequency UEC utility composition page</td>
    </tr>
    <tr>
        <td>jtfcp.participate.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Joint Tour Frequency UEC utility participation page</td>
    </tr>
    <tr>
        <td>inmtf.uec.file </td>
        <td>String</td>
        <td>NonMandatoryIndividualTourFrequency.xls</td>
        <td>File name of Individual non-mandatory tour frequency UEC</td>
    </tr>
    <tr>
        <td>inmtf.FrequencyExtension.ProbabilityFile </td>
        <td>String</td>
        <td>IndividualNonMandatoryTourFrequencyExtensionProbabilities_p1.csv</td>
        <td>File name of Individual non-mandatory tour frequency extension probabilities</td>
    </tr>
    <tr>
        <td>IndividualNonMandatoryTourFrequency.AlternativesList.InputFile </td>
        <td>String</td>
        <td>IndividualNonMandatoryTourFrequencyAlternatives.csv</td>
        <td>File name of individual non-mandatory tour frequency alternatives (combinations)</td>
    </tr>
    <tr>
        <td>inmtf.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Individual Non-mandatory tour frequency UEC data page</td>
    </tr>
    <tr>
        <td>inmtf.perstype1.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Full time workers page</td>
    </tr>
    <tr>
        <td>inmtf.perstype2.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Part time workers page</td>
    </tr>
    <tr>
        <td>inmtf.perstype3.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Individual Non-mandatory tour frequency UEC utility for University students page</td>
    </tr>
    <tr>
        <td>inmtf.perstype4.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Non-workers page</td>
    </tr>
    <tr>
        <td>inmtf.perstype5.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Retirees page</td>
    </tr>
    <tr>
        <td>inmtf.perstype6.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Driving students page</td>
    </tr>
    <tr>
        <td>inmtf.perstype7.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Pre-driving students page</td>
    </tr>
    <tr>
        <td>inmtf.perstype8.page </td>
        <td>Integer</td>
        <td>8</td>
        <td>Individual Non-mandatory tour frequency UEC utility for Preschool students page</td>
    </tr>
    <tr>
        <td>awtf.uec.file </td>
        <td></td>
        <td>AtWorkSubtourFrequency.xls</td>
        <td>File name of at-work sub-tour frequency UEC</td>
    </tr>
    <tr>
        <td>awtf.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>At-Work Sub-Tour Frequency UEC Data page</td>
    </tr>
    <tr>
        <td>awtf.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>At-Work Sub-Tour Frequency UEC Utility page</td>
    </tr>
    <tr>
        <td>stf.uec.file </td>
        <td>String</td>
        <td>StopFrequency.xls</td>
        <td>File name of Stop Frequency UEC</td>
    </tr>
    <tr>
        <td>stf.purposeLookup.proportions </td>
        <td>String</td>
        <td>StopPurposeLookupProportions.csv</td>
        <td>File name of Stop Purpose Lookup proportions</td>
    </tr>
    <tr>
        <td>stf.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Stop Frequency UEC data page</td>
    </tr>
    <tr>
        <td>stf.work.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Stop Frequency for Work Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.univ.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Stop Frequency for University Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.school.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Stop Frequency for School Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.escort.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Stop Frequency for Escort Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.shop.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Stop Frequency for Shop Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.maint.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>Stop Frequency for Maintenance Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.eat.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Stop Frequency for Eating Out Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.visit.page </td>
        <td>Integer</td>
        <td>8</td>
        <td>Stop Frequency for Visiting Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.discr.page </td>
        <td>Integer</td>
        <td>9</td>
        <td>Stop Frequency for Discretionary Tour UEC utility page</td>
    </tr>
    <tr>
        <td>stf.subtour.page </td>
        <td>Integer</td>
        <td>10</td>
        <td>Stop Frequency for At-Work Sub-Tour UEC utility page</td>
    </tr>
    <tr>
        <td>slc.uec.file </td>
        <td>String</td>
        <td>StopLocationChoice.xls</td>
        <td>File Name of Stop Location Choice UEC</td>
    </tr>
    <tr>
        <td>slc.uec.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Stop Location Choice UEC data page</td>
    </tr>
    <tr>
        <td>slc.mandatory.uec.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Stop Location Choice for Mandatory Tours UEC utility page</td>
    </tr>
    <tr>
        <td>slc.maintenance.uec.model.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Stop Location Choice for Maintenance Tours UEC utility page</td>
    </tr>
    <tr>
        <td>slc.discretionary.uec.model.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Stop Location Choice for Discretionary Tours UEC utility page</td>
    </tr>
    <tr>
        <td>slc.alts.file </td>
        <td>String</td>
        <td>SlcAlternatives.csv</td>
        <td>File name of stop location choice alternatives</td>
    </tr>
    <tr>
        <td>slc.soa.uec.file - (duplicate. the same file is available for slc.soa.size.uec.file)</td>
        <td>String</td>
        <td>SlcSoaSize.xl</td>
        <td>File name of SOA UEC to the stop location choice </td>
    </tr>
    <tr>
        <td>slc.soa.alts.file </td>
        <td>String</td>
        <td>DestinationChoiceAlternatives.csv</td>
        <td>File name of the alternatives (MGRAs) available to the destination choice models (part of the model design; this should not be changed)</td>
    </tr>
    <tr>
        <td>auto.slc.soa.distance.uec.file </td>
        <td>String</td>
        <td>SlcSoaDistanceUtility.xls</td>
        <td>File name of Stop Location Sample of Alternatives Choice UEC for tour modes other than walk or bike - for transit, availability of stop for transit is set in java code</td>
    </tr>
    <tr>
        <td>auto.slc.soa.distance.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Stop Location SOA Choice UEC data page</td>
    </tr>
    <tr>
        <td>auto.slc.soa.distance.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Stop Location SOA Choice UEC utility page</td>
    </tr>
    <tr>
        <td>slc.soa.size.uec.file </td>
        <td>String</td>
        <td>SlcSoaSize.xls</td>
        <td>File Name of Stop Location Choice Size Terms UEC</td>
    </tr>
    <tr>
        <td>slc.soa.size.uec.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Stop Location Choice Size terms UEC data page</td>
    </tr>
    <tr>
        <td>slc.soa.size.uec.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Stop Location Choice Size terms UEC utility page</td>
    </tr>
    <tr>
        <td>stop.depart.arrive.proportions </td>
        <td>String</td>
        <td>StopDepartArriveProportions.csv</td>
        <td>File name of Stop Location Time of Day proportions</td>
    </tr>
    <tr>
        <td>tripModeChoice.uec.file </td>
        <td>String</td>
        <td>TripModeChoice.xls</td>
        <td>File name of Trip mode choice UEC</td>
    </tr>
    <tr>
        <td>trip.utility.ivt.coeffs</td>
        <td>String</td>
        <td>-0.032, -0.032 ,-0.02, -0.034, -0.03, -0.064 </td>
        <td>Trip utility in-vehicle time coefficient by tour purpose (work, univ, school, maintenance, discretionary, work-based)</td>
    </tr>
    <tr>
        <td>trip.utility.income.coeffs </td>
        <td>String</td>
        <td>-1.25, -0.524, -0.524, -0.524, -0.524, -0.524</td>
        <td>Trip utility income coefficient by tour purpose (work, univ, school, maintenance, discretionary, work-based)</td>
    </tr>
    <tr>
        <td>trip.utility.income.exponents</td>
        <td>String</td>
        <td>0.6, 0.5, 0.5, 0.5, 0.5, 0.5</td>
        <td>Trip utility income exponents by tour purpose (work, univ, school, maintenance, discretionary, work-based)</td>
    </tr>
    <tr>
        <td>plc.uec.file </td>
        <td>String</td>
        <td>ParkLocationChoice.xls</td>
        <td>File name of Parking Location Choice UEC</td>
    </tr>
    <tr>
        <td>plc.uec.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Parking Location Choice UEC data page</td>
    </tr>
    <tr>
        <td>plc.uec.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Parking Location Choice UEC utility page</td>
    </tr>
    <tr>
        <td>plc.alts.corresp.file </td>
        <td>String</td>
        <td>ParkLocationAlts.csv</td>
        <td>File name of parking location alternatives (MGRAs)</td>
    </tr>
    <tr>
        <td>plc.alts.file </td>
        <td>String</td>
        <td>ParkLocationSampleAlts.csv</td>
        <td>File name of parking location sample of alternatives</td>
    </tr>
    <tr>
        <td>mgra.avg.cost.output.file </td>
        <td>String</td>
        <td>mgraParkingCost.csv</td>
        <td>File name of average parking costs by MGRA</td>
    </tr>
    <tr>
        <td>mgra.avg.cost.dist.coeff.work </td>
        <td>Float</td>
        <td>-8.6</td>
        <td>Parking location model coefficient for walking distance to destination for Work purpose</td>
    </tr>
    <tr>
        <td>mgra.avg.cost.dist.coeff.other </td>
        <td>Float</td>
        <td>-4.9</td>
        <td>Parking location model coefficient for walking distance to destination for other purposes</td>
    </tr>
    <tr>
        <td>park.cost.reimb.mean </td>
        <td>Float</td>
        <td>-0.05</td>
        <td>Parking location model mean parking cost reimbursement</td>
    </tr>
    <tr>
        <td>park.cost.reimb.std.dev </td>
        <td>Float</td>
        <td>0.54</td>
        <td>Parking location model standard deviation for parking cost reimbursement</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.uec.file </td>
        <td>String</td>
        <td>BestTransitPathUtility.xls</td>
        <td>File name of best transit path UEC</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Best Transit Path UEC data page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.tapToTap.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Best Transit Path UEC for TAP to TAP utility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.walkAccess.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Best Transit Path UEC for walk access utility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.driveAccess.page</td>
        <td>Integer</td>
        <td>3</td>
        <td>Best Transit Path UEC for drive access utility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.walkEgress.page</td>
        <td>Integer</td>
        <td>4</td>
        <td>Best Transit Path UEC for walk egress utility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.driveEgress.page</td>
        <td>Integer</td>
        <td>5</td>
        <td>Best Transit Path UEC for drive egress utility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.driveAccDisutility.page </td>
        <td>Integer</td>
        <td>6</td>
        <td>Best Transit Path UEC for drive access disutility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.driveEgrDisutility.page </td>
        <td>Integer</td>
        <td>7</td>
        <td>Best Transit Path UEC for drive egress disutility page</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.skim.sets</td>
        <td>Integer</td>
        <td>3</td>
        <td>Number of skim sets in best transit path </td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.alts </td>
        <td>Integer</td>
        <td>4</td>
        <td>Number of alternatives in best transit path</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.maxPathsPerSkimSetForLogsum</td>
        <td>String</td>
        <td>1, 1, 1</td>
        <td>Maximum number of paths per skims set to use for logsum (by iteration?)</td>
    </tr>
    <tr>
        <td>utility.bestTransitPath.nesting.coeff</td>
        <td>Float</td>
        <td>0.24</td>
        <td>Nesting coefficient</td>
    </tr>
    <tr>
        <td>skims.auto.uec.file </td>
        <td>String</td>
        <td>AutoSkims.xls</td>
        <td>File name of Auto Skims UEC</td>
    </tr>
    <tr>
        <td>skims.auto.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Auto Skims data page</td>
    </tr>
    <tr>
        <td>skims.auto.ea.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Auto skims Early AM utility page</td>
    </tr>
    <tr>
        <td>skims.auto.am.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Auto skims AM utility page</td>
    </tr>
    <tr>
        <td>skims.auto.md.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Auto skims MD utility page</td>
    </tr>
    <tr>
        <td>skims.auto.pm.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Auto skims PM utility page</td>
    </tr>
    <tr>
        <td>skims.auto.ev.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Auto skims Evening utility page</td>
    </tr>
    <tr>
        <td>taz.distance.uec.file </td>
        <td>String</td>
        <td>tazDistance.xls</td>
        <td>File name of TAZ Distance UEC</td>
    </tr>
    <tr>
        <td>taz.distance.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>TAZ Distance UEC data page</td>
    </tr>
    <tr>
        <td>taz.od.distance.ea.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>TAZ Distance UEC Early AM utility page</td>
    </tr>
    <tr>
        <td>taz.od.distance.am.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>TAZ Distance UEC AM utility page</td>
    </tr>
    <tr>
        <td>taz.od.distance.md.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>TAZ Distance UEC MD utility page</td>
    </tr>
    <tr>
        <td>taz.od.distance.pm.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>TAZ Distance UEC PM utility page</td>
    </tr>
    <tr>
        <td>taz.od.distance.ev.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>TAZ Distance UEC Evening utility page</td>
    </tr>
    <tr>
        <td>taz.od.time.ea.page</td>
        <td>Integer</td>
        <td>6</td>
        <td></td>
    </tr>
    <tr>
        <td>taz.od.time.am.page</td>
        <td>Integer</td>
        <td>7</td>
        <td></td>
    </tr>
    <tr>
        <td>taz.od.time.md.page</td>
        <td>Integer</td>
        <td>8</td>
        <td></td>
    </tr>
    <tr>
        <td>taz.od.time.pm.page</td>
        <td>Integer</td>
        <td>9</td>
        <td></td>
    </tr>
    <tr>
        <td>taz.od.time.ev.page</td>
        <td>Integer</td>
        <td>10</td>
        <td></td>
    </tr>
    <tr>
        <td>skim.walk.transit.walk.uec.file </td>
        <td>String</td>
        <td>WalkTransitWalkSkims.xls</td>
        <td>File name of Walk Transit Walk Skims UEC</td>
    </tr>
    <tr>
        <td>skim.walk.transit.walk.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Walk Transit Walk Skims UEC data page</td>
    </tr>
    <tr>
        <td>skim.walk.transit.walk.skim.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Walk Transit Walk Skims UEC skim page</td>
    </tr>
    <tr>
        <td>skim.walk.transit.walk.skims </td>
        <td>Integer</td>
        <td>13</td>
        <td></td>
    </tr>
    <tr>
        <td>skim.walk.transit.drive.uec.file </td>
        <td>String</td>
        <td>WalkTransitDriveSkims.xls</td>
        <td>File name of Walk Transit Drive Skims UEC</td>
    </tr>
    <tr>
        <td>skim.walk.transit.drive.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Walk Transit Drive Skims UEC data page</td>
    </tr>
    <tr>
        <td>skim.walk.transit.drive.skim.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Walk Transit Drive Skims UEC skim page</td>
    </tr>
    <tr>
        <td>skim.walk.transit.drive.skims </td>
        <td>Integer</td>
        <td>13</td>
        <td></td>
    </tr>
    <tr>
        <td>skim.drive.transit.walk.uec.file </td>
        <td>String</td>
        <td>DriveTransitWalkSkims.xls</td>
        <td>File name of Drive Transit Walk Skims UEC</td>
    </tr>
    <tr>
        <td>skim.drive.transit.walk.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Drive Transit Walk Skims UEC data page</td>
    </tr>
    <tr>
        <td>skim.drive.transit.walk.skim.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Drive Transit Walk Skims UEC skim page</td>
    </tr>
    <tr>
        <td>skim.drive.transit.walk.skims </td>
        <td>Integer</td>
        <td>13</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="ie_model"><b>IE Model Settings</b><br><i>Run as part of CT-RAMP</i></a></td>
    </tr>
    <tr>
        <td>RunModel.InternalExternal </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True or False to run the Internal to External model</td>
    </tr>
    <tr>
        <td>ie.uec.file </td>
        <td>String</td>
        <td>InternalExternalTripChoice.xls</td>
        <td>File name of Internal to External Trip choice UEC</td>
    </tr>
    <tr>
        <td>ie.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Internal External Trip Choice UEC data page</td>
    </tr>
    <tr>
        <td>ie.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Internal External Trip Choice UEC utility page</td>
    </tr>
    <tr>
        <td>ie.logsum.distance.coeff </td>
        <td>Float</td>
        <td>-0.05</td>
        <td>Internal External Trip choice logsum distance coefficient</td>
    </tr>
    <tr>
        <td>external.tazs </td>
        <td>String</td>
        <td>1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12</td>
        <td>Listing of external station TAZs</td>
    </tr>
    <tr>
        <td>internalExternal.dc.uec.file </td>
        <td>String</td>
        <td>InternalExternalDestinationChoice.xls</td>
        <td>File name of Internal External Destination choice UEC</td>
    </tr>
    <tr>
        <td>internalExternal.dc.uec.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Internal External Destination Choice UEC data page</td>
    </tr>
    <tr>
        <td>internalExternal.dc.uec.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Internal External Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>internalExternal.dc.uec.alts.file </td>
        <td>String</td>
        <td>InternalExternalDestinationChoiceAlternatives.csv</td>
        <td>File name of internal external destination choice alternatives</td>
    </tr>
    <tr>
        <td>internalExternal.tour.tod.file </td>
        <td>String</td>
        <td>input/internalExternal_tourTOD.csv</td>
        <td>File location/name of internal external TOD proportions</td>
    </tr>
    <tr>
        <td>internalExternal.trip.mc.uec.file </td>
        <td>String</td>
        <td>internalExternalTripModeChoice.xls</td>
        <td>File name of internal external Trip Mode choice UEC</td>
    </tr>
    <tr>
        <td>internalExternal.trip.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Internal External Trip Mode choice UEC data page</td>
    </tr>
    <tr>
        <td>internalExternal.trip.mc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Internal External Trip Mode choice UEC utility page</td>
    </tr>
    <tr>
        <td>internalExternal.trip.output.file </td>
        <td>String</td>
        <td>output/internalExternalTrips.csv</td>
        <td>File location/name of internal external resulting trips</td>
    </tr>
    <tr>
        <td>internalExternal.results.autoTripMatrix </td>
        <td>String</td>
        <td>output/autoInternalExternalTrips</td>
        <td>File location/name of internal external resulting auto trips</td>
    </tr>
    <tr>
        <td>internalExternal.results.nMotTripMatrix </td>
        <td>String</td>
        <td>output/nmotInternalExternalTrips</td>
        <td>File location/name of internal external resulting non-motorized trips</td>
    </tr>
    <tr>
        <td>internalExternal.results.tranTripMatrix </td>
        <td>String</td>
        <td>output/tranInternalExternalTrips</td>
        <td>File location/name of internal external resulting transit trips</td>
    </tr>
    <tr>
        <td>internalExternal.results.othrTripMatrix </td>
        <td>String</td>
        <td>output/othrInternalExternalTrips</td>
        <td>File location/name of internal external resulting other modes trips</td>
    </tr>
    <tr>
        <td colspan="4"><a id="cross_border_model"><b>Cross-Border Model Settings</b></a></td>
    </tr>
    <tr>
        <td>crossBorder.tours </td>
        <td>Integer</td>
        <td>93730</td>
        <td>Control Total: number of tours in the cross border model</td>
    </tr>
    <tr>
        <td>crossBorder.sentriShare </td>
        <td>Float</td>
        <td>0.1826</td>
        <td>Share of Sentri users</td>
    </tr>
    <tr>
        <td>crossBorder.purpose.nonsentri.file </td>
        <td>String</td>
        <td>input/crossBorder_tourPurpose_nonSENTRI.csv</td>
        <td>File location/name of cross border non-sentri shares by tour purpose</td>
    </tr>
    <tr>
        <td>crossBorder.purpose.sentri.file </td>
        <td>String</td>
        <td>input/crossBorder_tourPurpose_SENTRI.csv</td>
        <td>File location/name of cross border sentri shares by tour purpose</td>
    </tr>
    <tr>
        <td>crossBorder.tour.tod.file </td>
        <td>String</td>
        <td>input/crossBorder_tourEntryAndReturn.csv</td>
        <td>File location/name of cross border tour time of day proportions</td>
    </tr>
    <tr>
        <td>crossBorder.dc.soa.uec.file </td>
        <td>String</td>
        <td>CrossBorderDestinationChoiceSample.xls</td>
        <td>File name of cross border destination choice Sample of alternatives UEC</td>
    </tr>
    <tr>
        <td>crossBorder.dc.soa.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Cross Border Destination Choice SOA UEC data page</td>
    </tr>
    <tr>
        <td>crossBorder.dc.soa.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Cross Border Destination Choice SOA UEC utility page</td>
    </tr>
    <tr>
        <td>crossBorder.dc.soa.size.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Cross Border Destination Choice SOA UEC Size terms page</td>
    </tr>
    <tr>
        <td>crossborder.dc.soa.alts.file </td>
        <td>String</td>
        <td>CrossBorderDestinationChoiceSoaAlternatives.csv CrossBorderDestinationChoiceSoaAlternatives2010.csv</td>
        <td>File name of cross border destination choice Sample of alternatives from and to point of entry and exits (MGRA)</td>
    </tr>
    <tr>
        <td>crossBorder.dc.uec.file </td>
        <td>String</td>
        <td>CrossBorderDestinationChoice.xls CrossBorderDestinationChoice2010.xls</td>
        <td>File name of Cross Border Destination Choice UEC</td>
    </tr>
    <tr>
        <td>crossBorder.dc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Cross Border Destination Choice UEC data page</td>
    </tr>
    <tr>
        <td>crossBorder.dc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Cross Border Destination Choice UEC utility page</td>
    </tr>
    <tr>
        <td>crossborder.dc.alts.file </td>
        <td>String</td>
        <td>CrossBorderDestinationChoiceAlternatives.csv</td>
        <td>File name of Cross Border destination choice alternatives</td>
    </tr>
    <tr>
        <td>crossBorder.dc.colonia.file </td>
        <td>String</td>
        <td>input/crossBorder_supercolonia.csv</td>
        <td>File location/name of Cross Border Super Colonia input file (population distance to border, etc.)</td>
    </tr>
    <tr>
        <td>crossBorder.dc.colonia.distance.parameter </td>
        <td>Float</td>
        <td>-0.19</td>
        <td>Cross Border model colonia distance coefficient</td>
    </tr>
    <tr>
        <td>crossBorder.dc.soa.sampleRate </td>
        <td>Integer</td>
        <td>30</td>
        <td>Cross Border model Sample Size</td>
    </tr>
    <tr>
        <td>crossBorder.tour.mc.uec.file </td>
        <td>String</td>
        <td>CrossBorderTourModeChoice.xls</td>
        <td>File name of Cross Border Tour Mode Choice UEC</td>
    </tr>
    <tr>
        <td>crossBorder.tour.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Cross Border Tour Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>crossBorder.tour.mc.mandatory.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Cross Border Tour Mode Choice UEC for Mandatory Tour Purposes utility page</td>
    </tr>
    <tr>
        <td>crossBorder.tour.mc.nonmandatory.model.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Cross Border Tour Mode Choice UEC for Non-Mandatory Tour Purposes utility page</td>
    </tr>
    <tr>
        <td>crossBorder.poe.waittime.file </td>
        <td>String</td>
        <td>input/crossBorder_pointOfEntryWaitTime.csv</td>
        <td>File location/name of Cross Border point of entry wait times</td>
    </tr>
    <tr>
        <td>crossBorder.trip.mc.uec.file </td>
        <td>String</td>
        <td>CrossBorderTripModeChoice.xls</td>
        <td>File name Cross Border Trip Mode Choice UEC</td>
    </tr>
    <tr>
        <td>crossBorder.trip.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Cross Border Trip Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>crossBorder.trip.mc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Cross Border Trip Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>crossBorder.stop.frequency.file </td>
        <td>String</td>
        <td>input/crossBorder_stopFrequency.csv</td>
        <td>File location/name of Cross Border Stop Frequency proportions</td>
    </tr>
    <tr>
        <td>crossBorder.stop.purpose.file </td>
        <td>String</td>
        <td>input/crossBorder_stopPurpose.csv</td>
        <td>File location/name of Cross Border Stop Purpose proportions</td>
    </tr>
    <tr>
        <td>crossBorder.slc.soa.uec.file </td>
        <td>String</td>
        <td>CrossBorderStopLocationChoiceSample.xls</td>
        <td>File name of Cross Border Stop Location Choice Sample of alternatives UEC</td>
    </tr>
    <tr>
        <td>crossBorder.slc.soa.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Cross Border Stop Location Choice SOA UEC data page</td>
    </tr>
    <tr>
        <td>crossBorder.slc.soa.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Cross Border Stop Location Choice SOA UEC utility page</td>
    </tr>
    <tr>
        <td>crossBorder.slc.soa.alts.file </td>
        <td>String</td>
        <td>SoaTazDistAlts.csv</td>
        <td>File name of Sample of Alternatives of TAZs</td>
    </tr>
    <tr>
        <td>crossBorder.slc.uec.file </td>
        <td>String</td>
        <td>CrossBorderStopLocationChoice.xls</td>
        <td>File name of Cross Border Stop Location Choice UEC</td>
    </tr>
    <tr>
        <td>crossBorder.slc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Cross Border Stop Location Choice UEC data page</td>
    </tr>
    <tr>
        <td>crossBorder.slc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Cross Border Stop Location Choice UEC utility page</td>
    </tr>
    <tr>
        <td>crossBorder.stop.outbound.duration.file </td>
        <td>String</td>
        <td>input/crossBorder_outboundStopDuration.csv</td>
        <td>File location/name of Cross Border Stop Outbound duration proportions</td>
    </tr>
    <tr>
        <td>crossBorder.stop.inbound.duration.file </td>
        <td>String</td>
        <td>input/crossBorder_inboundStopDuration.csv</td>
        <td>File location/name of Cross Border Stop Inbound duration proportions</td>
    </tr>
    <tr>
        <td>crossBorder.tour.output.file </td>
        <td>String</td>
        <td>output/crossBorderTours.csv</td>
        <td>File location/name of Cross border tour output file</td>
    </tr>
    <tr>
        <td>crossBorder.trip.output.file </td>
        <td>String</td>
        <td>output/crossBorderTrips.csv</td>
        <td>File location/name of Cross Border trip output file</td>
    </tr>
    <tr>
        <td>crossBorder.results.autoTripMatrix </td>
        <td>String</td>
        <td>output/autoCrossBorderTrips</td>
        <td>File location/name of Cross Border auto trips</td>
    </tr>
    <tr>
        <td>crossBorder.results.nMotTripMatrix </td>
        <td>String</td>
        <td>output/nmotCrossBorderTrips</td>
        <td>File location/name of Cross Border non-motorized trips</td>
    </tr>
    <tr>
        <td>crossBorder.results.tranTripMatrix </td>
        <td>String</td>
        <td>output/tranCrossBorderTrips</td>
        <td>File location/name of Cross Border transit trips</td>
    </tr>
    <tr>
        <td>crossBorder.results.othrTripMatrix </td>
        <td>String</td>
        <td>output/othrCrossBorderTrips</td>
        <td>File location/name of Cross Border other modes trips</td>
    </tr>
    <tr>
        <td colspan="4"><a id="visitor_model"><b>Visitor Model Settings</b></a></td>
    </tr>
    <tr>
        <td>visitor.business.tour.file </td>
        <td>String</td>
        <td>input/visitor_businessFrequency.csv</td>
        <td>File location/name of visitors on business trip tour frequency proportions</td>
    </tr>
    <tr>
        <td>visitor.personal.tour.file </td>
        <td>String</td>
        <td>input/visitor_personalFrequency.csv</td>
        <td>File location/name of visitors on personal trip tour frequency proportions</td>
    </tr>
    <tr>
        <td>visitor.partySize.file </td>
        <td>String</td>
        <td>input/visitor_partySize.csv</td>
        <td>File location/name of visitor proportion of trips by tour purpose and party size</td>
    </tr>
    <tr>
        <td>visitor.autoAvailable.file </td>
        <td>String</td>
        <td>input/visitor_autoAvailable.csv</td>
        <td>File location/name of visitor's auto availability by tour purpose</td>
    </tr>
    <tr>
        <td>visitor.income.file </td>
        <td>String</td>
        <td>input/visitor_income.csv</td>
        <td>File location/name of visitor's income proportion by tour purpose</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.uec.file </td>
        <td>String</td>
        <td>VisitorDestinationChoiceSample.xls</td>
        <td>File name of Visitor Destination choice sample UEC</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor destination choice Sample of Alternatives UEC data page</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.work.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor destination choice Sample of Alternatives UEC Work Tour utility page</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.recreate.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Visitor destination choice Sample of Alternatives UEC Recreation Tour utility page</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.dining.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Visitor destination choice Sample of Alternatives UEC Dining Tour utility page</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.size.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Visitor destination choice Sample of Alternatives UEC Size Terms utility page</td>
    </tr>
    <tr>
        <td>visitor.dc.soa.alts.file </td>
        <td>String</td>
        <td>SoaTazDistAlts.csv</td>
        <td>File name of Sample of Alternatives of TAZs</td>
    </tr>
    <tr>
        <td>visitor.dc.uec.file </td>
        <td>String</td>
        <td>VisitorDestinationChoice.xls</td>
        <td>File name of Visitor Destination Choice UEC</td>
    </tr>
    <tr>
        <td>visitor.dc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor Destination Choice UEC data page</td>
    </tr>
    <tr>
        <td>visitor.dc.work.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor Destination Choice UEC Work Tour utility page</td>
    </tr>
    <tr>
        <td>visitor.dc.recreate.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Visitor Destination Choice UEC Recreation Tour utility page</td>
    </tr>
    <tr>
        <td>visitor.dc.dining.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Visitor Destination Choice UEC Dining Tour utility page</td>
    </tr>
    <tr>
        <td>visitor.tour.tod.file </td>
        <td>String</td>
        <td>input/visitor_tourTOD.csv</td>
        <td>File location/name of Visitor Tour TOD proportions</td>
    </tr>
    <tr>
        <td>visitor.mc.uec.file </td>
        <td>String</td>
        <td>VisitorTourModeChoice.xls</td>
        <td>File name of Visitor Tour Mode choice UEC</td>
    </tr>
    <tr>
        <td>visitor.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor Tour Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>visitor.mc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor Tour Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>visitor.stop.frequency.file </td>
        <td>String</td>
        <td>input/visitor_stopFrequency.csv</td>
        <td>File location/name of Visitor Stop Frequency proportions</td>
    </tr>
    <tr>
        <td>visitor.stop.purpose.file </td>
        <td>String</td>
        <td>input/visitor_stopPurpose.csv</td>
        <td>File location/name of Visitor Stop Purpose proportions</td>
    </tr>
    <tr>
        <td>visitor.stop.outbound.duration.file </td>
        <td>String</td>
        <td>input/visitor_outboundStopDuration.csv</td>
        <td>File location/name of Visitor Outbound Stop Duration proportions</td>
    </tr>
    <tr>
        <td>visitor.stop.inbound.duration.file </td>
        <td>String</td>
        <td>input/visitor_inboundStopDuration.csv</td>
        <td>File location/name of Visitor Inbound Stop Duration proportions</td>
    </tr>
    <tr>
        <td>visitor.slc.soa.uec.file </td>
        <td>String</td>
        <td>VisitorStopLocationChoiceSample.xls</td>
        <td>File name of Visitor Stop Location Choice Sample of Alternatives UEC</td>
    </tr>
    <tr>
        <td>visitor.slc.soa.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor Stop Location Choice SOA UEC data page</td>
    </tr>
    <tr>
        <td>visitor.slc.soa.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor Stop Location Choice SOA UEC utility page</td>
    </tr>
    <tr>
        <td>visitor.slc.uec.file </td>
        <td>String</td>
        <td>VisitorStopLocationChoice.xls</td>
        <td>File name of Visitor Stop Location Choice UEC</td>
    </tr>
    <tr>
        <td>visitor.slc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor Stop Location Choice UEC data page</td>
    </tr>
    <tr>
        <td>visitor.slc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor Stop Location Choice UEC utility page</td>
    </tr>
    <tr>
        <td>visitor.trip.mc.uec.file </td>
        <td>String</td>
        <td>VisitorTripModeChoice.xls</td>
        <td>File name of Visitor Trip Mode Choice UEC</td>
    </tr>
    <tr>
        <td>visitor.trip.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor Trip Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>visitor.trip.mc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor Trip Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>visitor.micromobility.uec.file</td>
        <td>String</td>
        <td>VisitorMicromobilityChoice.xls</td>
        <td></td>
    </tr>
    <tr>
        <td>visitor.micromobility.data.page</td>
        <td>Integer</td>
        <td>0</td>
        <td></td>
    </tr>
    <tr>
        <td>visitor.micromobility.model.page</td>
        <td>Integer</td>
        <td>1</td>
        <td></td>
    </tr>
    <tr>
        <td>visitor.tour.output.file </td>
        <td>String</td>
        <td>output/visitorTours.csv</td>
        <td>File location/name of visitor tour output file</td>
    </tr>
    <tr>
        <td>visitor.trip.output.file </td>
        <td>String</td>
        <td>output/visitorTrips.csv</td>
        <td>File location/name of visitor trip output file</td>
    </tr>
    <tr>
        <td>visitor.results.autoTripMatrix </td>
        <td>String</td>
        <td>output/autoVisitorTrips</td>
        <td>File location/name of visitor auto trips output file</td>
    </tr>
    <tr>
        <td>visitor.results.nMotTripMatrix </td>
        <td>String</td>
        <td>output/nmotVisitorTrips</td>
        <td>File location/name of visitor non-motorized trips output file</td>
    </tr>
    <tr>
        <td>visitor.results.tranTripMatrix </td>
        <td>String</td>
        <td>output/tranVisitorTrips</td>
        <td>File location/name of visitor transit trips output file</td>
    </tr>
    <tr>
        <td>visitor.results.othrTripMatrix </td>
        <td>String</td>
        <td>output/othrVisitorTrips</td>
        <td>File location/name of visitor other modes trips output file</td>
    </tr>
    <tr>
        <td>visitor.uec.file </td>
        <td>String</td>
        <td>VisitorSize.xls</td>
        <td>File name for visitor size UEC file (for visitor estimation only)</td>
    </tr>
    <tr>
        <td>visitor.uec.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Visitor UEC data page (for visitor estimation only)</td>
    </tr>
    <tr>
        <td>visitor.uec.sizeTerms.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Visitor UEC size terms page (for visitor estimation only)</td>
    </tr>
    <tr>
        <td colspan="4"><a id="san_airport_model"><b>SAN Airport Model Settings</b></a></td>
    </tr>
    <tr>
        <td>airport.SAN.purpose.file </td>
        <td>String</td>
        <td>input/airport_purpose.SAN.csv</td>
        <td>File location/name of Airport model tour purpose proportions</td>
    </tr>
    <tr>
        <td>airport.SAN.size.file </td>
        <td>String</td>
        <td>input/airport_party.SAN.csv</td>
        <td>File location/name of Airport model distribution of tours by party size and tour purpose</td>
    </tr>
    <tr>
        <td>airport.SAN.duration.file </td>
        <td>String</td>
        <td>input/airport_nights.SAN.csv</td>
        <td>File location/name of Airport model distribution of tours by number of nights and tour purpose</td>
    </tr>
    <tr>
        <td>airport.SAN.income.file </td>
        <td>String</td>
        <td>input/airport_income.SAN.csv</td>
        <td>File location/name of Airport model distribution of tours by income group and tour purpose</td>
    </tr>
    <tr>
        <td>airport.SAN.departureTime.file </td>
        <td>String</td>
        <td>input/airport_departure.SAN.csv</td>
        <td>File location/name of Airport model distribution of tours by departure time and tour purpose</td>
    </tr>
    <tr>
        <td>airport.SAN.arrivalTime.file </td>
        <td>String</td>
        <td>input/airport_arrival.SAN.csv</td>
        <td>File location/name of Airport model distribution of tours by arrival time and tour purpose</td>
    </tr>
    <tr>
        <td>airport.SAN.output.file </td>
        <td>String</td>
        <td>output/airport_out.SAN.csv</td>
        <td>File location/name of Airport model output</td>
    </tr>
    <tr>
        <td>airport.SAN.dc.uec.file </td>
        <td>String</td>
        <td>AirportDestinationChoice.SAN.xls </td>
        <td>File name of Airport Destination Choice UEC</td>
    </tr>   
    <tr>
        <td>airport.SAN.dc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Airport Destination Choice UEC data page</td>
    </tr>
    <tr>
        <td>airport.SAN.dc.size.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Airport Destination Choice UEC size terms page</td>
    </tr>
    <tr>
        <td>airport.SAN.dc.segment1.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Airport Destination Choice UEC Resident business segment utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.dc.segment2.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Airport Destination Choice UEC Resident personal segment utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.dc.segment3.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Airport Destination Choice UEC Visitor business segment utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.dc.segment4.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Airport Destination Choice UEC Visitor personal segment utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.uec.file </td>
        <td>String</td>
        <td>AirportModeChoice.SAN.xls </td>
        <td>File name of Airport Mode choice UEC</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Airport Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.da.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Airport Mode Choice UEC Drive Alone utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.s2.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Airport Mode Choice UEC Shared Ride 2 utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.s3.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Airport Mode Choice UEC Shared Ride 3+ utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.transit.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Airport Mode Choice UEC Transit utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.mc.accessMode.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Airport Mode Choice UEC Arrival Mode utility page</td>
    </tr>
    <tr>
        <td>airport.SAN.externalStationFile</td>
        <td>String</td>
        <td>uec/InternalExternalDestinationChoiceAlternatives.csv</td>
        <td></td>
    </tr>
    <tr>
        <td>airport.SAN.results.autoTripMatrix </td>
        <td>String</td>
        <td>output/autoAirportTrips.SAN</td>
        <td>File location/name of Airport Auto Trips output file</td>
    </tr>
    <tr>
        <td>airport.SAN.results.nMotTripMatrix </td>
        <td>String</td>
        <td>output/nmotAirportTrips.SAN</td>
        <td>File location/name of Airport non-motorized Trips output file</td>
    </tr>
    <tr>
        <td>airport.SAN.results.tranTripMatrix </td>
        <td>String</td>
        <td>output/tranAirportTrips.SAN</td>
        <td>File location/name of Airport transit Trips output file</td>
    </tr>
    <tr>
        <td>airport.SAN.results.othrTripMatrix </td>
        <td>String</td>
        <td>output/othrAirportTrips.SAN</td>
        <td>File location/name of Airport other modes Trips output file</td>
    </tr>
    <tr>
        <td colspan="4"><a id="cbx_airport_model"><b>CBX Airport Model Settings</b></a></td>
    </tr>
    <tr>
        <td>airport.CBX.purpose.file </td>
        <td>String</td>
        <td>input/airport_purpose.CBX.csv</td>
        <td>File location/name of Airport model tour purpose proportions</td>
    </tr>
    <tr>
        <td>airport.CBX.size.file </td>
        <td>String</td>
        <td>input/airport_party.CBX.csv</td>
        <td>File location/name of Airport model distribution of tours by party size and tour purpose</td>
    </tr>
    <tr>
        <td>airport.CBX.duration.file </td>
        <td>String</td>
        <td>input/airport_nights.CBX.csv</td>
        <td>File location/name of Airport model distribution of tours by number of nights and tour purpose</td>
    </tr>
    <tr>
        <td>airport.CBX.income.file </td>
        <td>String</td>
        <td>input/airport_income.CBX.csv</td>
        <td>File location/name of Airport model distribution of tours by income group and tour purpose</td>
    </tr>
    <tr>
        <td>airport.CBX.departureTime.file </td>
        <td>String</td>
        <td>input/airport_departure.CBX.csv</td>
        <td>File location/name of Airport model distribution of tours by departure time and tour purpose</td>
    </tr>
    <tr>
        <td>airport.CBX.arrivalTime.file </td>
        <td>String</td>
        <td>input/airport_arrival.CBX.csv</td>
        <td>File location/name of Airport model distribution of tours by arrival time and tour purpose</td>
    </tr>
    <tr>
        <td>airport.CBX.output.file </td>
        <td>String</td>
        <td>output/airport_out.CBX.csv</td>
        <td>File location/name of Airport model output</td>
    </tr>
    <tr>
        <td>airport.CBX.dc.uec.file </td>
        <td>String</td>
        <td>AirportDestinationChoice.CBX.xls </td>
        <td>File name of Airport Destination Choice UEC</td>
    </tr>   
    <tr>
        <td>airport.CBX.dc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Airport Destination Choice UEC data page</td>
    </tr>
    <tr>
        <td>airport.CBX.dc.size.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Airport Destination Choice UEC size terms page</td>
    </tr>
    <tr>
        <td>airport.CBX.dc.segment1.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Airport Destination Choice UEC Resident business segment utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.dc.segment2.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Airport Destination Choice UEC Resident personal segment utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.dc.segment3.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Airport Destination Choice UEC Visitor business segment utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.dc.segment4.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Airport Destination Choice UEC Visitor personal segment utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.uec.file </td>
        <td>String</td>
        <td>AirportModeChoice.CBX.xls </td>
        <td>File name of Airport Mode choice UEC</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Airport Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.da.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Airport Mode Choice UEC Drive Alone utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.s2.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Airport Mode Choice UEC Shared Ride 2 utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.s3.page </td>
        <td>Integer</td>
        <td>3</td>
        <td>Airport Mode Choice UEC Shared Ride 3+ utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.transit.page </td>
        <td>Integer</td>
        <td>4</td>
        <td>Airport Mode Choice UEC Transit utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.mc.accessMode.page </td>
        <td>Integer</td>
        <td>5</td>
        <td>Airport Mode Choice UEC Arrival Mode utility page</td>
    </tr>
    <tr>
        <td>airport.CBX.externalStationFile</td>
        <td>String</td>
        <td>uec/InternalExternalDestinationChoiceAlternatives.csv</td>
        <td></td>
    </tr>
    <tr>
        <td>airport.CBX.results.autoTripMatrix </td>
        <td>String</td>
        <td>output/autoAirportTrips.CBX</td>
        <td>File location/name of Airport Auto Trips output file</td>
    </tr>
    <tr>
        <td>airport.CBX.results.nMotTripMatrix </td>
        <td>String</td>
        <td>output/nmotAirportTrips.CBX</td>
        <td>File location/name of Airport non-motorized Trips output file</td>
    </tr>
    <tr>
        <td>airport.CBX.results.tranTripMatrix </td>
        <td>String</td>
        <td>output/tranAirportTrips.CBX</td>
        <td>File location/name of Airport transit Trips output file</td>
    </tr>
    <tr>
        <td>airport.CBX.results.othrTripMatrix </td>
        <td>String</td>
        <td>output/othrAirportTrips.CBX</td>
        <td>File location/name of Airport other modes Trips output file</td>
    </tr>
    <tr>
        <td colspan="4"><a id="truck_model"><b>Truck Model Settings</b></a></td>
    </tr>
    <tr>
        <td>truck.DFyear </td>
        <td>String</td>
        <td>2008 , 2010, 2015, 2020, 2025, 2030, 2035, 2040, 2045, 2050</td>
        <td>These are the years that there is truck model data for</td>
    </tr>
    <tr>
        <td>truck.luOverRide </td>
        <td>Boolean</td>
        <td>False</td>
        <td>Setting that is based upon the old truck model code. It should always be set to false. Allows one to override the land-use data with a different file called “lu.csv”</td>
    </tr>
    <tr>
        <td colspan="comm_veh"><b>Commercial Vehicle Model Settings</b></td>
    </tr>
    <tr>
        <td>cvm.scale_factor</td>
        <td>Integer</td>
        <td>1</td>
        <td></td>
    </tr>
    <tr>
        <td>cvm.scale_light</td>
        <td>Integer</td>
        <td>1,2,3,2,1</td>
        <td></td>
    </tr>
    <tr>
        <td>cvm.scale_medium</td>
        <td>Integer</td>
        <td>1,1,1,1,1</td>
        <td></td>
    </tr>
    <tr>
        <td>cvm.scale_heavy</td>
        <td>Integer</td>
        <td>1,1,1,1,1</td>
        <td></td>
    </tr>
    <tr>
        <td>cvm.share_light</td>
        <td>Float</td>
        <td>0.04</td>
        <td></td>
    </tr>
    <tr>
        <td>cvm.share_medium</td>
        <td>Float</td>
        <td>0.64</td>
        <td></td>
    </tr>
    <tr>
        <td>cvm.share_heavy</td>
        <td>Integer</td>
        <td>0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="report_section"><b>Report Section</b></a></td>
    </tr>
    <tr>
        <td>Report.exportData</td>
        <td>Boolean</td>
        <td>True</td>
        <td></td>
    </tr>
    <tr>
        <td>Report.iteration</td>
        <td></td>
        <td>3</td>
        <td></td>
    </tr>
    <tr>
        <td>Report.tables</td>
        <td></td>
        <td>taztotap, indivtrips, jointtrips, airporttrips, cbtrips, visitortours, visitortrips, ietrip, commtrip, eetrip, eitrip, tazskim, tapskim, trucktrip</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="trip_table"><b>Trip Table Settings</b></a></td>
    </tr>
    <tr>
        <td>occ3plus.purpose.Work </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Work Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.University </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for University Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.School </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for School Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.Escort </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Escort Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.Shop </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Shop Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.Maintenance </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Maintenance Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.EatingOut </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Eating Out Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.Visiting </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Visiting Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.Discretionary </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Discretionary Purpose</td>
    </tr>
    <tr>
        <td>occ3plus.purpose.WorkBased </td>
        <td>Float</td>
        <td>3.34</td>
        <td>Specify 3+ occupancy multiplier for trip table creation for Discretionary Purpose</td>
    </tr>
    <tr>
        <td colspan="4"><a id="active_transportation"><b>Active Transportation Model Settings</b></a></td>
    </tr>
    <tr>
        <td>active.node.file</td>
        <td></td>
        <td>%project.folder%/input/SANDAG_Bike_NODE.dbf</td>
        <td>Determine which DBF file the model reads to obtain data on nodes in the active transportation network.</td>
    </tr>
    <tr>
        <td>active.node.id</td>
        <td></td>
        <td>NodeLev_ID</td>
        <td>Determines which column in the node file is the unique identifier</td>
    </tr>
    <tr>
        <td>active.node.fieldnames</td>
        <td></td>
        <td>mgra, taz, x, y, tap, signalized</td>
        <td rowspan="2">Together, determine mapping between java SandagBikeNode object fields and node DBF file columns</td>
    </tr>
    <tr>
        <td>active.node.columns</td>
        <td></td>
        <td>MGRA, TAZ, XCOORD, YCOORD, TAP, Signal</td>
    </tr>
    <tr>
        <td>active.edge.file</td>
        <td></td>
        <td>%project.folder%/input/SANDAG_Bike_NET.dbf</td>
        <td>Determines which DBF file the model reads to obtain data on edges in the active transportation network.</td>
    </tr>
    <tr>
        <td>active.edge.anode</td>
        <td></td>
        <td>A</td>
        <td rowspan="2">Determine which columns in the edge DBF contain foreign keys to the unique identifiers of the first and second nodes in the edges.</td>
    </tr>
    <tr>
        <td>active.edge.bnode</td>
        <td></td>
        <td>B</td>
    </tr>
    <tr>
        <td>active.edge.directional</td>
        <td></td>
        <td>false</td>
        <td>Determines whether the edge DBF file contains separate records for edges in the AB and BA directions.</td>
    </tr>
    <tr>
        <td>active.edge.fieldnames</td>
        <td></td>
        <td>functionalClass, distance, gain, bikeClass, lanes, cycleTrack, bikeBlvd, roadsegid</td>
        <td rowspan="3">Together, determine the mapping between java SandagBikeEdge object fields and edge DBF file columns for AB and BA direction</td>
    </tr>
    <tr>
        <td>active.edge.columns.ab</td>
        <td></td>
        <td>Func_Class, Distance, AB_Gain, ABBikeClas, AB_Lanes, Bike2Sep, Bike3Blvd, ROADSEGID</td>
    </tr>
    <tr>
        <td>active.edge.columns.ba</td>
        <td></td>
        <td>Func_Class, Distance, BA_Gain, ABBikeClas, BA_Lanes, Bike2Sep, Bike3Blvd, ROADSEGID</td>
    </tr>
    <tr>
        <td>active.edge.centroid.field</td>
        <td></td>
        <td>functionalClass</td>
        <td rowspan="2">Together, determine which SandagBikeEdge field can be queried to determine if an edge is a centroid connector, and which value corresponds to centroid connectors</td>
    </tr>
    <tr>
        <td>active.edge.centroid.value</td>
        <td></td>
        <td>10</td>
    </tr>
    <tr>
        <td>active.edge.autospermitted.field</td>
        <td></td>
        <td>functionalClass</td>
        <td rowspan="2">Together, determine which SandagBikeEdge field can be queried to determine if an edge is shared by motorized traffic, and which values allow auto travel</td>
    </tr>
    <tr>
        <td>active.edge.autospermitted.values</td>
        <td></td>
        <td>1, 2, 3, 4, 5, 6, 7</td>
    </tr>
    <tr>
        <td>active.sample.distance.breaks</td>
        <td></td>
        <td>99</td>
        <td rowspan="4">Together, customize path alternative sampling algorithm. distance.breaks determines the upper boundary of distance intervals for which the parameters below apply, pathsizes determines the target choice set size,  accounting for path overlap, count.min determines the minimum sample count, and count.max determines the maximum sample count.</td>
    </tr>
    <tr>
        <td>active.sample.pathsizes</td>
        <td></td>
        <td>2</td>
    </tr>
    <tr>
        <td>active.sample.count.min</td>
        <td></td>
        <td>10</td>
    </tr>
    <tr>
        <td>active.sample.count.max</td>
        <td></td>
        <td>100</td>
    </tr>
    <tr>
        <td>active.sample.random.scale.coef</td>
        <td></td>
        <td>0.5</td>
        <td>Determines the variance of the random coefficients in path generation</td>
    </tr>
    <tr>
        <td>active.sample.random.scale.link</td>
        <td></td>
        <td>0.7</td>
        <td>Determines the variance of the random link cost multiplier in path generation</td>
    </tr>
    <tr>
        <td>active.sample.random.seeded</td>
        <td></td>
        <td>true</td>
        <td>Determines whether random link costs should be seeded. True will cause results to be reproducible, while false can be used to evaluate simulation error.</td>
    </tr>
    <tr>
        <td>active.sample.maxcost</td>
        <td></td>
        <td>998</td>
        <td>Determines maximum cost in path search. For any node which is reachable only by a path that exceeds this cost, the path search will not consider paths extending from this node"</td>
    </tr>
    <tr>
        <td>active.maxdist.bike.taz</td>
        <td></td>
        <td>20.0</td>
        <td rowspan="4">Determines maximum distance of bike TAZ-TAZ trips, bike MGRA-MGRA trips, walk MGRA-MGRA trips, and walk MGRA-TAP segments in miles.</td>
    </tr>
    <tr>
        <td>active.maxdist.bike.mgra</td>
        <td></td>
        <td>2.0</td>
    </tr>
    <tr>
        <td>active.maxdist.walk.mgra</td>
        <td></td>
        <td>3.0</td>
    </tr>
    <tr>
        <td>active.maxdist.walk.tap</td>
        <td></td>
        <td>1.0</td>
    </tr>
    <tr>
        <td>active.output.bike</td>
        <td></td>
        <td>%project.folder%/output/</td>
        <td rowspan="2">Determines output directory for writing of bike and walk logsum matrices, network assignments, and path traces.</td>
    </tr>
    <tr>
        <td>active.output.walk</td>
        <td></td>
        <td>%project.folder%/output/</td>
    </tr>
    <tr>
        <td>active.coef.distcla0</td>
        <td></td>
        <td>0.858</td>
        <td rowspan="16">Determine average of random coefficients in bicycle path generation for distance on ordinary streets (in miles), distance on Class I facilities, distance on Class II facilities, distance on Class III facilities, distance on arterials without bike lanes, distance traveling the wrong way, distance on cycle tracks, distance on bike boulevards, elevation gain (in feet), the number of turns, the number of signals (excluding right turns and through junctions), the number of un-signalized left turns from major arterials, the number of un-signalized left turns from minor arterials, the number of un-signalized crossings of major arterials, and the number of un-signalized crossings of minor arterials."</td>
    </tr>
    <tr>
        <td>active.coef.distcla1</td>
        <td></td>
        <td>0.348</td>
    </tr>
    <tr>
        <td>active.coef.distcla2</td>
        <td></td>
        <td>0.544</td>
    </tr>
    <tr>
        <td>active.coef.distcla3</td>
        <td></td>
        <td>0.858</td>
    </tr>
    <tr>
        <td>active.coef.dartne2</td>
        <td></td>
        <td>1.050</td>
    </tr>
    <tr>
        <td>active.coef.dwrongwy</td>
        <td></td>
        <td>3.445</td>
    </tr>
    <tr>
        <td>active.coef.dcyctrac</td>
        <td></td>
        <td>0.424</td>
    </tr>
    <tr>
        <td>active.coef.dbikblvd</td>
        <td></td>
        <td>0.343</td>
    </tr>
    <tr>
        <td>active.coef.nonscenic</td>
        <td></td>
        <td>0.300</td>
    </tr>
    <tr>
        <td>active.coef.gain</td>
        <td></td>
        <td>0.015</td>
    </tr>
    <tr>
        <td>active.coef.turn</td>
        <td></td>
        <td>0.083</td>
    </tr>
    <tr>
        <td>active.coef.signals</td>
        <td></td>
        <td>0.040</td>
    </tr>
    <tr>
        <td>active.coef.unlfrma</td>
        <td></td>
        <td>0.360</td>
    </tr>
    <tr>
        <td>active.coef.unlfrmi</td>
        <td></td>
        <td>0.150</td>
    </tr>
    <tr>
        <td>active.coef.untoma</td>
        <td></td>
        <td>0.480</td>
    </tr>
    <tr>
        <td>active.coef.untomi</td>
        <td></td>
        <td>0.100</td>
    </tr>
    <tr>
        <td>active.coef.distance.walk</td>
        <td></td>
        <td>20.0</td>
        <td rowspan="2">Determine walk path generalized cost coefficients for distance in miles, and elevation gain in feet.</td>
    </tr>
    <tr>
        <td>active.coef.gain.walk</td>
        <td></td>
        <td>0.034</td>
    </tr>
    <tr>
        <td>active.walk.minutes.per.mile</td>
        <td></td>
        <td>20</td>
        <td rowspan="2">Determines inverse speed of walking and biking for estimation of actual time skims.</td>
    </tr>
    <tr>
        <td>active.bike.minutes.per.mile</td>
        <td></td>
        <td>6</td>
    </tr>
    <tr>
        <td>active.micromobility.speed</td>
        <td>Integer</td>
        <td>12</td>
        <td></td>
    </tr>
    <tr>
        <td>active.micromobility.variableCost</td>
        <td>Float</td>
        <td>0.2</td>
        <td></td>
    </tr>
    <tr>
        <td>active.micromobility.fixedCost</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td>active.micromobility.rentalTime</td>
        <td>Integer</td>
        <td>1</td>
        <td></td>
    </tr>
    <tr>
        <td>active.micromobility.constant</td>
        <td>Integer</td>
        <td>60</td>
        <td></td>
    </tr>
    <tr>
        <td>active.micromobility.vot</td>
        <td>Integer</td>
        <td>15</td>
        <td></td>
    </tr>
    <tr>
        <td>micromobility.uec.file</td>
        <td>String</td>
        <td>MicromobilityChoice.xls</td>
        <td></td>
    </tr>
    <tr>
        <td>micromobility.data.page</td>
        <td>Integer</td>
        <td>0</td>
        <td></td>
    </tr>
    <tr>
        <td>micromobility.model.page</td>
        <td>Integer</td>
        <td>1</td>
        <td></td>
    </tr>
    <tr>
        <td>active.trace.origins.taz</td>
        <td></td>
        <td>500, 1000, 1500, 2000, 2500, 3000, 3500, 4000, 4500</td>
        <td rowspan="4">Determine the origin TAZs, MGRAs, and TAPs for which model will trace results of path generation and output node sequences to the disk. If exclusive is true, the model will only run for these origins. If false, the model will run for all origins</td>
    </tr>
    <tr>
        <td>active.trace.origins.mgra</td>
        <td></td>
        <td>1000, 2000, 3000, 4000, 5000, 6000, 7000, 8000, 9000, 10000, 11000, 12000, 13000, 14000, 15000, 16000, 17000, 18000, 19000, 20000</td>
    </tr>
    <tr>
        <td>active.trace.origins.tap</td>
        <td></td>
        <td>1, 3, 5, 7, 8, 9, 15</td>
    </tr>
    <tr>
        <td>active.trace.exclusive</td>
        <td></td>
        <td>false</td>
    </tr>
    <tr>
        <td>active.debug.origin</td>
        <td></td>
        <td>200003500</td>
        <td rowspan="2">Determine the origin and destination node ids for which the model will trace the results of the bicycle path choice UEC calculations.</td>
    </tr>
    <tr>
        <td>active.debug.destination</td>
        <td></td>
        <td>200003601</td>
    </tr>
    <tr>
        <td>active.trace.outputassignmentpaths</td>
        <td></td>
        <td>false</td>
        <td></td>
    </tr>
    <tr>
        <td>path.choice.uec.spreadsheet</td>
        <td></td>
        <td>%project.folder%/uec/BikeTripPathChoice.xls</td>
        <td rowspan="3">Determines the file location, model, and data tabs of the bicycle path choice UEC Excel workbook.</td>
    </tr>
    <tr>
        <td>path.choice.uec.model.sheet</td>
        <td></td>
        <td>1</td>
    </tr>
    <tr>
        <td>path.choice.uec.data.sheet</td>
        <td></td>
        <td>0</td>
    </tr>
    <tr>
        <td>path.choice.max.path.count</td>
        <td></td>
        <td>200</td>
        <td></td>
    </tr>
    <tr>
        <td>btpc.alts.file</td>
        <td></td>
        <td>bike_path_alts.csv</td>
        <td>Determines the location of the file listing the numbers of the bicycle path choice alternatives.</td>
    </tr>
    <tr>
        <td>active.logsum.matrix.file.bike.taz</td>
        <td></td>
        <td>bikeTazLogsum.csv</td>
        <td></td>
    </tr>
    <tr>
        <td>active.logsum.matrix.file.bike.mgra</td>
        <td></td>
        <td>bikeMgraLogsum.csv</td>
        <td rowspan="3">Determine the ouput files for the bike TAZ logsum matrix, bike MGRA logsum matrix, walk MGRA-MGRA logsum matrix, and walk MGRA-TAP logsum matrix.</td>
    </tr>
    <tr>
        <td>active.logsum.matrix.file.walk.mgra</td>
        <td></td>
        <td>walkMgraEquivMinutes.csv</td>
    </tr>
    <tr>
        <td>active.logsum.matrix.file.walk.mgratap</td>
        <td></td>
        <td>walkMgraTapEquivMinutes.csv</td>
    </tr>
    <tr>
        <td>active.bike.write.derived.network</td>
        <td></td>
        <td>true</td>
        <td rowspan="4">Determine whether and to which file the edge, node, and traversal attributes calculated internally in Java should be written for debugging purposes.</td>
    </tr>
    <tr>
        <td>active.bike.derived.network.edges</td>
        <td></td>
        <td>derivedBikeEdges.csv</td>
    </tr>
    <tr>
        <td>active.bike.derived.network.nodes</td>
        <td></td>
        <td>derivedBikeNodes.csv</td>
    </tr>
    <tr>
        <td>active.bike.derived.network.traversals</td>
        <td></td>
        <td>derivedBikeTraversals.csv</td>
    </tr>
    <tr>
        <td>active.assignment.file.bike</td>
        <td></td>
        <td>bikeAssignmentResults.csv</td>
        <td>Determines to which file the results of the bicycle network assignment should be written.</td>
    </tr>
    <tr>
        <td>AtTransitConsistency.xThreshold</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td>AtTransitConsistency.yThreshold</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="summit_settings"><b>Summit Settings</b></a></td>
    </tr>
    <tr>
        <td>summit.output.directory </td>
        <td>String</td>
        <td>output/</td>
        <td>File location for Summit output</td>
    </tr>
    <tr>
        <td>summit.purpose.Work </td>
        <td>Integer</td>
        <td>1</td>
        <td>Specify code for Work Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.University </td>
        <td>Integer</td>
        <td>2</td>
        <td>Specify code for University Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.School </td>
        <td>Integer</td>
        <td>3</td>
        <td>Specify code for School Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.Escort </td>
        <td>Integer</td>
        <td>4</td>
        <td>Specify code for Escort Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.Shop </td>
        <td>Integer</td>
        <td>4</td>
        <td>Specify code for Shop Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.Maintenance </td>
        <td>Integer</td>
        <td>4</td>
        <td>Specify code for Maintenance Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.EatingOut </td>
        <td>Integer</td>
        <td>5</td>
        <td>Specify code for Eating out Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.Visiting </td>
        <td>Integer</td>
        <td>5</td>
        <td>Specify code for Visiting Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.Discretionary </td>
        <td>Integer</td>
        <td>5</td>
        <td>Specify code for Discretionary Purpose</td>
    </tr>
    <tr>
        <td>summit.purpose.WorkBased </td>
        <td>Integer</td>
        <td>6</td>
        <td>Specify code for At-Work Sub Tour Purpose</td>
    </tr>
    <tr>
        <td>summit.filename.1 </td>
        <td>String</td>
        <td>Work</td>
        <td>Specify file name for Work Purpose</td>
    </tr>
    <tr>
        <td>summit.filename.2 </td>
        <td>String</td>
        <td>University</td>
        <td>Specify file name for University Purpose</td>
    </tr>
    <tr>
        <td>summit.filename.3 </td>
        <td>String</td>
        <td>School</td>
        <td>Specify file name for School Purpose</td>
    </tr>
    <tr>
        <td>summit.filename.4 </td>
        <td>String</td>
        <td>Maintenance</td>
        <td>Specify file name for Maintenance Purpose</td>
    </tr>
    <tr>
        <td>summit.filename.5 </td>
        <td>String</td>
        <td>Discretionary</td>
        <td>Specify file name for Discretionary Purpose</td>
    </tr>
    <tr>
        <td>summit.filename.6 </td>
        <td>String</td>
        <td>Workbased</td>
        <td>Specify file name for At-Work Sub tour Purpose</td>
    </tr>
    <tr>
        <td>summit.ivt.file.1 </td>
        <td>Float</td>
        <td>-0.016</td>
        <td>Specify in-vehicle time coefficient for Work Purpose</td>
    </tr>
    <tr>
        <td>summit.ivt.file.2 </td>
        <td>Float</td>
        <td>-0.016</td>
        <td>Specify in-vehicle time coefficient for University Purpose</td>
    </tr>
    <tr>
        <td>summit.ivt.file.3 </td>
        <td>Float</td>
        <td>-0.01</td>
        <td>Specify in-vehicle time coefficient for School Purpose</td>
    </tr>
    <tr>
        <td>summit.ivt.file.4 </td>
        <td>Float</td>
        <td>-0.017</td>
        <td>Specify in-vehicle time coefficient for Maintenance Purpose</td>
    </tr>
    <tr>
        <td>summit.ivt.file.5 </td>
        <td>Float</td>
        <td>-0.015</td>
        <td>Specify in-vehicle time coefficient for Discretionary Purpose</td>
    </tr>
    <tr>
        <td>summit.ivt.file.6 </td>
        <td>Float</td>
        <td>-0.032</td>
        <td>Specify in-vehicle time coefficient for At-work Sub tour Purpose</td>
    </tr>
    <tr>
        <td>summit.modes </td>
        <td>Integer</td>
        <td>26</td>
        <td>Specify number of modes in the model</td>
    </tr>
    <tr>
        <td>summit.mode.array </td>
        <td>String</td>
        <td>0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 0</td>
        <td>Specify mode array; 0 for auto modes/school bus mode, 1 for walk transit, 2 for drive transit modes</td>
    </tr>
    <tr>
        <td>summit.upperEA</td>
        <td>Integer</td>
        <td>3</td>
        <td>Specify upper limit code for Early AM time period</td>
    </tr>
    <tr>
        <td>summit.upperAM </td>
        <td>Integer</td>
        <td>9</td>
        <td>Specify upper limit code for AM time period</td>
    </tr>
    <tr>
        <td>summit.upperMD </td>
        <td>Integer</td>
        <td>22</td>
        <td>Specify upper limit code for Midday time period</td>
    </tr>
    <tr>
        <td>summit.upperPM </td>
        <td>Integer</td>
        <td>29</td>
        <td>Specify upper limit code for PM time period</td>
    </tr>
    <tr>
        <td colspan="4"><a id="taps_creation"><b>TAPs Creation Settings</b></a></td>
    </tr>
    <tr>
        <td>taps.formal.premium.maxDist</td>
        <td>Float</td>
        <td>10.0</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.formal.express.maxDist</td>
        <td>Float</td>
        <td>4.0</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.formal.local.maxDist</td>
        <td>Float</td>
        <td>4.0</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.informal.premium.maxDist</td>
        <td>Float</td>
        <td>4.0</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.informal.express.maxDist</td>
        <td>Float</td>
        <td>2.0</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.informal.local.maxDist</td>
        <td>Float</td>
        <td>2.0</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.premium.modes</td>
        <td>Integer</td>
        <td>4,5,6,7</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.express.modes</td>
        <td>Integer</td>
        <td>8,9</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.local.modes</td>
        <td>Integer</td>
        <td>10</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.skim</td>
        <td>String</td>
        <td>traffic_skims_AM.omx</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.skim.dist</td>
        <td>String</td>
        <td>M_SOV_NT_M_DIST</td>
        <td></td>
    </tr>
    <tr>
        <td>taps.skim.time</td>
        <td>String</td>
        <td>AM_SOV_NT_M_TIME</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="military_adj"><b>Military Adjustment Section</b></a></td>
    </tr>
    <tr>
        <td>RunModel.militaryCtmAdjustment</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="special_event"><b>Special Event Model Settings</b></a></td>
    </tr>
    <tr>
        <td>specialEvent.event.file </td>
        <td>String</td>
        <td>input/specialEvent_eventData.csv</td>
        <td>File location/name of Special event data (MGRA, time starts/ends, attendance, parking cost,  etc.)</td>
    </tr>
    <tr>
        <td>specialEvent.seek </td>
        <td>Boolean</td>
        <td>false</td>
        <td>True or False to seek Special event model</td>
    </tr>
    <tr>
        <td>specialEvent.trace </td>
        <td>Integer</td>
        <td>406</td>
        <td>Specify what zone to trace for Special event model</td>
    </tr>
    <tr>
        <td>specialEvent.partySize.file </td>
        <td>String</td>
        <td>input/specialEvent_partySize.csv</td>
        <td>File location/name of Special event proportions by event type and party size</td>
    </tr>
    <tr>
        <td>specialEvent.income.file </td>
        <td>String</td>
        <td>input/specialEvent_income.csv</td>
        <td>File location/name of Special event proportions by event type and income</td>
    </tr>
    <tr>
        <td>specialEvent.saveUtilsAndProbs </td>
        <td>Boolean</td>
        <td>true</td>
        <td>True of false whether to save utilities and probabilities to output file</td>
    </tr>
    <tr>
        <td>specialEvent.dc.uec.file </td>
        <td>String</td>
        <td>SpecialEventOriginChoice.xls</td>
        <td>File name for Special Event Origin Choice UEC</td>
    </tr>
    <tr>
        <td>specialEvent.dc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Special Event Orgin Choice UEC Data page</td>
    </tr>
    <tr>
        <td>specialEvent.dc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Special Event Orgin Choice UEC utility page</td>
    </tr>
    <tr>
        <td>specialEvent.dc.size.page </td>
        <td>Integer</td>
        <td>2</td>
        <td>Special Event Orgin Choice UEC size terms page</td>
    </tr>
    <tr>
        <td>specialEvent.trip.mc.uec.file </td>
        <td>String</td>
        <td>SpecialEventTripModeChoice.xls</td>
        <td>File name for Special Event Trip Mode Choice UEC</td>
    </tr>
    <tr>
        <td>specialEvent.trip.mc.data.page </td>
        <td>Integer</td>
        <td>0</td>
        <td>Special Event Trip Mode Choice UEC data page</td>
    </tr>
    <tr>
        <td>specialEvent.trip.mc.model.page </td>
        <td>Integer</td>
        <td>1</td>
        <td>Special Event Trip Mode Choice UEC utility page</td>
    </tr>
    <tr>
        <td>specialEvent.tour.output.file </td>
        <td>String</td>
        <td>output/specialEventTours.csv</td>
        <td>File location/name for special event tours output file</td>
    </tr>
    <tr>
        <td> specialEvent.trip.output.file </td>
        <td>String</td>
        <td>output/specialEventTrips.csv</td>
        <td>File location/name for special event trips output file</td>
    </tr>
    <tr>
        <td>specialEvent.results.autoTripMatrix</td>
        <td>String</td>
        <td>output/autoSpecialEventTrips</td>
        <td></td>
    </tr>
    <tr>
        <td>specialEvent.results.nMotTripMatrix</td>
        <td>String</td>
        <td>output/nmotSpecialEventTrips</td>
        <td></td>
    </tr>
    <tr>
        <td>specialEvent.results.tranTripMatrix</td>
        <td>String</td>
        <td>output/tranSpecialEventTrips</td>
        <td></td>
    </tr>
    <tr>
        <td>specialEvent.results.othrTripMatrix</td>
        <td>String</td>
        <td>output/othrSpecialEventTrips</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="transit_shed"><b>Transit Shed Properties</a></b></td>
    </tr>
    <tr>
        <td>RunModel.skipTransitShed</td>
        <td>Boolean</td>
        <td>true</td>
        <td></td>
    </tr>
    <tr>
        <td>transitShed.threshold</td>
        <td>Integer</td>
        <td>30</td>
        <td></td>
    </tr>
    <tr>
        <td>transitShed.TOD</td>
        <td>String</td>
        <td>AM</td>
        <td></td>
    </tr>
    <tr>
        <td>transitShed.walkTransitTimeComponents</td>
        <td>String</td>
        <td>walkAccTime,walkEgrTime,walkAuxTime,1stWaitTime,xferWaitTime,IVTime</td>
        <td></td>
    </tr>
    <tr>
        <td>transitShed.driveTransitTimeComponents</td>
        <td>String</td>
        <td>drvAccTime,walkEgrTime,walkAuxTime,1stWaitTime,xferWaitTime,IVTime</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="smart_signal"><b>Smart Signal Properties</b></a></td>
    </tr>
    <tr>
        <td>smartSignal.factor.LC</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td>smartSignal.factor.MA</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td>smartSignal.factor.PA</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="atdm"><b>ATDM Properties</b></a></td>
    </tr>
    <tr>
        <td>atdm.factor</td>
        <td>Float</td>
        <td>1.0</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="local_drive"><b>Local Drive Run Settings</b></a></td>
    </tr>
    <tr>
        <td>RunModel.FileMask.Download</td>
        <td>String</td>
        <td>output,report,sql,logFiles</td>
        <td></td>
    </tr>
    <tr>
        <td>RunModel.FileMask.Upload</td>
        <td>String</td>
        <td>application,bin,input_truck,uec,output\iter*,output\*_1.csv,output\*_2.csv</td>
        <td></td>
    </tr>
    <tr>
        <td colspan="4"><a id="visualizer"><b>Visualizer Settings</b><br><i>Run once after feedback loops</i></a></td>
    </tr>
    <tr>
        <td>visualizer.reference.path</td>
        <td>String</td>
        <td>T:\\RTP\\2020RP_Fed\\final\\abm_runs\\2016</td>
        <td>specify base (no-build) scenario directory to compare the current (build) scenario with </td>
    </tr>
    <tr>
        <td>visualizer.output</td>
        <td>String</td>
        <td>SANDAG_Dashboard</td>
        <td>specify visualizer output file name</td>
    </tr>
    <tr>
        <td>visualizer.reference.label</td>
        <td>String</td>
        <td>REFERENCE</td>
        <td>specify base scenario label in the visualizer</td>
    </tr>
    <tr>
        <td>visualizer.build.label</td>
        <td>String</td>
        <td>SDABM</td>
        <td>specify current (build) scenario label in the visualizer</td>
    </tr>
</table>

<a href="#top">Go To Top</a>

[Next Section: Input Files](input-files)