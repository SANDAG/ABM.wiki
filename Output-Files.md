The table below contains brief descriptions of the output files from the SANDAG travel model. Click on file names for more details on all variables in each input file. Navigate to <a href="#output-files-data-dictionary">Output Files Data Dictionary</a> to browse through all input files and their respective attribute details.

### Output Files Contents
* <a href="#skims">Skims</a>
* <a href="#demand_outputs">Demand Outputs</a>
* <a href="#demand_matrices">Demand Matrices</a>
* <a href="#other">Other</a>

<table>
	<tr>
		<th>File Name</th>
		<th>Description</th>
		<th>File Type</th>
	</tr>
	<tr>
		<td colspan="3"><a id="skims"><b>Skims</b></a></td>
	</tr>
	<tr>
		<td><a href="#auto-skim-by-time-period">traffic_skims_[tod].omx</a></td>
		<td>Highway Impedance matrices for 5 time periods (tod = EA, AM, MD, PM,EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#transit-skim">transit_skims.omx</a></td>
		<td>Transit Impedance matrix</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-skims-by-classes-for-toll">Imp[truck_class][toll_class]_MD_DU.txt</a></td>
		<td>Mid-day commercial vehicle skims for 3 truck classes (truck_class = LHD, MHD, HHD) and 2 toll classes (toll_class = Toll, Non-Toll)</td>
		<td>TXT</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-distance-skim">Impldt_MD_Dist.txt</a></td>
		<td></td>
		<td>TXT</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-time-skim">Impldt_MD_Time.txt</a></td>
		<td></td>
		<td>TXT</td>
	</tr>
	<tr>
		<td colspan="3"><a id="demand_outputs"><b>Demand Outputs</b></a></td>
	</tr>
	<tr>
		<td><a href="#auto-ownership-output">aoResults_pre.csv</a></td>
		<td>Pre-Auto-ownership output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#auto-ownership-output">aoResults.csv</a></td>
		<td>Post-Auto-ownership output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#work-and-school-location-output">wsLocResults_[iteration].csv</a></td>
		<td>Work and school location output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#household-data-output">householdData_[iteration].csv</a></td>
		<td>Household output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#person-data-output">personData_[iteration].csv</a></td>
		<td>Person output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#individual-tour-data-output">indivTourData_[iteration].csv</a></td>
		<td>Individual tour output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#joint-tour-data-output">jointTourData_[iteration].csv</a></td>
		<td>Joint tour output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#individual-trip-data-output">indivTripData_[iteration].csv</a></td>
		<td>Individual trip output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#joint-trip-data-output">jointTripData_[iteration].csv</a></td>
		<td>Joint trip output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#airport-data-output">airport_out.CBX.csv</a></td>
		<td>CBX airport model data list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#airport-data-output">airport_out.SAN.csv</a></td>
		<td>SAN airport model data list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#cross-border-tour-data">crossBorderTours.csv</a></td>
		<td>Cross border tour list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#cross-border-trip-data">CrossBorderTrips.csv</a></td>
		<td>Cross border trip list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#visitor-tour-data">visitorTours.csv</a></td>
		<td>Visitor tour list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#visitor-trip-data">visitorTrips.csv</a></td>
		<td>Visitor trip list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#internal-external-trip-data">internalExternalTrips.csv</a></td>
		<td>Internal External trip list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#tnc-vehicle-trip-data">TNCTrips.csv</a></td>
		<td>TNC trips with routing information</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#household-autonomous-vehicle-trip-data">householdAVTrips</a></td>
		<td>Household autonomous vehicle trips</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-trips">Gen and trip sum.csv</a></td>
		<td>Commercial vehicle trips</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#bicycle-mgra-logsum-calculations">bikeMgraLogsum.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#bicycle-taz-logsum-calculations">bikeTazLogsum.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#number-of-vehicles-in-cbd-by-mgra">CBDByMGRA_Vehicles.csv</a></td>
		<td>Number of vehicles of each MGRA in CBD, by 5 time periods </td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#number-of-park-and-ride-vehicles-by-tap">PNRByTAP_Vehicles.csv</a></td>
		<td>Park and Ride by each TAP, and by 5 time period</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#parking-cost-by-mgra">mgraParkingCost.csv</a></td>
		<td>Weighted average parking cost of each MGRA</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td colspan="3"><a id="demand_matrices"><b>Demand Matrices</b></a></td>
	</tr>
	<tr>
		<td><a href="#residential-auto-trips-matrix">autoTrips_[tod]_[vot].omx</a></td>
		<td>Residential Auto Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV) and three value of time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#residential-transit-trips-matrix">tranTrips_[tod].omx</a></td>
		<td>Residential Transit Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#residential-non-motorized-trips-matrix">nmotTrips_[tod].omx</a></td>
		<td>Residential Non-motorized Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#residential-other-trips-matrix">othrTrips_[tod].omx</a></td>
		<td>Residential Other Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-auto-trips-matrix">autoAirportTrips.CBX_[tod]_[vot].omx</a></td>
		<td>Output CBX airport auto trip tables 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-transit-trips-matrix">TranAirportTrips.CBX_[tod].omx</a></td>
		<td>Output CBX airport transit trip tables for 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-non-motorized-trips-matrix">NmotAirportTrips.CBX_[tod].omx</td>
		<td>Output CBX airport non-motorized trip tables for 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-other-trips-matrix">OthrAirportTrips.CBX_[tod].omx</a></td>
		<td>Output CBX airport other trip tables for 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-auto-trips-matrix">autoAirportTrips.SAN_[tod]_[vot].omx</a></td>
		<td>Output SAN airport auto trip tables 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-transit-trips-matrix">TranAirportTrips.SAN_[tod].omx</a></td>
		<td>Output SAN airport transit trip tables for 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-non-motorized-trips-matrix">NmotAirportTrips.SAN_[tod].omx</a></td>
		<td>Output SAN airport non-motorized trip tables for 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#airport-other-trips-matrix">OthrAirportTrips.SAN_[tod].omx</a></td>
		<td>Output SAN airport other trip tables for 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#cross-border-auto-trips-matrix">autoCrossBorderTrips_[tod]_[vot].omx</td>
		<td>Output Cross Border auto trip tables by 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#cross-border-transit-trips-matrix">TranCrossBorderTrips_[tod].omx</a></td>
		<td>Output Cross Border transit trip tables for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#cross-border-non-motorized-trips-matrix">NmotCrossBorderTrips_[tod].omx</a></td>
		<td>Output Cross Border non-motorized trip tables for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#cross-border-other-trips-matrix">OthrCrossBorderTrips_[tod].omx</a></td>
		<td>Output Cross Border other trip tables for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#visitor-auto-trips-matrix">autoVisitorTrips_[tod]_[vot].omx</a></td>
		<td>Output Visitor auto trip tables by 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high). </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#visitor-transit-trips-matrix">TranVisitorTrips_[tod].omx</a></td>
		<td>Output Visitor transit trip tables for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#visitor-non-motorized-trips-matrix">NmotVisitorTrips_[tod].omx</a></td>
		<td>Output Visitor non-motorized trip tables for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#visitor-other-trips-matrix">OthrVisitorTrips_[tod].omx</a></td>
		<td>Output Visitor other trip tables for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#internal-external-auto-trips-matrix">AutoInternalExternalTrips_[tod]_[vot].omx</a></td>
		<td>Output Internal External auto trip tables for 5 time periods: XX= EA, AM, MD, PM, EV. </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#internal-external-transit-trips-matrix">TranInternalExternalTrips_[tod]_[vot].omx</a></td>
		<td>Output Internal External transit trip tables for 5 time periods: XX= EA, AM, MD, PM, EV. </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#internal-external-non-motorized-trips-matrix">NmotInternalExternalTrips_[tod]_[vot].omx</a></td>
		<td>Output Internal External non-motorized trip tables for 5 time periods: XX= EA, AM, MD, PM, EV. </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#internal-external-other-trips-matrix">OthrInternalExternalTrips_[tod]_[vot].omx</a></td>
		<td>Output Internal External other trip tables for 5 time periods: XX= EA, AM, MD, PM, EV. </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#tnc-vehicle-trips-matrix">TNCVehicleTrips_[tod].omx</a></td>
		<td>Output TNC demand from the TNC fleet model by 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#empty-autonomous-vehicle-trips-matrix">emptyAVTrips.omx</a></td>
		<td>Empty autonomous vehicle demand</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td><a href="#total-vehicle-trips-assigned-to-the-highway-network-by-time-of-day">trip_[tod].omx</a></td>
		<td>Total Trip tables to assign to the highway network by 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td colspan="3"><a id="other"><b>Other</b></a></td>
	</tr>
	<tr>
		<td><a href="#transponder">transponderModelAccessibilities.csv</a></td>
		<td>Accessibility output file from transponder ownership model</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>Hwyload_sid1.shp</td>
		<td></td>
		<td>SHP</td>
	</tr>
	<tr>
		<td><a href="#transit-lines-per-tap">tapLines.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-model-taz-data">Temp_tazdata_cvm.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>EMFAC2017-SANDAG-[YEAR]-[SERVER]-[SEASON]-[YEAR]-sb375.xls</td>
		<td>The output emission result form EMFAC2017</td>
		<td>XLS</td>
	</tr>
	<tr>
		<td>EMFAC2017-SANDAG-[YEAR]-[SERVER]-[SEASON]-[YEAR]-sb375_sb375_[DATESTAMP].xls</td>
		<td>The output emission result form EMFAC2017</td>
		<td>XLS</td>
	</tr>
	<tr>
		<td>ShadowPricingOutput_school_10.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>ShadowPricingOutput_work_10.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-trip-generation-tables-by-actor-type">Trip_[actor type]_[tod].csv</a></td>
		<td><b><i>FILL IN DESCRIPTION HERE</i></b> ... by 7 actor types (actor type = FA, GO, IN, RE, SV, TH, WH) and 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#commercial-vehicle-trip-generation-table">TripMatrices.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#mgra-equivalent-walk-time-minutes">walkMgraEquivMinutes.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#mgra-and-tap-equivalent-walk-minutes">walkMgraTapEquivMinutes.csv</a></td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#micro_mgra_equiv">microMgraEquivMinutes.csv</a></td>
		<td>Output file from the micro-mobility/transit generalized cost calculator</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td><a href="#micro_mgra_tap_equiv">microMgraTapEquivMinutes.csv</a></td>
		<td>Output file from the micro-mobility/transit generalized cost calculator</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

