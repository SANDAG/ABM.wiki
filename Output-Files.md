The table below contains brief descriptions of the output files from the SANDAG travel model. See [Output Files Data Dictionary](output-files-data-dictionary) for more details on all variables in each output file.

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
    	<td>traffic_skims_[tod].omx.mtx</td>
    	<td>Highway Impedance matrices for 5 time periods (tod = EA, AM, MD, PM,EV)</td>
    	<td>OMX</td>
    </tr>
    <tr>
    	<td>transit_skims.omx </td>
    	<td>Transit Impedance matrix</td>
    	<td>OMX</td>
    </tr>
    <tr>
    	<td>Imp*hdn_MD_DU.txt</td>
    	<td>Commercial vehicle mid-day skims for non-toll and 3 classes (LHDN, MHDN, HHDN)</td>
    	<td>TXT</td>
    </tr>
    <tr>
    	<td>Imp*hdt_MD_DU.txt</td>
    	<td>Commercial vehicle mid-day skims for toll and 3 classes (LHDT, MHDT, HHDT)</td>
    	<td>TXT</td>
    </tr>
    <tr>
    	<td>Impldn_MD_DU.txt</td>
    	<td></td>
    	<td>TXT</td>
    </tr>
    <tr>
    	<td>Impldt_MD_Dist.txt</td>
    	<td></td>
    	<td>TXT</td>
    </tr>
    <tr>
    	<td>Impldt_MD_DU.txt</td>
    	<td></td>
    	<td>TXT</td>
    </tr>
    <tr>
    	<td>Impldt_MD_Time.txt</td>
    	<td></td>
    	<td>TXT</td>
    </tr>
    <tr>
    	<td colspan="3"><a id="demand_outputs"><b>Demand Outputs</b></a></td>
    </tr>
    <tr>
		<td>aoResults_pre.csv</td>
		<td>Pre-Auto-ownership output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>aoResults.csv</td>
		<td>Post-Auto-ownership output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>wsLocResults_[iteration].csv</td>
		<td>Work and school location output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>householdData_[iteration].csv</td>
		<td>Household output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>personData_[iteration].csv</td>
		<td>Person output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>indivTourData_[iteration].csv</td>
		<td>Individual tour output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>jointTourData_[iteration].csv</td>
		<td>Joint tour output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>indivTripData_[iteration].csv</td>
		<td>Individual trip output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>jointTripData_[iteration].csv</td>
		<td>Joint trip output file for each iteration (iteration = 1, 2, 3)</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>airport_out.CBX.csv</td>
		<td>CBX airport model data list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>airport_out.SAN.csv</td>
		<td>SAN airport model data list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>crossBorderTours.csv</td>
		<td>Cross border tour list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>CrossBorderTrips.csv</td>
		<td>Cross border trip list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>visitorTours.csv</td>
		<td>Visitor tour list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>visitorTrips.csv</td>
		<td>Visitor trip list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>internalExternalTrips.csv</td>
		<td>Internal External trip list output file</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>TNCTrips.csv</td>
		<td>TNC trips with routing information</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>householdAVTrips</td>
		<td>Household autonomous vehicle trips</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>Gen and trip sum.csv</td>
		<td>Commercial vehicle trips</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>bikeMgraLogsum.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>bikeTazLogsum.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>CBDByMGRA_Vehicles.csv</td>
		<td>Number of vehicles of each MGRA in CBD, by 5 time periods </td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>PNRByTAP_Vehicles.csv</td>
		<td>Park and Ride by each TAP, and by 5 time period</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>mgraParkingCost.csv</td>
		<td>Weighted average parking cost of each MGRA</td>
		<td>CSV</td>
	</tr>
	<tr>
		<td colspan="3"><a id="demand_matrices"><b>Demand Matrices</b></a></td>
	</tr>
	<tr>
		<td>autoTrips_[tod]_[vot].omx</td>
		<td>Residential Auto Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV) and three value of time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>tranTrips_[tod].omx</td>
		<td>Residential Transit Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>nmotTrips_[tod].omx</td>
		<td>Residential Non-motorized Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>othrTrips_[tod].omx</td>
		<td>Residential Other Trip Matrix for 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>autoAirportTrips.CBX_[tod]_[vot].omx</td>
		<td>Output CBX airport auto trip tables 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>[mode]AirportTrips.CBX_[tod].omx</td>
		<td>Output CBX airport trip tables by 3 non-auto modes (mode = tran (transit), nmot (non-motorized), othr (other)) and 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>autoAirportTrips.SAN_[tod]_[vot].omx</td>
		<td>Output SAN airport auto trip tables 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>[mode]AirportTrips.SAN_[tod].omx</td>
		<td>Output SAN airport trip tables by 3 non-auto modes (mode = tran (transit), nmot (non-motorized), othr (other)) and 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>autoCrossBorderTrips_[tod]_[vot].omx</td>
		<td>Output Cross Border auto trip tables by 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>[mode]CrossBorderTrips_[tod].omx</td>
		<td>Output Cross Border trip tables by 3 non-auto modes (mode = tran (transit), nmot (non-motorized), othr (other)) and 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>autoVisitorTrips_[tod]_[vot].omx</td>
		<td>Output Visitor auto trip tables by 5 time periods (tod = EA, AM, MD, PM, EV) and three value-of-time bins (vot = low, med, high). </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>[mode]VisitorTrips_[tod].omx</td>
		<td>Output Visitor auto trip tables by 3 non-auto modes (mode = tran (transit), nmot (non-motorized), othr (other)) and 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>[mode]InternalExternalTrips_[tod]_[vot].omx</td>
		<td>Output Internal External trip tables by 4 modes (mode = auto, tran (transit), nmot (non-motorized), othr (other)) and 5 time periods: XX= EA, AM, MD, PM, EV. </td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>[mode]InternalExternalTrips_[tod].omx</td>
		<td>Output Internal External trip tables by 3 non-auto modes (mode = tran (transit), nmot (non-motorized), othr (other)) and 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>TNCVehicleTrips_[tod].omx</td>
		<td>Output TNC demand from the TNC fleet model by 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>emptyAVTrips.omx</td>
		<td>Empty autonomous vehicle demand</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td>trip_[tod].omx</td>
		<td>Total Trip tables to assign to the highway network by 5 time periods (tod = EA, AM, MD, PM, EV)</td>
		<td>OMX</td>
	</tr>
	<tr>
		<td colspan="3"><a id="other"><b>Other</b></a></td>
	</tr>
	<tr>
		<td>Hwyload_sid1.shp</td>
		<td></td>
		<td>SHP</td>
	</tr>
	<tr>
		<td>tapLines.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>Temp_tazdata_cvm.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>EMFAC2014-SANDAG-[YEAR]-[SERVER]-[SEASON]-[YEAR].xls</td>
		<td>The output emission result form EMFAC2014</td>
		<td>XLS</td>
	</tr>
	<tr>
		<td>EMFAC2014-SANDAG-[YEAR]_[SERVER]-[SEASON]-[YEAR]_planning_[DATETIMESTAMP].xls</td>
		<td>The output emission result from EMFAC2014</td>
		<td>XLS</td>
	</tr>
	<tr>
		<td>EMFAC2014-SANDAG-[YEAR]-[SERVER]-[SEASON]-[YEAR]-sb375.xls</td>
		<td>The output emission result form EMFAC2014</td>
		<td>XLS</td>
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
		<td>Trip_[actor type]_[tod].csv</td>
		<td><b><i>FILL IN DESCRIPTION HERE</i></b> ... by 7 actor types (actor type = FA, GO, IN, RE, SV, TH, WH) and 5 time periods (tod = EA, AM, MD, PM, EV) </td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>TripMatrices.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>walkMgraEquivMinutes.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
	<tr>
		<td>walkMgraTapEquivMinutes.csv</td>
		<td></td>
		<td>CSV</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

[Next Section: Reporting Framework](reporting-framework)