## Output Files Data Dictionary

<a id="auto_skim"></a>
### Auto Skim by Time Period
### `TRAFFIC_SKIMS_<TIME_PERIOD>.OMX`
*where TIME_PERIOD = EA (Early AM), AM (AM Peak), MD (Midday), PM (PM Peak), EV (Evening)*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_GENCOST</td>
		<td>Total generalized cost</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_TIME</td>
		<td>Travel time for evaluation of volume-delay functions</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_DIST</td>
		<td>Travel distance</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_REL</td>
		<td></td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_TOLLCOST</td>
		<td>Total toll cost (only for TOLL traffic classes)</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_TOLLDIST</td>
		<td>Total distance on toll facilities (only for TOLL traffic classes)</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_MLCOST</td>
		<td>Total cost for managed lane facilities (only for TOLL traffic classes)</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;traffic_class&gt;&lt;vot&gt;_HOVDIST</td>
		<td>Distance on HOV facilities (only for HOV traffic classes)</td>
	</tr>
	<tr>
		<td colspan="2">
			<i>
				*traffic_class = SOVGP, SOVTOLL, HOV2GP, HOV2HOV, HOV2TOLL, HOV3GP. HOV3HOV, HOV3TOLL, TRKHGP, TRKHTOLL, TRKMGP, TRKMTOLL, TRKLGP, TRKLTOLL<br>
				vot = L (low), M (medium), and H (high)
			</i>
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="transit_skim"></a>
### Transit Skim
### `TRANSIT_SKIMS.OMX`

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_GENCOST</td>
		<td>Total generalized cost which includes perception factors from assignment</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_FIRSTWAIT</td>
		<td>actual wait time at initial boarding point</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_XFERWAIT</td>
		<td>actual wait time at all transfer boarding points</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_TOTALWAIT</td>
		<td>total actual wait time</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_FARE</td>
		<td>fare paid</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_XFERS</td>
		<td>number of transfers</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_ACCWALK</td>
		<td>access actual walk time prior to initial boarding</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_EGRWALK</td>
		<td>egress actial walk time after final alighting</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_TOTALWALK</td>
		<td>total actual walk time</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_TOTALIVTT</td>
		<td>Total actual in-vehicle travel time</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_&lt;transit_class&gt;_DWELLTIME</td>
		<td>Total dwell time at stops</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_BUS_DIST</td>
		<td>Distance travel in-vehicle</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ALL_BUSIVTT</td>
		<td>actual in-vehicle travel time on local bus mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL LRTIVTT</td>
		<td>actual in-vehicle travel time on LRT mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _CMRIVTT</td>
		<td>actual in-vehicle travel time on commuter rail mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _EXPIVTT</td>
		<td>actual in-vehicle travel time on express bus mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _LTDEXPIVTT</td>
		<td>actual in-vehicle travel time on premium bus mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL_BRTREDIVTT</td>
		<td>actual in-vehicle travel time on red BRT mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _BRTYELIVTT</td>
		<td>actual in-vehicle travel time on yellow BRT mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _BUSDIST</td>
		<td>distance travel in-vehicle on local bus mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _LRTDIST</td>
		<td>distance travel in-vehicle on LRT mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _CMRDIST</td>
		<td>distance travel in-vehicle on commuter rail mode</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _EXPDIST</td>
		<td>distance travel in-vehicle on express/premium bus modes</td>
	</tr>
	<tr>
		<td>&lt;time_period&gt;_ ALL _BRTDIST</td>
		<td>distance travel in-vehicle BRT mode</td>
	</tr>
	<tr>
		<td colspan="2">
			<i>
				*time period = EA, AM, MD, PM, EV<br>
				transit_class = BUS, ALLPEN, ALL
			</i>
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="comm_veh_toll"></a>
### Commercial Vehicle Skims by Classes for Toll
### `IMP*HD<TOLL_CLASS>_MD_DU.TXT` 
*where \*HD = LHD, MHD, HHD, and TOLL_CLASS = T (Toll) and N (Non-TOLL)*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="comm_veh_skim_dist"></a>
### Commercial Vehicle Distance Skim
### `IMPLDT_MD_DIST.TXT`

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="comm_veh_skim_time"></a>
### Commercial Vehicle Time Skim
### `IMPLDT_MD_TIME.TXT`

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="auto_owner"></a>
### Auto Ownership Output
### `AORESULTS_PRE.CSV` and `AORESULTS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>HHID</td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>AO</td>
		<td>
			Auto ownership category:<br>
			0 = 0 autos<br>
			1 = 1 auto<br>
			2 = 2 autos<br>
			3 = 3 autos<br>
			4 = 4+ autos
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="work_school_location"></a>
### Work and School Location Output
### `WSLOCRESULTS_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>HHID </td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>homeMGRA </td>
		<td>Home MGRA zone</td>
	</tr>
	<tr>
		<td>income </td>
		<td>Household income</td>
	</tr>
	<tr>
		<td>personID </td>
		<td>Unique person ID</td>
	</tr>
	<tr>
		<td>personNum </td>
		<td>Person number in household</td>
	</tr>
	<tr>
		<td>personType</td>
		<td>
			Person type:<br>
			1 = Full-time worker<br>
			2 = Part-time worker<br>
			3 = University student<br>
			4 = Non-working adult<br>
			5 = Non-working senior<br>
			6 = Driving age student<br>
			7 = Pre-driving student<br>
			8 = Pre-school
		</td>
	</tr>
	<tr>
		<td>personAge</td>
		<td>Age of person</td>
	</tr>
	<tr>
		<td>Employment Category</td>
		<td>
			Employment category:<br>
			1 = Working Full Time worker<br>
			2 = Working Part Time workers, university student workers, and driving age student workers<br>
			3 = Non-working university students, non-workers, and driving age student workers<br>
			4 = Non-working pre-driving and preschool students
		</td>
	</tr>
	<tr>
		<td>StudentCategory</td>
		<td>
			Student category:<br>
			1 = Preschool and K-12<br>
			2 = University/College<br>
			3 = Non-Student (Workers/Non-Workers)
		</td>
	</tr>
	<tr>
		<td>WorkSegment</td>
		<td>
			Work segment = Work Occupation Category:<br>
			-1 = non-worker<br>
			0 = Management Business Science and Arts Labor<br>
			1 = Services Labor<br>
			2 = Sales and Office Labor<br>
			3 = Natural Resources Construction and Maintenance Labor<br>
			4 = Production Transportation and Material Moving Labor<br>
			5 = Military Labor<br>
			99999 = Work-at-Home
		</td>
	</tr>
	<tr>
		<td>SchoolSegment</td>
		<td>
			School Segment = School District:<br>
			-1 = Non-Student<br>
			0 – 56 = School District<br>
			88888 = home schooling
		</td>
	</tr>
	<tr>
		<td>WorkLocation</td>
		<td>
			Work location MGRA<br>
			-1 = Non-Worker<br>
			99999 = Work-at-Home
		</td>
	</tr>
	<tr>
		<td>WorkLocationDistance</td>
		<td>Distance from home to work location</td>
	</tr>
	<tr>
		<td>WorkLocationLogsum</td>
		<td>Work location logsum</td>
	</tr>
	<tr>
		<td>SchoolLocation</td>
		<td>
			School Location MGRA:<br>
			-1 = non-student<br>
			88888 = home schooling
		</td>
	</tr>
	<tr>
		<td>SchoolLocationDistance</td>
		<td>Distance from home to school location</td>
	</tr>
	<tr>
		<td>SchoolLocationLogsum</td>
		<td>School location logsum</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="household_data"></a>
### Household Data Output
### `HOUSEHOLDDATA_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id</td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>home_mgra</td>
		<td>Home MGRA zone</td>
	</tr>
	<tr>
		<td>income</td>
		<td>Household income</td>
	</tr>
	<tr>
		<td>HVs</td>
		<td>
			Household human-driven vehicle (HV) ownership:<br>
			0 = 0 HV<br>
			1 = 1 HV<br>
			2 = 2 HVs<br>
			3 = 3 HVs<br>
			4 = 4+ HVs
		</td>
	</tr>
	<tr>
		<td>AVs</td>
		<td>
			Household autonomous vehicle (AV) ownership:<br>
			0 = 0 AV<br>
			1 = 1 AV<br>
			2 = 2 AVs<br>
			3 = 3 AVs<br>
			4 = 4+ AVs
		</td>
	</tr>
	<tr>
		<td>transponder</td>
		<td>
			Transponder ownership:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>cdap_pattern</td>
		<td>Coordinated daily activity pattern. See model specification document for the different patterns</td>
	</tr>
	<tr>
		<td>out_escort_choice</td>
		<td>
			Outbound escort choice:<br>
			0 = No outbound escort<br>
			1-157 = Escort choice with 3 kids, 2 chauffeurs, and 2 escort type <br>
		</td>
	</tr>
	<tr>
		<td>inb_escort_choice</td>
		<td>
			Inbound escort choice:<br>
			0 = No inbound escort<br>
			1-157 = Escort choice with 3 kids, 2 chauffeurs, and 2 escort type
		</td>
	</tr>
	<tr>
		<td>jtf_choice</td>
		<td>Joint Tour frequency choice (150 choices with 5 purposes on first tour, 5 purposes on 2nd tour (with possible no 2nd tours for some people), 3 party types (adult only, children only, adult/children combined) on first tour, and 3 party types on second tour</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="person_data"></a>
### Person Data Output
### `PERSONDATA_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id </td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>person_id </td>
		<td>Unique Person ID</td>
	</tr>
	<tr>
		<td>person_num </td>
		<td>Person number in household</td>
	</tr>
	<tr>
		<td>age </td>
		<td>Age of person</td>
	</tr>
	<tr>
		<td>gender </td>
		<td>Gender of person: f = female, m = male</td>
	</tr>
	<tr>
		<td>type</td>
		<td>
			Person type:<br>
			Child too young for school<br>
			Full-time worker<br>
			Non-worker<br>
			Part-time worker<br>
			Retired<br>
			Student of driving age<br>
			Student of non-driving age<br>
			University student
		</td>
	</tr>
	<tr>
		<td>value_of_time</td>
		<td>Value of time: set to 0 for now</td>
	</tr>
	<tr>
		<td>activity_pattern</td>
		<td>
			Activity pattern:<br>
			H = Home<br>
			M = Mandatory<br>
			N = Non-mandatory
		</td>
	</tr>
	<tr>
		<td>imf_choice</td>
		<td>
			Individual mandatory tour frequency choice:<br>
			0 = No mandatory tours<br>
			1 = 1 work tour<br>
			2 = 2+ work tours<br>
			3 = 1 school tour<br>
			4 = 2+ school tours<br>
			5 = 1 work, 1 school tour
		</td>
	</tr>
	<tr>
		<td>inmf_choice</td>
		<td>
			Individual non-mandatory tour frequency choice:<br> 
			0 = NO non-mandatory tours<br>
			1 through 197 = number of non-mandatory tours by different non-mandatory tour frequency combinations: see individualnonmandatorytourfrequencyalternatives.csv in the UEC folder
		</td>
	</tr>
	<tr>
		<td>fp_choice</td>
		<td>
			Free Parking choice:<br>
			-1 = no parking<br>
			1 = Free parking<br>
			2 = Paid parking<br>
			3 = Reimbursed parking
		</td>
	</tr>
	<tr>
		<td>reimb_pct</td>
		<td>Percentage of parking reimbursed</td>
	</tr>
	<tr>
		<td>tele_choice</td>
		<td>
			Tele commute choice:<br>
			-1 = Not a worker<br>
			0 = No telecommute<br>
			1 = 1 day a week<br>
			2 = 2-3 days a week<br>
			3 = 4 days a week<br>
			9 = Permanent work from home
		</td>
	</tr>
	<tr>
		<td>ie_choice</td>
		<td>
			Internal-external trip choice:<br>
			1 = No<br>
			2 = Yes
		</td>
	</tr>
	<tr>
		<td>timeFactorWork</td>
		<td></td>
	</tr>
	<tr>
		<td>timeFactorNonWork</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="individual_tour"></a>
### Individual Tour Data Output
### `INDIVTOURDATA_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id</td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>person_id</td>
		<td>Unique Person ID</td>
	</tr>
	<tr>
		<td>person_num</td>
		<td>Person number in household</td>
	</tr>
	<tr>
		<td>person_type</td>
		<td>
			Person type:<br>
			1 = full time worker<br>
			2 = part time worker<br>
			3 = university student<br>
			4 = non-working adult<br>
			5 = retiree<br>
			6 = driving age school children<br>
			7 = pre-driving age school children<br>
			8 = pre-school children
		</td>
	</tr>
	<tr>
		<td>tour_id</td>
		<td>Tour ID for household and person</td>
	</tr>
	<tr>
		<td>tour_category</td>
		<td>
			Tour category:<br>
			AT_WORK<br>
			INDIVIDUAL_NON_MANDATORY<br>
			INDIVIDUAL_MANDATORY
		</td>
	</tr>
	<tr>
		<td>tour_purpose</td>
		<td>
			Tour purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based
		</td>
	</tr>
	<tr>
		<td>orig_mgra</td>
		<td>Original MGRA of tour</td>
	</tr>
	<tr>
		<td>dest_mgra</td>
		<td>Destination MGRA of tour</td>
	</tr>
	<tr>
		<td>start_period</td>
		<td>
			Start Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>end_period</td>
		<td>
			End Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>tour_mode</td>
		<td>
			Tour Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the tour:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>tour_distance</td>
		<td>Tour distance</td>
	</tr>
	<tr>
		<td>atwork_freq</td>
		<td>
			At-work sub tour frequency:<br>
			0 = Not on a work tour<br>
			1 = On a work tour with no sub tours<br>
			2 = On a work tour with one eat out sub-tour<br>
			3 = On a work tour with one business sub tour<br>
			4 = On a work tour with one other sub tour<br>
			5 = On a work tour with two business sub tours<br>
			6 = On a work tour with two other sub tours<br>
			7 = On a work tour with a combination of business/eat-out/other sub tours
		</td>
	</tr>
	<tr>
		<td>num_ob_stops </td>
		<td>Number of outbound stops (0, 1, 2, 3+)</td>
	</tr>
	<tr>
		<td>num_ib_stops </td>
		<td>Number of inbound stops (0, 1, 2, 3+)</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
	<tr>
		<td>util_1 through util_13</td>
		<td>Utility for each tour mode (see tour mode for codes)</td>
	</tr>
	<tr>
		<td>prob_1 through prob_13</td>
		<td>Probability for each tour mode (see tour mode for codes)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="joint_tour"></a>
### Joint Tour Data Output
### `JOINTTOURDATA_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id</td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>tour_id</td>
		<td>Tour ID for household and person</td>
	</tr>
	<tr>
		<td>tour_category</td>
		<td>
			Tour category:<br>
			AT_WORK<br>
			INDIVIDUAL_NON_MANDATORY<br>
			INDIVIDUAL_MANDATORY
		</td>
	</tr>
	<tr>
		<td>tour_purpose</td>
		<td>
			Tour purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based
		</td>
	</tr>
	<tr>
		<td>tour_composition</td>
		<td>
			Tour composition:<br>
			1 = Adults only<br>
			2 = Children only<br>
			3 = Adults and children
		</td>
	</tr>
	<tr>
		<td>tour_participants</td>
		<td>Listing of person numbers participating on the joint tour</td>
	</tr>
	<tr>
		<td>orig_mgra</td>
		<td>Original MGRA of tour</td>
	</tr>
	<tr>
		<td>dest_mgra</td>
		<td>Destination MGRA of tour</td>
	</tr>
	<tr>
		<td>start_period</td>
		<td>
			Start Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>end_period</td>
		<td>
			End Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>tour_mode</td>
		<td>
			Tour Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the tour:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>tour_distance</td>
		<td>Tour distance</td>
	</tr>
	<tr>
		<td>num_ob_stops </td>
		<td>Number of outbound stops (0, 1, 2, 3+)</td>
	</tr>
	<tr>
		<td>num_ib_stops </td>
		<td>Number of inbound stops (0, 1, 2, 3+)</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
	<tr>
		<td>util_1 through util_13</td>
		<td>Utility for each tour mode (see tour mode for codes)</td>
	</tr>
	<tr>
		<td>prob_1 through prob_13</td>
		<td>Probability for each tour mode (see tour mode for codes)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="individual_trip"></a>
### Individual Trip Data Output
### `INDIVTRIPDATA_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id </td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>person_id </td>
		<td>Unique Person ID</td>
	</tr>
	<tr>
		<td>person_num </td>
		<td>Person number in household</td>
	</tr>
	<tr>
		<td>tour_id </td>
		<td>Tour ID for household and person</td>
	</tr>
	<tr>
		<td>stop_id</td>
		<td>Stop ID on tour</td>
	</tr>
	<tr>
		<td>Inbound</td>
		<td>
			Boolean for whether stop is inbound:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>tour_purpose</td>
		<td>
			Tour purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based
		</td>
	</tr>
	<tr>
		<td>orig_purpose</td>
		<td>
			Origin Trip Purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based<br>
			Work related
		</td>
	</tr>
	<tr>
		<td>dest_purpose</td>
		<td>
			Destination Trip Purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based<br>
			Work related
		</td>
	</tr>
	<tr>
		<td>orig_mgra</td>
		<td>Original MGRA of trip</td>
	</tr>
	<tr>
		<td>dest_mgra</td>
		<td>Destination MGRA of trip</td>
	</tr>
	<tr>
		<td>parking_mgra</td>
		<td>Parking MGRA of trip</td>
	</tr>
	<tr>
		<td>stop_period</td>
		<td>
			Stop Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>trip_mode</td>
		<td>
			Trip Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the trip:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>trip_board_tap</td>
		<td>Trip boarding Transit Access Point</td>
	</tr>
	<tr>
		<td>trip_alight_tap</td>
		<td>Trip alighting Transit Access Point</td>
	</tr>
	<tr>
		<td>set</td>
		<td>
			-1 = not transit trip<br>
			0 = local bus<br>
			1 = premium transit<br>
			2 = all penalty
		</td>
	</tr>
	<tr>
		<td>tour_mode</td>
		<td>
			Tour Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>driver_pnum</td>
		<td>Driver person number</td>
	</tr>
	<tr>
		<td>orig_escort_stoptype</td>
		<td>Origin escort stop type</td>
	</tr>
	<tr>
		<td>orig_escortee_pnum</td>
		<td>Origin escortee person number</td>
	</tr>
	<tr>
		<td>dest_escort_stoptype</td>
		<td>Destination escort stop type</td>
	</tr>
	<tr>
		<td>dest_escortee_pnum</td>
		<td>Destination escortee person number</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
	<tr>
		<td>transponder_avail</td>
		<td>
			Transponder availability for the trip:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>micro_walkMode</td>
		<td>
			Micro-mobility choice on walk mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode 
		</td>
	</tr>
	<tr>
		<td>micro_trnAcc</td>
		<td>
			Micro-mobility choice on transit access mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode 
		</td>
	</tr>
	<tr>
		<td>micro_trnEqr</td>
		<td>
			Micro-mobility choice on transit egress mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="joint_trip"></a>
### Joint Trip Data Output
### `JOINTTRIPDATA_<<ITERATION>>.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id</td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>tour_id</td>
		<td>Tour ID for household and person</td>
	</tr>
	<tr>
		<td>stop_id</td>
		<td>Stop ID on tour</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>
			Boolean for whether stop is inbound:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>tour_purpose</td>
		<td>
			Tour purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based
		</td>
	</tr>
	<tr>
		<td>orig_purpose</td>
		<td>
			Origin Trip Purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based<br>
			Work related
		</td>
	</tr>
	<tr>
		<td>dest_purpose</td>
		<td>
			Destination Trip Purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based<br>
			Work related
		</td>
	</tr>
	<tr>
		<td>orig_mgra</td>
		<td>Original MGRA of trip</td>
	</tr>
	<tr>
		<td>dest_mgra</td>
		<td>Destination MGRA of trip</td>
	</tr>
	<tr>
		<td>parking_mgra</td>
		<td>Parking MGRA of trip</td>
	</tr>
	<tr>
		<td>stop_period</td>
		<td>
			Stop Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>trip_mode</td>
		<td>
			Trip Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the trip<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>num_participants</td>
		<td>Number of participants on joint trip</td>
	</tr>
	<tr>
		<td>trip_board_tap</td>
		<td>Trip boarding Transit Access Point</td>
	</tr>
	<tr>
		<td>trip_alight_tap</td>
		<td>Trip alighting Transit Access Point</td>
	</tr>
	<tr>
		<td>Set</td>
		<td>
			-1 = not transit trip<br>
			0 = local bus<br>
			1 = premium transit<br>
			2 = all penalty
		</td>
	</tr>
	<tr>
		<td>tour_mode</td>
		<td>
			Tour Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
	<tr>
		<td>transponder_avail</td>
		<td>
			Transponder availability for the trip:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>micro_walkMode</td>
		<td>
			Micro-mobility choice on walk mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode 
		</td>
	</tr>
	<tr>
		<td>micro_trnAcc</td>
		<td>
			Micro-mobility choice on transit access mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode
		</td>
	</tr>
	<tr>
		<td>micro_trnEgr</td>
		<td>
			Micro-mobility choice on transit egress mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="resident_auto_trips"></a>
### Residential Auto Trips Matrix
### `AUTOTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX` 
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
VOT = LOW, MED, HIGH*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SOV_GP_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SOV_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="resident_transit_trips"></a>
### Residential Transit Trips Matrix
### `TRANTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WLK_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="resident_non_motor_trips"></a>
### Residential Non-Motorized Trips Matrix
### `NMOTTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WALK_&lt;&lt;time period&gt;&gt;</td>
		<td>Walk for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>BIKE_&lt;&lt;time period&gt;&gt;</td>
		<td>Bike for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="resident_other_trips"></a>
### Residential Other Trips Matrix
### `OTHRTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SCHLBUS_&lt;&lt;time period&gt;&gt;</td>
		<td>School Bus for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_data"></a>
### Airport Data Output
### `AIRPORT_OUT.<<AIRPORT>>.CSV`
*where AIRPORT = SAN, CBX*

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>id</td>
		<td>Unique ID of airport trip</td>
	</tr>
	<tr>
		<td>direction</td>
		<td>
			Direction of trip:<br>
			0 if origin is Airport MGRA<br>
			1 if destination is Airport MGRA
		</td>
	</tr>
	<tr>
		<td>purpose</td>
		<td>
			Trip Purpose:<br>
			0 = Resident Business<br>
			1 = Resident Personal<br>
			2 = Visitor Business<br>
			3 = Visitor Personal<br>
			4= External
		</td>
	</tr>
	<tr>
		<td>size</td>
		<td>Party size (1, 2, 3, 4, 5+)</td>
	</tr>
	<tr>
		<td>income</td>
		<td>
			Household income:<br>
			0=Less than $25K<br>
			1=$25K – $50K<br>
			2=$50K – $75K<br>
			3=$75K – $100K<br>
			4=$100K – $125K<br>
			5=$125K – $150K<br>
			6=$150K – $200K<br>
			7=$200K plus
		</td>
	</tr>
	<tr>
		<td>nights</td>
		<td>Number of Nights stayed (o through 14+)</td>
	</tr>
	<tr>
		<td>departtime</td>
		<td>
			Departure Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>originmgra</td>
		<td>Origin MGRA of trip</td>
	</tr>
	<tr>
		<td>destinationmgra</td>
		<td>Destination MGRA of trip</td>
	</tr>
	<tr>
		<td>tripmode</td>
		<td>
			Trip Mode:<br>
			-99 = Unknown<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the trip:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>arrivalmode</td>
		<td>
			Arrival mode:<br>
			1 = Parking lot terminal<br>
			2 = Parking lot off-site San Diego Airport area<br>
			3 = Parking lot off-site private<br>
			4 = Pickup/Drop-off escort<br>
			5 = Pickup/Drop=off curbside<br>
			6 = Rental car<br>
			7 = Taxi<br>
			8 = TNC Single<br>
			9 = TNC Shared<br>
			10 = Shuttle/Van/Courtesy Vehicle<br>
			11 = Transit
		</td>
	</tr>
	<tr>
		<td>boardingtap</td>
		<td>Boarding Transit Access Point</td>
	</tr>
	<tr>
		<td>alightingtap</td>
		<td>Alighting Transit Access Point</td>
	</tr>
	<tr>
		<td>set</td>
		<td>
			-1 = not transit trip<br>
			0 = local bus<br>
			1 = premium transit<br>
			2 = all penalty
		</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_auto_trips"></a>
### Airport Auto Trips Matrix
### `AUTOAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>_<<VOT>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
AIRPORT = SAN, CBX<br>
VOT = LOW, MED, HIGH*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SOV_GP_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SOV_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_transit_trips"></a>
### Airport Transit Trips Matrix
### `TRANAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
AIRPORT = SAN, CBX*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WLK_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_non_motor_trips"></a>
### Airport Non-Motorized Trips Matrix
### `NMOTAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>.OMX`

*where TIME PERIOD = EA, AM, MD, PM, EV<br>
AIRPORT = SAN, CBX*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WALK_&lt;&lt;time period&gt;&gt;</td>
		<td>Walk for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>BIKE_&lt;&lt;time period&gt;&gt;</td>
		<td>Bike for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="airport_other_trips"></a>
### Airport Other Trips Matrix
### `OTHRAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
AIRPORT = SAN, CBX*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SCHLBUS_&lt;&lt;time period&gt;&gt;</td>
		<td>School Bus for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_tour"></a>
### Cross Border Tour Data
### `CROSSBORDERTOURS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>id</td>
		<td>Unique ID of Cross border tour</td>
	</tr>
	<tr>
		<td>purpose</td>
		<td>
			Tour Purpose:<br>
			0 = Work<br>
			1 = School<br>
			2 = Cargo<br>
			3 =Shop<br>
			4 = Visit<br>
			5 = Other
		</td>
	</tr>
	<tr>
		<td>sentri</td>
		<td>
			Boolean for sentri user:<br>
			False<br>
			True
		</td>
	</tr>
	<tr>
		<td>poe</td>
		<td>
			Point of Entry:<br>
			0 = San Ysidro<br>
			1 = Otay Mesa<br>
			2 = Tecate
		</td>
	</tr>
	<tr>
		<td>departTime</td>
		<td>
			Departure Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>arriveTime</td>
		<td>
			Arrival Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>originMGRA </td>
		<td>Origin MGRA of tour</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>Destination MGRA of tour</td>
	</tr>
	<tr>
		<td>originTAZ </td>
		<td>Origin TAZ of tour</td>
	</tr>
	<tr>
		<td>destinationTAZ </td>
		<td>Destination TAZ of tour</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>
			Tour Mode:<br>
			1 = Drive Alone <br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3+<br>
			4 = Walk 
		</td>
	</tr>
	<tr>
		<td>avAvailable</td>
		<td>Autonomous vehicle availability for the trip</td>
	</tr>
	<tr>
		<td>workTimeFactor</td>
		<td></td>
	</tr>
	<tr>
		<td>nomnWorkTimeFactor</td>
		<td></td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_trip"></a>
### Cross Border Trip Data
### `CROSSBORDERTRIPS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourid</td>
		<td>Unique ID of Cross border tour</td>
	</tr>
	<tr>
		<td>tripid</td>
		<td>Unique ID of Cross border trip</td>
	</tr>
	<tr>
		<td>originPurp</td>
		<td>
			Origin Trip Purpose:<br>
			-1 = Unknown<br>
			0 = Work<br>
			1 = School<br>
			2 = Cargo<br>
			3 = Shop<br>
			4 = Visit<br>
			5 = Other
		</td>
	</tr>
	<tr>
		<td>destPurp</td>
		<td>
			Destination Trip Purpose:<br>
			-1 = Unknown<br>
			0 = Work<br>
			1 = School<br>
			2 = Cargo<br>
			3 = Shop<br>
			4 = Visit<br>
			5 = Other
		</td>
	</tr>
	<tr>
		<td>originMGRA </td>
		<td>Origin MGRA of trip</td>
	</tr>
	<tr>
		<td>DestinationMGRA</td>
		<td>Destination MGRA of trip</td>
	</tr>
	<tr>
		<td>originTAZ </td>
		<td>Origin TAZ of trip</td>
	</tr>
	<tr>
		<td>destinationTAZ </td>
		<td>Destination TAZ of trip</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>
			Boolean for whether trip is inbound:<br>
			False<br>
			True
		</td>
	</tr>
	<tr>
		<td>originIsTourDestination</td>
		<td>
			Boolean for whether trip origin is tour destination:<br>
			False<br>
			True
		</td>
	</tr>
	<tr>
		<td>destinationIsTourDestination</td>
		<td>
			Boolean for whether trip destination is tour destination:<br>
			False<br>
			True
		</td>
	</tr>
	<tr>
		<td>period</td>
		<td>
			Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>
			Trip Mode: <br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>avAvailable</td>
		<td>
			Autonomous vehicle availability for the trip:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>boardingTap</td>
		<td>Boarding Transit Access Point</td>
	</tr>
	<tr>
		<td>alightingTap</td>
		<td>Alighting Transit Access Point</td>
	</tr>
	<tr>
		<td>set</td>
		<td>
			-1 = not transit trip<br>
			0 = local bus<br>
			1 = premium transit<br>
			2 = all penalty
		</td>
	</tr>
	<tr>
		<td>workTimeFactor</td>
		<td></td>
	</tr>
	<tr>
		<td>nomnWorkTimeFactor</td>
		<td></td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_auto_trips"></a>
### Cross Border Auto Trips Matrix
### `AUTOCROSSBORDERTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
VOT = LOW, MED, HIGH*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SOV_GP_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SOV_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_transit_trip"></a>
### Cross Border Transit Trips Matrix
### `TRANCROSSBORDERTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WLK_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_non_motor_trip"></a>
### Cross Border Non-Motorized Trips Matrix
### `NMOTCROSSBORDERTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WALK_&lt;&lt;time period&gt;&gt;</td>
		<td>Walk for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>BIKE_&lt;&lt;time period&gt;&gt;</td>
		<td>Bike for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="cross_border_other_trips"></a>
### Cross Border Other Trips Matrix
### `OTHRCROSSBORDERTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SCHLBUS_&lt;&lt;time period&gt;&gt;</td>
		<td>School Bus for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_tour"></a>
### Visitor Tour Data
### `VISITORTOURS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>id</td>
		<td>Unique ID of Visitor tour</td>
	</tr>
	<tr>
		<td>segment</td>
		<td>
			Visitor Segment:<br>
			0 = Business<br>
			1 = Personal
		</td>
	</tr>
	<tr>
		<td>purpose</td>
		<td>
			Visitor Tour Purpose:<br>
			0 = Work<br>
			1 = Recreation<br>
			2 = Dining
		</td>
	</tr>
	<tr>
		<td>autoAvailable</td>
		<td>
			Boolean for Auto available:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>partySize</td>
		<td>Party size (1 through 10+)</td>
	</tr>
	<tr>
		<td>income</td>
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
		<td>departTime</td>
		<td>
			Depart time:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>arriveTime</td>
		<td>
			Arrive time:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>Origin MGRA of tour</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>Destination MGRA of tour</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>
			Tour Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared
		</td>
	</tr>
	<tr>
		<td>avAvailable</td>
		<td>Autonomous vehicle availability for the tour</td>
	</tr>
	<tr>
		<td>outboundstops</td>
		<td>Number of outbound stops</td>
	</tr>
	<tr>
		<td>inboundstops</td>
		<td>Number of inbound stops</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_trip"></a>
### Visitor Trip Data
### `VISITORTRIPS.CSV`

<table>
	<tr>
		<th>tourid</th>
		<th>Unique ID of Visitor tour</th>
	</tr>
	<tr>
		<td>Tripid</td>
		<td>Unique ID of Visitor trip</td>
	</tr>
	<tr>
		<td>originPurp</td>
		<td>
			Origin Trip Purpose:<br>
			-1 = Unknown<br>
			0 = Work<br>
			1 = Recreation<br>
			2 = Dining
		</td>
	</tr>
	<tr>
		<td>destPurp</td>
		<td>
			Destination Trip Purpose:<br>
			-1 = Unknown<br>
			0 = Work<br>
			1 = Recreation<br>
			2 = Dining
		</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>Origin MGRA of trip</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>Destination MGRA of trip</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>Origin TAZ of trip</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>Destination TAZ of trip</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>
			Boolean for whether trip is inbound:<br>
			FALSE<br>
			TRUE
		</td>
	</tr>
	<tr>
		<td>originIsTourDestination</td>
		<td>
			Boolean for whether trip origin is tour destination:<br>
			FALSE<br>
			TRUE
		</td>
	</tr>
	<tr>
		<td>destinationIsTourDestination</td>
		<td>
			Boolean for whether trip destination is tour destination:<br>
			FALSE<br>
			TRUE
		</td>
	</tr>
	<tr>
		<td>period</td>
		<td>
			Period:<br> 
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>
			Trip Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>avAvailable</td>
		<td>
			Autonomous vehicle availability for the trip<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>boardingTap</td>
		<td>Boarding Transit Access Point</td>
	</tr>
	<tr>
		<td>alightingTap</td>
		<td>Alighting Transit Access Point</td>
	</tr>
	<tr>
		<td>set</td>
		<td>
			-1 = not transit trip<br>
			0 = local bus<br>
			1 = premium transit<br>
			2 = all penalty
		</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
	<tr>
		<td>partySize</td>
		<td>Party size</td>
	</tr>
	<tr>
		<td>micro_walkMode</td>
		<td>
			Micro-mobility choice on walk mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode 
		</td>
	</tr>
	<tr>
		<td>micro_trnAcc</td>
		<td>
			Micro-mobility choice on transit access mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode
		</td>
	</tr>
	<tr>
		<td>micro_trnEgr</td>
		<td>
			Micro-mobility choice on transit egress mode:<br>
			0 = Not walk or micro-mobility mode<br>
			1 = Walk mode<br>
			2 = Micro-mobility mode
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_auto_trips"></a>
### Visitor Auto Trips Matrix
### `AUTOVISITORTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
VOT = LOW, MED, HIGH*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SOV_GP_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SOV_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_transit_trips"></a>
### Visitor Transit Trips Matrix
### `TRANVISITORTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WLK_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_non_motor_trips"></a>
### Visitor Non-Motorized Trips Matrix
### `NMOTVISITORTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WALK_&lt;&lt;time period&gt;&gt;</td>
		<td>Walk for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>BIKE_&lt;&lt;time period&gt;&gt;</td>
		<td>Bike for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="visitor_other_trips"></a>
### Visitor Other Trips Matrix
### `OTHRVISITORTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SCHLBUS_&lt;&lt;time period&gt;&gt;</td>
		<td>School Bus for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="internal_external_trips"></a>
### Internal External Trip Data
### `INTERNALEXTERNALTRIPS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hhID</td>
		<td>Household ID</td>
	</tr>
	<tr>
		<td>personID</td>
		<td>PersonID</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>Internal external tour ID</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>Origin MGRA of trip</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>Destination MGRA of trip</td>
	</tr>
	<tr>
		<td>originTAZ </td>
		<td>Origin TAZ of trip</td>
	</tr>
	<tr>
		<td>destinationTAZ </td>
		<td>Destination TAZ of trip</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>
			Boolean for whether trip is inbound:<br>
			FALSE<br>
			TRUE
		</td>
	</tr>
	<tr>
		<td>originIsTourDestination</td>
		<td>
			Boolean for whether trip origin is tour destination:<br>
			FALSE<br>
			TRUE
		</td>
	</tr>
	<tr>
		<td>destinationIsTourDestination</td>
		<td>
			Boolean for whether trip destination is tour destination:<br>
			FALSE<br>
			TRUE
		</td>
	</tr>
	<tr>
		<td>period</td>
		<td>
			Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>
			Trip Mode:<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3<br>
			4 = Walk <br>
			5 = Bike <br>
			6 = Walk to Transit <br>
			7 = Park and Ride to Transit<br>
			8 = Kiss and Ride to Transit<br>
			9 = TNC to Transit<br>
			10 = Taxi <br>
			11 = TNC Single<br>
			12 = TNC Shared<br>
			13 = School Bus
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the trip<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>boardingTap</td>
		<td>Boarding Transit Access Point</td>
	</tr>
	<tr>
		<td>alightingTap</td>
		<td>Alighting Transit Access Point</td>
	</tr>
	<tr>
		<td>set</td>
		<td>
			-1 = not transit trip<br>
			0 = local bus<br>
			1 = premium transit<br>
			2 = all penalty
		</td>
	</tr>
	<tr>
		<td>valueOfTime</td>
		<td>Value of time ($ per hour)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="tnc_vehicle_trips"></a>
### TNC Vehicle Trip Data
### `TNCTRIPS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>trip_ID</td>
		<td>Trip ID</td>
	</tr>
	<tr>
		<td>vehicle_ID</td>
		<td>Vehicle ID</td>
	</tr>
	<tr>
		<td>originTaz</td>
		<td>Origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTaz</td>
		<td>Destination TAZ</td>
	</tr>
	<tr>
		<td>originMgra</td>
		<td>Origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMgra</td>
		<td>Destination MGRA</td>
	</tr>
	<tr>
		<td>totalPassengers</td>
		<td>Number of passengers in the vehicle</td>
	</tr>
	<tr>
		<td>startPeriod</td>
		<td>Trip starting period</td>
	</tr>
	<tr>
		<td>endPeriod</td>
		<td>Trip ending period </td>
	</tr>
	<tr>
		<td>pickupIdsAtOrigin</td>
		<td>
			Trip id of the pick-up at origin.<br>
			CR-RAMP:<br>
			&emsp;&emsp;Individual trips:<br>
			&emsp;&emsp;"I_" + personId + "_" + purpAbb + "_" + tourid + "_" + inbound + "_" + stopid<br>
				<i>
					&emsp;&emsp;&emsp;where purpAbb is the first 3 letters of the tour_purp field
				</i><br>
			&emsp;&emsp;Joint trips:<br>
			&emsp;&emsp;"J_" + hhid + "_" + purpAbb + "_" + tourid + "_" + inbound + "_" + stopid + ”_” + i<br>
				<i>
					&emsp;&emsp;&emsp;where i is a number ranging from 1 to the total number of participants.
				</i><br>
			Visitor trips:<br>
			&emsp;&emsp;partySize == 1: "V_" + tourid + "_" + stopid<br>
			&emsp;&emsp;partySize > 1: "V_" + tourid + "_" + stopid + ”_” + i<br>
			<i>
				&emsp;&emsp;&emsp;where i is a number ranging from 1 to the total number of participants.
			</i><br>
			Cross-border trips:<br>
			&emsp;&emsp;partySize == 1: "M_" + tourid + "_" + stopid<br>
			&emsp;&emsp;partySize > 1: "M_" + tourid + "_" + stopid + ”_” + i<br>
			<i>
				&emsp;&emsp;&emsp;where i is a number ranging from 1 to the total number of participants.
			</i><br>
			CBX airport trips:<br>
			&emsp;&emsp;partySize == 1: "CBX_" + tourid + "_" + stopid<br>
			&emsp;&emsp;partySize>1: "CBX_" + tourid + "_" + stopid + ”_” + i<br> 
			<i>
				&emsp;&emsp;&emsp;where i is a number ranging from 1 to the total number of participants.
			</i><br>
			SAN airport trips:<br>
			&emsp;&emsp;partySize == 1: "SAN_" + tourid + "_" + stopid<br>
			&emsp;&emsp;partySize > 1: "SAN_" + tourid + "_" + stopid + ”_” + i<br> <i>
				&emsp;&emsp;&emsp;where i is a number ranging from 1 to the total number of participants.
			</i><br>
			Internal-External trips:<br>
			&emsp;&emsp;"IE_" + tourid + "_" + inbound
		</td>
	</tr>
	<tr>
		<td>dropoffIdsAtOrigin</td>
		<td>Trip id of the drop-off at origin. See pickupIdsAtOrigin for trip id of the trip.</td>
	</tr>
	<tr>
		<td>pickupIdsAtDestination</td>
		<td>Trip id of the pick-up at destination. See pickupIdsAtOrigin for trip id of the trip.</td>
	</tr>
	<tr>
		<td>dropoffIdsAtDestination</td>
		<td>Trip id of the drop-off at destination. See pickupIdsAtOrigin for trip id of the trip.</td>
	</tr>
	<tr>
		<td> originPurpose</td>
		<td>Trip origin purpose</td>
	</tr>
	<tr>
		<td> destinationPurpose</td>
		<td>Trip destination purpose</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="household_av_trip"></i>
### Household Autonomous Vehicle Trip Data
### `HOUSEHOLDAVTRIPS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hh_id</td>
		<td>Household id</td>
	</tr>
	<tr>
		<td>veh_id</td>
		<td>Vehicle id</td>
	</tr>
	<tr>
		<td>vehicleTrip_id</td>
		<td>Vehicle trip id</td>
	</tr>
	<tr>
		<td>orig_mgra</td>
		<td>Trip origin MGRA</td>
	</tr>
	<tr>
		<td>dest_gra</td>
		<td>Trip destination MGRA</td>
	</tr>
	<tr>
		<td>period</td>
		<td>
			Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>occupants</td>
		<td>Number of occupants in the vehicle</td>
	</tr>
	<tr>
		<td>originIsHome</td>
		<td>
			Is origin home?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>destinationIsHome</td>
		<td>
			Is destination home?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>originIsRemoteParking</td>
		<td>
			Is origin remote parking?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>destinationIsRemoteParking</td>
		<td>
			Is destination remote parking?<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
	<tr>
		<td>parkingChoiceAtDestination</td>
		<td>
			Parking choice at destination:<br>
			0 = Not constrained to remote parking<br>
			1 = Park at destination<br>
			2 = Remote parking<br>
			3 = Park at home
		</td>
	</tr>
	<tr>
		<td>person_id</td>
		<td>Person id</td>
	</tr>
	<tr>
		<td>person_num</td>
		<td>Person number</td>
	</tr>
	<tr>
		<td>tour_id</td>
		<td>Tour id</td>
	</tr>
	<tr>
		<td>stop_id</td>
		<td>Stop id</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>
			Is trip inbound?<br>
			1 = Yes<br>
			0 = No
		</td>
	</tr>
	<tr>
		<td>tour_purpose</td>
		<td>
			Tour purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based
		</td>
	</tr>
	<tr>
		<td>orig_purpose</td>
		<td>
			Origin trip purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based<br>
			Work related
		</td>
	</tr>
	<tr>
		<td>dest_purpose</td>
		<td>
			Destination trip purpose:<br>
			Discretionary<br>
			Eating Out<br>
			Escort<br>
			Home<br>
			Maintenance<br>
			School<br>
			Shop<br>
			University<br>
			Visiting<br>
			Work<br>
			Work-Based<br>
			Work related
		</td>
	</tr>
	<tr>
		<td>trip_orig_mgra</td>
		<td>Trip origin MGRA</td>
	</tr>
	<tr>
		<td>trip_dest_mgra</td>
		<td>Trip destination MGRA</td>
	</tr>
	<tr>
		<td>stop_period</td>
		<td>
			Stop period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>periodsUntilNextTrip</td>
		<td></td>
	</tr>
	<tr>
		<td>trip_mode</td>
		<td>
			Trip mode:<br>
			0 = Empty vehicle trip<br>
			1 = Drive Alone<br>
			2 = Shared Ride 2<br>
			3 = Shared Ride 3
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="tnc_vehicle_trip_matrix"></a>
### TNC Vehicle Trips Matrix
### `TNCVEHICLETRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>TNC_&lt;&lt;time period&gt;&gt;_0</td>
		<td>TNC trips for &lt;&lt;time period&gt;&gt; with 0 passenger</td>
	</tr>
	<tr>
		<td>TNC_&lt;&lt;time period&gt;&gt;_1</td>
		<td>TNC trips for &lt;&lt;time period&gt;&gt; with 1 passenger</td>
	</tr>
	<tr>
		<td>TNC_&lt;&lt;time period&gt;&gt;_2</td>
		<td>TNC trips for &lt;&lt;time period&gt;&gt; with 2 passengers</td>
	</tr>
	<tr>
		<td>TNC_&lt;&lt;time period&gt;&gt;_3</td>
		<td>TNC trips for &lt;&lt;time period&gt;&gt; with 3 or more passengers</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="empty_av_trips_matrix"></a>
### Empty Autonomous Vehicle Trips Matrix
### `EMPTYAVTRIPS.OMX`

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>EmptyAV_EA</td>
		<td>Empty AV trips for EA period</td>
	</tr>
	<tr>
		<td>EmptyAV_AM</td>
		<td>Empty AV trips for AM period</td>
	</tr>
	<tr>
		<td>EmptyAV_MD</td>
		<td>Empty AV trips for MD period</td>
	</tr>
	<tr>
		<td>EmptyAV_PM</td>
		<td>Empty AV trips for PM period</td>
	</tr>
	<tr>
		<td>EmptyAV_EV</td>
		<td>Empty AV trips for EV period</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="internal_external_auto_trips"></a>
### Internal External Auto Trips Matrix
### `AUTOINTERNALEXTERNALTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV<br>
VOT = LOW, MED, HIGH*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SOV_GP_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SOV_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Drive Alone Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR2_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 2 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_NOPAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Free for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>SR3_PAY_&lt;&lt;time period&gt;&gt;</td>
		<td>Shared Ride 3 Toll for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="internal_external_transit_trips"></a>
### Internal External Transit Trips Matrix
### `TRANINTERNALEXTERNALTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WLK_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set1_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set2_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>WLK_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>PNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>KNR_SET_set3_&lt;&lt;time period&gt;&gt;</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="internal_external_non_motor"></a>
### Internal External Non-Motorized Trips Matrix
### `NMOTINTERNALEXTERNALTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>WALK_&lt;&lt;time period&gt;&gt;</td>
		<td>Walk for &lt;&lt;time period&gt;&gt;</td>
	</tr>
	<tr>
		<td>BIKE_&lt;&lt;time period&gt;&gt;</td>
		<td>Bike for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="internal_external_other"></a>
### Internal External Other Trips Matrix
### `OTHRINTERNALEXTERNALTRIPS_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SCHLBUS_&lt;&lt;time period&gt;&gt;</td>
		<td>School Bus for &lt;&lt;time period&gt;&gt;</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="commercial_vehicle_trips"></a>
### Commercial Vehicle Trip Generation Table
### `TRIPMATRICES.CSV`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>I</td>
		<td>Origin TAZ</td>
	</tr>
	<tr>
		<td>J</td>
		<td>Destination TAZ</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:LT</td>
		<td>Light trucks toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:IT</td>
		<td>Intermediate trucks toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:MT</td>
		<td>Medium trucks toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:HT</td>
		<td>Heavy trucks toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:LNT</td>
		<td>Light trucks not toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:INT</td>
		<td>Intermediate trucks not toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:MNT</td>
		<td>Medium trucks not toll eligible</td>
	</tr>
	<tr>
		<td>CVM_&lt;&lt;time_period&gt;&gt;:HNT</td>
		<td>Heavy trucks not toll eligible</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="commercial_veh_trips_actors"></a>
### Commercial Vehicle Trip Generation Tables by Actor Type
### `TRIP_<<ACTOR_TYPE>>_<<TIME_PERIOD>>.CSV`
*where ACTOR_TYPE = FA, GO, IN, RE, SV, TH, WH<br>
TIME_PERIOD = OE, AM, MD, PM, OL*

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
		<td>SerialNo</td>
		<td>Tour id</td>
	</tr>
	<tr>
		<td>Person</td>
		<td></td>
	</tr>
	<tr>
		<td>Trip</td>
		<td>Trip id</td>
	</tr>
	<tr>
		<td>Tour</td>
		<td>Tour number</td>
	</tr>
	<tr>
		<td>HomeZone</td>
		<td>Tour origin TAZ (13-4996)</td>
	</tr>
	<tr>
		<td>ActorType</td>
		<td>
			Industrial sector:<br>
			FA = Fleet Allocator<br>
			GO = Government Office<br>
			IN = Industry<br>
			RE = Retail<br>
			SV = Service<br>
			TH = Transport<br>
			WH = Wholesale
		</td>
	</tr>
	<tr>
		<td>OPurp</td>
		<td>
			Origin trip purpose:<br>
			Est = Return to Establishment<br>
			Gds = Goods<br>
			Srv = Service<br>
			Oth = Other
		</td>
	</tr>
	<tr>
		<td>DPurp</td>
		<td>
			Destination trip purpose:<br>
			Est = Return to Establishment<br>
			Gds = Goods<br>
			Srv = Service<br>
			Oth = Other
		</td>
	</tr>
	<tr>
		<td>I</td>
		<td>Trip origin TAZ (13-4996)</td>
	</tr>
	<tr>
		<td>J</td>
		<td>Trip destination TAZ (13-4996)</td>
	</tr>
	<tr>
		<td>Time</td>
		<td>
			Trip time by truck type and toll eligibility<br>
			CVM_&lt;&lt;time_period&gt;&gt;:&lt;&lt;Mode&gt;&gt;&lt;&lt;TripMode>>
		</td>
	</tr>
	<tr>
		<td>Mode</td>
		<td>
			Trip mode:<br>
			L = Light Vehicle<br>
			I = Intermediate Truck<br>
			M = Medium Truck<br>
			H = Heavy Truck
		</td>
	</tr>
	<tr>
		<td>StartTime</td>
		<td>Continiuous start time of trip</td>
	</tr>
	<tr>
		<td>EndTime</td>
		<td>Continuous end time of trip including stop_duration</td>
	</tr>
	<tr>
		<td>StopDuration</td>
		<td>Continuous stop duration time</td>
	</tr>
	<tr>
		<td>TourType</td>
		<td>
			Tour type/purpose:<br>
			G = Goods<br>
			S = Service<br>
			O = Other
		</td>
	</tr>
	<tr>
		<td>OriginalTimePeriod</td>
		<td>
			Tour start period:<br>
			OE = Early AM<br>
			AM = AM Peak<br>
			MD = Mid-day<br>
			PM = PM Peak<br>
			OL = Evening/ Late Night
		</td>
	</tr>
	<tr>
		<td>TripMode</td>
		<td>
			Toll or non-toll<br>
			NT = Non-Toll
		</td>
	</tr>
	<tr>
		<td>TollAvailable</td>
		<td>
			Boolean of toll availability<br>
			TRUE
		</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="total_vehicle_trips_hwy_tod"></a>
### Total Vehicle Trips Assigned to the Highway Network by Time of Day
### `TRIP_<<TIME PERIOD>>.OMX`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_SOVGPL</td>
		<td>Drive Alone Free for low value-of-time </td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_SOVGPM</td>
		<td>Drive Alone Free for medium value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_SOVGPH</td>
		<td>Drive Alone Free for high value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_SOVTOLLL</td>
		<td>Drive Alone Toll for Low value-of-time </td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_SOVTOLLM</td>
		<td>Drive Alone Toll for Medium value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_SOVTOLLH</td>
		<td>Drive Alone Toll for High value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV2HOVL</td>
		<td>Shared Ride 2 HOV for low value-of-time </td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV2HOVM</td>
		<td>Shared Ride 2 HOV for medium value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV2HOVH</td>
		<td>Shared Ride 2 HOV for high value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV2TOLLL</td>
		<td>Shared Ride 2 Toll for low value-of-time </td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV2TOLLM</td>
		<td>Shared Ride 2 Toll for medium value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV2TOLLH</td>
		<td>Shared Ride 2 Toll for high value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV3HOVL</td>
		<td>Shared Ride 3 HOV for low value-of-time </td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV3HOVM</td>
		<td>Shared Ride 3 HOV for medium value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV3HOVH</td>
		<td>Shared Ride 3 HOV for high value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV3TOLLL</td>
		<td>Shared Ride 3 Toll for low value-of-time </td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV3TOLLM</td>
		<td>Shared Ride 3 Toll for medium value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_HOV3TOLLH</td>
		<td>Shared Ride 3 Toll for high value-of-time</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_TRKLGP</td>
		<td>Light Non-Toll Trucks</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_TRKLTOLL</td>
		<td>Light Toll Trucks</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_TRKMGP</td>
		<td>Medium Non-Toll Trucks</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_TRKMTOLL</td>
		<td>Medium Toll Trucks</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_TRKHGP</td>
		<td>Heavy Non-Toll Trucks</td>
	</tr>
	<tr>
		<td>&lt;&lt;time period&gt;&gt;_TRKHTOLL</td>
		<td>Heavy Toll Trucks</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="number_vehicles_cbd"></a>
### Number of Vehicles in CBD by MGRA
### `CBDBYMGRA_VEHICLES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MGRA</td>
		<td>MGRA geography zone</td>
	</tr>
	<tr>
		<td>EA</td>
		<td>Early Morning</td>
	</tr>
	<tr>
		<td>AM</td>
		<td>Morning Peak</td>
	</tr>
	<tr>
		<td>MD</td>
		<td>Mid-Day</td>
	</tr>
	<tr>
		<td>PM</td>
		<td>Afternoon Peak</td>
	</tr>
	<tr>
		<td>EV</td>
		<td>Evening</td>
	</tr>
	<tr>
		<td>Total</td>
		<td>Total number of vehicles</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="number_park_ride_vehicles"></a>
### Number of Park and Ride Vehicles by TAP
### `PNRBYTAP_VEHICLES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>TAP</td>
		<td>Transit Access Point</td>
	</tr>
	<tr>
		<td>EA</td>
		<td>Early Morning</td>
	</tr>
	<tr>
		<td>AM</td>
		<td>Morning Peak</td>
	</tr>
	<tr>
		<td>MD</td>
		<td>Mid-Day</td>
	</tr>
	<tr>
		<td>PM</td>
		<td>Afternoon Peak</td>
	</tr>
	<tr>
		<td>EV</td>
		<td>Evening</td>
	</tr>
	<tr>
		<td>Total</td>
		<td>Total number of Park and Ride vehicles</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="parking_cost_mgra"></a>
### Parking Cost by MGRA
### `MGRAPARKINGCOST.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Mgra</td>
		<td>MGRA geography zone</td>
	</tr>
	<tr>
		<td>mgraParkArea</td>
		<td>
			Category determining functionality of parking models:<br>
			1 = Trips with destinations in this MGRA may choose to park in a different MGRA, parking charges apply<br>
			2 = Trips with destinations in parkarea 1 may choose to park in this MGRA, parking charges might apply<br>
			3 = Only trips with destinations in this MGRA may park here, parking charges apply<br>
			4 = Only trips with destinations in this MGRA may park here, parking charges do not apply
		</td>
	</tr>
	<tr>
		<td>lsWgtAvgCostM</td>
		<td>Logsum-Weighted monthly average cost</td>
	</tr>
	<tr>
		<td>lsWgtAvgCostD</td>
		<td>Logsum-Weighted daily average cost</td>
	</tr>
	<tr>
		<td>lsWgtAvgCostH</td>
		<td>Logsum-Weighted hourly average cost</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="ghg"></a>
### GHG Emission Results from EMFA2014
### `EMFAC2014 – SG OUTPUT [YEAR]-.XLSX`

<table>
	<tr>
		<th>Columns</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Group</td>
		<td></td>
	</tr>
	<tr>
		<td>Area</td>
		<td></td>
	</tr>
	<tr>
		<td>Scenario</td>
		<td></td>
	</tr>
	<tr>
		<td>Sub-Area</td>
		<td></td>
	</tr>
	<tr>
		<td>Calendar Year</td>
		<td></td>
	</tr>
	<tr>
		<td>Season</td>
		<td></td>
	</tr>
	<tr>
		<td>Title</td>
		<td></td>
	</tr>
	<tr>
		<td>Veh. & Tech</td>
		<td></td>
	</tr>
	<tr>
		<td>EMFAC2007 Category</td>
		<td></td>
	</tr>
	<tr>
		<td>Vehicle Population</td>
		<td></td>
	</tr>
	<tr>
		<td>VMT</td>
		<td></td>
	</tr>
	<tr>
		<td>Trips</td>
		<td></td>
	</tr>
	<tr>
		<td>R-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total TOG EX Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>DIURN-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>HTSK-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>RUNL-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>RESTL-TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total TOG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total ROG EX Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>DIURN-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>HTSK-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>RUNL-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>RESTL-ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total ROG Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-CO Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-CO Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-CO Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total CO Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-NOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-NOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-NOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total NOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-CO2 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-CO2 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-CO2 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total CO2 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-CO2 Emissions (Pavley I + LCFS)</td>
		<td></td>
	</tr>
	<tr>
		<td>I-CO2 Emissions (Pavley I + LCFS)</td>
		<td></td>
	</tr>
	<tr>
		<td>S-CO2 Emissions (Pavley I + LCFS)</td>
		<td></td>
	</tr>
	<tr>
		<td>Total CO2 Emissions (Pavley I + LCFS)</td>
		<td></td>
	</tr>
	<tr>
		<td>R-PM10 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-PM10 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-PM10 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total PM10 EX Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>T-PM10 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>B-PM10 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total PM10 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-PM2_5 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-PM2_5 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-PM2_5 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total PM2_5 EX Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>T-PM2_5 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>B-PM2_5 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total PM2_5 Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>R-SOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>I-SOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>S-SOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Total SOx Emissions</td>
		<td></td>
	</tr>
	<tr>
		<td>Fuel GAS (1000 gal)</td>
		<td></td>
	</tr>
	<tr>
		<td>Fuel DSL (1000 gal)</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Commercial Vehicle Trips
### `GEN AND TRIPS SUM.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Industry</td>
		<td>
			Industrial sector:<br>
			FA = Fleet Allocator<br>
			GO = Government Office<br>
			IN = Industry<br>
			RE = Retail<br>
			SV = Service<br>
			TH = Transport<br>
			WH = Wholesale
		</td>
	</tr>
	<tr>
		<td>Mode</td>
		<td>
			Trip mode:<br>
			L = Light Vehicle<br>
			I = Intermediate Truck<br>
			M = Medium Truck<br>
			H = Heavy Truck
		</td>
	</tr>
	<tr>
		<td>Purpose</td>
		<td>
			Trip purpose:<br>
			G = Goods<br>
			S = Service<br>
			O = Other
		</td>
	</tr>
	<tr>
		<td>Toll</td>
		<td>
			Toll or non-toll<br>
			NT = Non-Toll
		</td>
	</tr>
	<tr>
		<td>TollAv</td>
		<td>Boolean of toll availability</td>
	</tr>
	<tr>
		<td>Time</td>
		<td>
			<table>
				<tr>
					<th>Time Period</th>
					<th>Description</th>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:LT</td>
					<td>Light trucks toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:IT</td>
					<td>Intermediate trucks toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:MT</td>
					<td>Medium trucks toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:HT</td>
					<td>Heavy trucks toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:LNT</td>
					<td>Light trucks not toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:INT</td>
					<td>Intermediate trucks not toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:MNT</td>
					<td>Medium trucks not toll eligible</td>
				</tr>
				<tr>
					<td>CVM_&lt;&lt;time_period&gt;&gt;:HNT</td>
					<td>Heavy trucks not toll eligible</td>
				</tr>
				<tr>
					<td colspan="2">
						<i>
							where time_period = EA, AM, MD, PM, EV
						</i>
					</td>
				</tr>
			</table>
		</td>
	</tr>
	<tr>
		<td>TAZ</td>
		<td>TAZ ID</td>
	</tr>
	<tr>
		<td>Tours</td>
		<td></td>
	</tr>
	<tr>
		<td>Trips</td>
		<td></td>
	</tr>
	<tr>
		<td>Dist</td>
		<td></td>
	</tr>
	<tr>
		<td>Intra</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Bicycle MGRA Logsum Calculations
### `BIKEMGRALOGSUM.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>i</td>
		<td>Origin MGRA</td>
	</tr>
	<tr>
		<td>j</td>
		<td>Destination MGRA</td>
	</tr>
	<tr>
		<td>logsum</td>
		<td>Logsum - a measure of the closeness of the origin and the destination of the trip</td>
	</tr>
	<tr>
		<td>time</td>
		<td>Time (in minutes)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Bicycle TAZ Logsum Calculations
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
		<td>logsum</td>
		<td>Logsum - a measure of the closeness of the origin and the destination of the trip</td>
	</tr>
	<tr>
		<td>time</td>
		<td>Time (In minutes)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="transponder"></a>
### Accessibility Output from Transponder Ownership Model
### `TRANSPONDERMODELACCESSIBILITIES.CSV`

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
		<td>DIST</td>
		<td>Distance (in miles) to the nearest managed lane facility (nearest link with a ML cost) calculated as a straight line</td>
	</tr>
	<tr>
		<td>AVGTTS</td>
		<td>Average travel time savings for all households in each zone across all possible destinations</td>
	</tr>
	<tr>
		<td>PCTDETOUR</td>
		<td>Percent detour is the percent difference between the AM transponder travel time and the AM non-transponder travel time to sample zones when the general purpose lanes parallel to all toll lanes using transponders are unavailable</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Transit Lines per TAP
### `TAPLINES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>TAP</td>
		<td>Origin TAZ</td>
	</tr>
	<tr>
		<td>LINES</td>
		<td>Transit lines serving TAP</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### Commercial Vehicle Model TAZ Data
### `TEMP_TAZDATA_CVM.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>taz</td>
		<td>TAZ ID</td>
	</tr>
	<tr>
		<td>pop</td>
		<td>Total population</td>
	</tr>
	<tr>
		<td>hh</td>
		<td>Total number of households</td>
	</tr>
	<tr>
        <td>i1</td>
        <td>Number of households with income less than $15,000 ($2007)</td>
    </tr>
    <tr>
        <td>i2</td>
        <td>Number of households with income $15,000-$29,999 ($2007)</td>
    </tr>
    <tr>
        <td>i3</td>
        <td>Number of households with income $30,000-$44,999 ($2007)</td>
    </tr>
    <tr>
        <td>i4</td>
        <td>Number of households with income $45,000-$59,999 ($2007)</td>
    </tr>
    <tr>
        <td>i5</td>
        <td>Number of households with income $60,000-$74,999 ($2007)</td>
    </tr>
    <tr>
        <td>i6</td>
        <td>Number of households with income $75,000-$99,999 ($2007)</td>
    </tr>
    <tr>
        <td>i7</td>
        <td>Number of households with income $100,000-$124,999 ($2007)</td>
    </tr>
    <tr>
        <td>i8</td>
        <td>Number of households with income $125,000-$149,999 ($2007)</td>
    </tr>
    <tr>
        <td>i9</td>
        <td>Number of households with income $150,000-$199,999 ($2007)</td>
    </tr>
    <tr>
        <td>i10</td>
        <td>Number of households with income $200,000 or more ($2007)</td>
    </tr>
	<tr>
		<td>emp_total</td>
		<td>Total Employment</td>
	</tr>
	<tr>
		<td>emp_fed_mil</td>
		<td>Federal Military Activity</td>
	</tr>
	<tr>
		<td>sqmile</td>
		<td></td>
	</tr>
	<tr>
		<td>land_sqmile</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_IN</td>
		<td>Industrial Employment</td>
	</tr>
	<tr>
		<td>Emp_RE</td>
		<td>Retail Employment</td>
	</tr>
	<tr>
		<td>Emp_SV</td>
		<td>Service Employment</td>
	</tr>
	<tr>
		<td>Emp_TU</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_WH</td>
		<td>Wholesale Employment</td>
	</tr>
	<tr>
		<td>Emp_OFF</td>
		<td>Office Employment</td>
	</tr>
	<tr>
		<td>HHIncome</td>
		<td>Household Income</td>
	</tr>
	<tr>
		<td>EmpDens</td>
		<td>Employment Density</td>
	</tr>
	<tr>
		<td>PopDens</td>
		<td>Population Density</td>
	</tr>
	<tr>
		<td>Per/Emp</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_ServRet_Pct</td>
		<td></td>
	</tr>
	<tr>
		<td>Ret_ServRet</td>
		<td></td>
	</tr>
	<tr>
		<td>Emp_Office</td>
		<td></td>
	</tr>
	<tr>
		<td>Low Density</td>
		<td></td>
	</tr>
	<tr>
		<td>Residential</td>
		<td></td>
	</tr>
	<tr>
		<td>Commercial</td>
		<td></td>
	</tr>
	<tr>
		<td>Industrial</td>
		<td></td>
	</tr>
	<tr>
		<td>Employment Node</td>
		<td></td>
	</tr>
	<tr>
		<td>Industrial_pct</td>
		<td></td>
	</tr>
	<tr>
		<td>TU_pct</td>
		<td></td>
	</tr>
	<tr>
		<td>Wholesale_pct</td>
		<td></td>
	</tr>
	<tr>
		<td>Retail_pct</td>
		<td></td>
	</tr>
	<tr>
		<td>Service_pct</td>
		<td></td>
	</tr>
	<tr>
		<td>Office_pct</td>
		<td></td>
	</tr>
	<tr>
		<td>E500_Industrial</td>
		<td></td>
	</tr>
	<tr>
		<td>E500_TU</td>
		<td></td>
	</tr>
	<tr>
		<td>E500_Wholesale</td>
		<td></td>
	</tr>
	<tr>
		<td>E500_Retail</td>
		<td></td>
	</tr>
	<tr>
		<td>E500_Service</td>
		<td></td>
	</tr>
	<tr>
		<td>E500_Office</td>
		<td></td>
	</tr>
	<tr>
		<td>RetailZone</td>
		<td></td>
	</tr>
	<tr>
		<td>ZoneType</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### MGRA Equivalent Walk Time Minutes
### `WALKMGRAEQUIVMINUTES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>I</td>
		<td>Origin MGRA</td>
	</tr>
	<tr>
		<td>J</td>
		<td>Destination MGRA</td>
	</tr>
	<tr>
		<td>Perceived</td>
		<td>Perceived walk time</td>
	</tr>
	<tr>
		<td>Actual</td>
		<td>Actual walk time</td>
	</tr>
	<tr>
		<td>Gain</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### MGRA and TAP Equivalent Walk Minutes
### `WALKMGRATAPEQUIVMINUTES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MGRA</td>
		<td>MGRA ID</td>
	</tr>
	<tr>
		<td>TAP</td>
		<td>TAP ID</td>
	</tr>
	<tr>
		<td>boardingPerceived</td>
		<td>Perceived boarding time</td>
	</tr>
	<tr>
		<td>boardingActual</td>
		<td>Actual boarding time</td>
	</tr>
	<tr>
		<td>alightingPerceived</td>
		<td>Perceived alighting time</td>
	</tr>
	<tr>
		<td>alightingActual</td>
		<td>Actual alighting time</td>
	</tr>
	<tr>
		<td>boardingGain</td>
		<td></td>
	</tr>
	<tr>
		<td>alightingGain</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="micro_mgra_equiv"></a>
### Micro-Mobility/Transit Equivalent MGRA Travel Time Minutes
### `MICROMGRAEQUIVMINUTES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>i</td>
		<td>Origin MGRA</td>
	</tr>
	<tr>
		<td>j</td>
		<td>Destination MGRA</td>
	</tr>
	<tr>
		<td>walkTime</td>
		<td>Walk time between origin and destination MGRA</td>
	</tr>
	<tr>
		<td>dist</td>
		<td>Distance between origin and destination MGRA</td>
	</tr>
	<tr>
		<td>mmTime</td>
		<td>Micromobility time, in minutes, between origin and destination MGRA (does not include constant)</td>
	</tr>
	<tr>
		<td>mmCost</td>
		<td>Micromobility cost ($) to travel between origin and destination MGRA</td>
	</tr>
	<tr>
		<td>mtTime</td>
		<td>Microtransit time, in minutes, between origin and destination MGRA (does not include constant)</td>
	</tr>
	<tr>
		<td>mtCost</td>
		<td>Microtransit cost ($) to travel between origin and destination MGRA</td>
	</tr>
	<tr>
		<td>mmGenTime</td>
		<td>Micromobility generalized time to travel between origin and destination MGRA</td>
	</tr>
	<tr>
		<td>mtGenTime</td>
		<td>Microtransit generalized time to travel between origin and destination MGRA</td>
	</tr>
	<tr>
		<td>minTime</td>
		<td>Minimum time between walk, micromobility and microtransit travel times</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

<a id="micro_mgra_tap_equiv"></a>
### Micro-Mobility/Transit Equivalent MGRA/TAP Travel Time Minutes
### `MICROMGRATAPEQUIVMINUTES.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>mgra</td>
		<td>Origin or destination MGRA</td>
	</tr>
	<tr>
		<td>tap</td>
		<td>Bording or alighting TAP</td>
	</tr>
	<tr>
		<td>walkTime</td>
		<td>Walk time between MGRA and TAP</td>
	</tr>
	<tr>
		<td>dist</td>
		<td>Distance between MGRA and TAP</td>
	</tr>
	<tr>
		<td>mmTime</td>
		<td>Micromobility time, in minutes, between MGRA and TAP (does not include constant)</td>
	</tr>
	<tr>
		<td>mmCost</td>
		<td>Micromobility cost ($) to travel between MGRA and TAP</td>
	</tr>
	<tr>
		<td>mtTime</td>
		<td>Microtransit time, in minutes, between MGRA and TAP (does not include constant)</td>
	</tr>
	<tr>
		<td>mtCost</td>
		<td>Microtransit cost ($) to travel between MGRA and TAP</td>
	</tr>
	<tr>
		<td>mmGenTime</td>
		<td>Micromobility generalized time to travel between MGRA and TAP</td>
	</tr>
	<tr>
		<td>mtGenTime</td>
		<td>Microtransit generalized time to travel between MGRA and TAP</td>
	</tr>
	<tr>
		<td>minTime</td>
		<td>Minimum time between walk, micromobility and microtransit</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

[Next Section: Report Files](report-files)