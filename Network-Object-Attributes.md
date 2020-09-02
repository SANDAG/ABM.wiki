The tables below list all available attributes for each of the following Emme Network Objects:

 * <a href="#node-network-object">NODE</a>
 * <a href="#centroid-network-object">CENTROID</a>
 * <a href="#link-network-object">LINK</a>
 * <a href="#transit_line-network-object">TRANSIT_LINE</a>
 * <a href="#transit_segment-network-object">TRANSIT_SEGMENT</a>

### NODE Network Object

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>@interchange</td>
		<td>is interchange node</td>
	</tr>
	<tr>
		<td>@tap_id</td>
		<td>Transit-access point ID</td>
	</tr>
	<tr>
		<td>data1</td>
		<td>Node user-defined data item 1</td>
	</tr>
	<tr>
		<td>data2</td>
		<td>Node user-defined data item 2</td>
	</tr>
	<tr>
		<td>data3</td>
		<td>Node user-defined data item 3</td>
	</tr>
	<tr>
		<td>label</td>
		<td>Four-character label for the node</td>
	</tr>
	<tr>
		<td>x</td>
		<td>The x-coordinate of the node</td>
	</tr>
	<tr>
		<td>y</td>
		<td>The y-coordinate for the node</td>
	</tr>
	<tr>
		<td>isCentroid</td>
		<td>True if the node is a centroid</td>
	</tr>
	<tr>
		<td>numInLinks</td>
		<td>Number of incoming links to node</td>
	</tr>
	<tr>
		<td>numOutLinks</td>
		<td>Number of outgoing links from node</td>
	</tr>
	<tr>
		<td>hasLocalConnection</td>
		<td>True if node centroid is accessible via a non-toll connection</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### CENTROID Network Object

<i>Note: The centroid Emme network object is a subset of the node Emme network object and therefore contains the same attributes</i>

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>@interchange</td>
		<td>is interchange node</td>
	</tr>
	<tr>
		<td>@tap_id</td>
		<td>Transit-access point ID</td>
	</tr>
	<tr>
		<td>data1</td>
		<td>Node user-defined data item 1</td>
	</tr>
	<tr>
		<td>data2</td>
		<td>Node user-defined data item 2</td>
	</tr>
	<tr>
		<td>data3</td>
		<td>Node user-defined data item 3</td>
	</tr>
	<tr>
		<td>label</td>
		<td>Four-character label for the node</td>
	</tr>
	<tr>
		<td>x</td>
		<td>The x-coordinate of the node</td>
	</tr>
	<tr>
		<td>y</td>
		<td>The y-coordinate for the node</td>
	</tr>
	<tr>
		<td>isCentroid</td>
		<td>True if the node is a centroid</td>
	</tr>
	<tr>
		<td>numInLinks</td>
		<td>Number of incoming links to node</td>
	</tr>
	<tr>
		<td>numOutLinks</td>
		<td>Number of outgoing links from node</td>
	</tr>
	<tr>
		<td>hasLocalConnection</td>
		<td>True if node centroid is accessible via a non-toll connection</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### LINK Network Object

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>#name</td>
		<td>Street name</td>
	</tr>
	<tr>
		<td>#name_from</td>
		<td>Cross street at the FROM end</td>
	</tr>
	<tr>
		<td>#name_to</td>
		<td>Cross street at the TO end</td>
	</tr>
	<tr>
		<td>@capacity_hourly_am</td>
		<td>AM Peak hourly mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_hourly_op</td>
		<td>Off-Peak hourly mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_hourly_pm</td>
		<td>PM Peak hourly mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_inter_am</td>
		<td>AM Peak approaching intersection capacity</td>
	</tr>
	<tr>
		<td>@capacity_inter_ea</td>
		<td>Early AM approaching intersection capacity</td>
	</tr>
	<tr>
		<td>@capacity_inter_ev</td>
		<td>Evening approaching intersection capacity</td>
	</tr>
	<tr>
		<td>@capacity_inter_md</td>
		<td>Mid-day approaching intersection capacity</td>
	</tr>
	<tr>
		<td>@capacity_inter_pm</td>
		<td>PM Peak approaching intersection capacity'</td>
	</tr>
	<tr>
		<td>@capacity_link_am</td>
		<td>AM Peak mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_link_ea</td>
		<td>Early AM mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_link_ev</td>
		<td>Evening mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_link_md</td>
		<td>Mid-day mid-link capacity</td>
	</tr>
	<tr>
		<td>@capacity_link_pm</td>
		<td>PM Peak mid-link capacity</td>
	</tr>
	<tr>
		<td>@cost_auto_am</td>
		<td>AM Peak toll + cost autos</td>
	</tr>
	<tr>
		<td>@cost_auto_ea</td>
		<td>Early AM toll + cost autos</td>
	</tr>
	<tr>
		<td>@cost_auto_ev</td>
		<td>Evening toll + cost autos</td>
	</tr>
	<tr>
		<td>@cost_auto_md</td>
		<td>Mid-day toll + cost autos</td>
	</tr>
	<tr>
		<td>@cost_auto_pm</td>
		<td>PM Peak toll + cost autos</td>
	</tr>
	<tr>
		<td>@cost_hov2_am</td>
		<td>AM Peak toll (non-managed) + cost HOV2</td>
	</tr>
	<tr>
		<td>@cost_hov2_ea</td>
		<td>Early AM toll (non-managed) + cost HOV2</td>
	</tr>
	<tr>
		<td>@cost_hov2_ev</td>
		<td>Evening toll (non-managed) + cost HOV2</td>
	</tr>
	<tr>
		<td>@cost_hov2_md</td>
		<td>Mid-day toll (non-managed) + cost HOV2</td>
	</tr>
	<tr>
		<td>@cost_hov2_pm</td>
		<td>PM Peak toll (non-managed) + cost HOV2</td>
	</tr>
	<tr>
		<td>@cost_hov3_am</td>
		<td>AM Peak toll (non-managed) + cost HOV3+</td>
	</tr>
	<tr>
		<td>@cost_hov3_ea</td>
		<td>Early AM toll (non-managed) + cost HOV3+</td>
	</tr>
	<tr>
		<td>@cost_hov3_ev</td>
		<td>Evening toll (non-managed) + cost HOV3+</td>
	</tr>
	<tr>
		<td>@cost_hov3_md</td>
		<td>Mid-day toll (non-managed) + cost HOV3+</td>
	</tr>
	<tr>
		<td>@cost_hov3_pm</td>
		<td>PM Peak toll (non-managed) + cost HOV3+</td>
	</tr>
	<tr>
		<td>@cost_hvy_truck_am</td>
		<td>AM Peak toll + cost heavy trucks</td>
	</tr>
	<tr>
		<td>@cost_hvy_truck_ea</td>
		<td>Early AM toll + cost heavy trucks</td>
	</tr>
	<tr>
		<td>@cost_hvy_truck_ev</td>
		<td>Evening toll + cost heavy trucks</td>
	</tr>
	<tr>
		<td>@cost_hvy_truck_md</td>
		<td>Mid-day toll + cost heavy trucks</td>
	</tr>
	<tr>
		<td>@cost_hvy_truck_pm</td>
		<td>PM Peak toll + cost heavy trucks</td>
	</tr>
	<tr>
		<td>@cost_lgt_truck_am</td>
		<td>AM Peak toll + cost light trucks</td>
	</tr>
	<tr>
		<td>@cost_lgt_truck_ea</td>
		<td>Early AM toll + cost light trucks</td>
	</tr>
	<tr>
		<td>@cost_lgt_truck_ev</td>
		<td>Evening toll + cost light trucks</td>
	</tr>
	<tr>
		<td>@cost_lgt_truck_md</td>
		<td>Mid-day toll + cost light trucks</td>
	</tr>
	<tr>
		<td>@cost_lgt_truck_pm</td>
		<td>PM Peak toll + cost light trucks</td>
	</tr>
	<tr>
		<td>@cost_med_truck_am</td>
		<td>AM Peak toll + cost medium trucks</td>
	</tr>
	<tr>
		<td>@cost_med_truck_ea</td>
		<td>Early AM toll + cost medium trucks</td>
	</tr>
	<tr>
		<td>@cost_med_truck_ev</td>
		<td>Evening toll + cost medium trucks</td>
	</tr>
	<tr>
		<td>@cost_med_truck_md</td>
		<td>Mid-day toll + cost medium trucks</td>
	</tr>
	<tr>
		<td>@cost_med_truck_pm</td>
		<td>PM Peak toll + cost medium trucks</td>
	</tr>
	<tr>
		<td>@cost_operating</td>
		<td>Fuel and maintenance cost</td>
	</tr>
	<tr>
		<td>@cycle_am</td>
		<td>AM Peak cycle length (minutes)</td>
	</tr>
	<tr>
		<td>@cycle_ea</td>
		<td>Early AM cycle length (minutes)</td>
	</tr>
	<tr>
		<td>@cycle_ev</td>
		<td>Evening cycle length (minutes)</td>
	</tr>
	<tr>
		<td>@cycle_md</td>
		<td>Mid-day cycle length (minutes)</td>
	</tr>
	<tr>
		<td>@cycle_pm</td>
		<td>PM Peak cycle length (minutes)</td>
	</tr>
	<tr>
		<td>@direction_cardinal</td>
		<td>Link direction</td>
	</tr>
	<tr>
		<td>@green_to_cycle_am</td>
		<td>AM Peak green to cycle ratio</td>
	</tr>
	<tr>
		<td>@green_to_cycle_ea</td>
		<td>Early AM green to cycle ratio</td>
	</tr>
	<tr>
		<td>@green_to_cycle_ev</td>
		<td>Evening green to cycle ratio</td>
	</tr>
	<tr>
		<td>@green_to_cycle_init</td>
		<td>Initial green-to-cycle ratio</td>
	</tr>
	<tr>
		<td>@green_to_cycle_md</td>
		<td>Mid-day green to cycle ratio</td>
	</tr>
	<tr>
		<td>@green_to_cycle_pm</td>
		<td>PM Peak green to cycle ratio</td>
	</tr>
	<tr>
		<td>@intdist_down</td>
		<td>Downstream major intersection distance</td>
	</tr>
	<tr>
		<td>@intdist_up</td>
		<td>Upstream major intersection distance</td>
	</tr>
	<tr>
		<td>@jurisdiction_type</td>
		<td>Link jurisdiction type</td>
	</tr>
	<tr>
		<td>@lane_am</td>
		<td>AM Peak number of lanes</td>
	</tr>
	<tr>
		<td>@lane_auxiliary</td>
		<td>Number of auxiliary lanes</td>
	</tr>
	<tr>
		<td>@lane_ea</td>
		<td>Early AM number of lanes</td>
	</tr>
	<tr>
		<td>@lane_ev</td>
		<td>Evening number of lanes</td>
	</tr>
	<tr>
		<td>@lane_md</td>
		<td>Mid-day number of lanes</td>
	</tr>
	<tr>
		<td>@lane_pm</td>
		<td>PM Peak number of lanes</td>
	</tr>
	<tr>
		<td>@lane_restriction</td>
		<td>Link operation type</td>
	</tr>
	<tr>
		<td>@lane_restriction_tr</td>
		<td>Transit link operation type</td>
	</tr>
	<tr>
		<td>@median</td>
		<td>Median type</td>
	</tr>
	<tr>
		<td>@mode_hierarchy</td>
		<td>Transit mode type</td>
	</tr>
	<tr>
		<td>@project_code</td>
		<td>Project number for use with hwyproj.xls</td>
	</tr>
	<tr>
		<td>@speed_adjusted</td>
		<td>Adjusted link speed (miles/hr)</td>
	</tr>
	<tr>
		<td>@speed_observed</td>
		<td>Observed speed</td>
	</tr>
	<tr>
		<td>@speed_posted</td>
		<td>Posted speed limit (mph)</td>
	</tr>
	<tr>
		<td>@speed_posted_tr_l</td>
		<td>Posted transit speed limit (mph)</td>
	</tr>
	<tr>
		<td>@sphere</td>
		<td>Jurisdiction sphere of influence</td>
	</tr>
	<tr>
		<td>@sta_reliability_am</td>
		<td>AM Peak static reliability</td>
	</tr>
	<tr>
		<td>@sta_reliability_ea</td>
		<td>Early AM static reliability</td>
	</tr>
	<tr>
		<td>@sta_reliability_ev</td>
		<td>Evening static reliability</td>
	</tr>
	<tr>
		<td>@sta_reliability_md</td>
		<td>Mid-day static reliability</td>
	</tr>
	<tr>
		<td>@sta_reliability_pm</td>
		<td>PM Peak static reliability</td>
	</tr>
	<tr>
		<td>@tcov_id</td>
		<td>SANDAG-assigned link ID</td>
	</tr>
	<tr>
		<td>@time_inter_am</td>
		<td>AM Peak intersection delay time</td>
	</tr>
	<tr>
		<td>@time_inter_ea</td>
		<td>Early AM intersection delay time</td>
	</tr>
	<tr>
		<td>@time_inter_ev</td>
		<td>Evening intersection delay time</td>
	</tr>
	<tr>
		<td>@time_inter_md</td>
		<td>Mid-day intersection delay time</td>
	</tr>
	<tr>
		<td>@time_inter_pm</td>
		<td>PM Peak intersection delay time</td>
	</tr>
	<tr>
		<td>@time_link_am</td>
		<td>AM Peak link time in minutes</td>
	</tr>
	<tr>
		<td>@time_link_ea</td>
		<td>Early AM link time in minutes</td>
	</tr>
	<tr>
		<td>@time_link_ev</td>
		<td>Evening link time in minutes</td>
	</tr>
	<tr>
		<td>@time_link_md</td>
		<td>Mid-day link time in minutes</td>
	</tr>
	<tr>
		<td>@time_link_pm</td>
		<td>PM Peak link time in minutes</td>
	</tr>
	<tr>
		<td>@toll_am</td>
		<td>AM Peak toll cost (cent)</td>
	</tr>
	<tr>
		<td>@toll_ea</td>
		<td>Early AM toll cost (cent)</td>
	</tr>
	<tr>
		<td>@toll_ev</td>
		<td>Evening toll cost (cent)</td>
	</tr>
	<tr>
		<td>@toll_md</td>
		<td>Mid-day toll cost (cent)</td>
	</tr>
	<tr>
		<td>@toll_pm</td>
		<td>PM Peak toll cost (cent)</td>
	</tr>
	<tr>
		<td>@traffic_control</td>
		<td>Intersection control type</td>
	</tr>
	<tr>
		<td>@trtime_link_am</td>
		<td>AM Peak transit link time in minutes</td>
	</tr>
	<tr>
		<td>@trtime_link_ea</td>
		<td>Early AM transit link time in minutes</td>
	</tr>
	<tr>
		<td>@trtime_link_ev</td>
		<td>Evening transit link time in minutes</td>
	</tr>
	<tr>
		<td>@trtime_link_md</td>
		<td>Mid-day transit link time in minutes</td>
	</tr>
	<tr>
		<td>@trtime_link_pm</td>
		<td>PM Peak transit link time in minutes</td>
	</tr>
	<tr>
		<td>@truck_restriction</td>
		<td>Truck restriction code (ITRUCK)</td>
	</tr>
	<tr>
		<td>@turn_left</td>
		<td>Intersection approach left-turn lanes</td>
	</tr>
	<tr>
		<td>@turn_right</td>
		<td>Intersection approach right-turn lanes</td>
	</tr>
	<tr>
		<td>@turn_thru</td>
		<td>Intersection approach through lanes</td>
	</tr>
	<tr>
		<td>@year_open_traffic</td>
		<td>The year the link opened to traffic</td>
	</tr>
	<tr>
		<td>data1</td>
		<td>Link user-defined data item 1</td>
	</tr>
	<tr>
		<td>data2</td>
		<td>Link user-defined data item 2</td>
	</tr>
	<tr>
		<td>data3</td>
		<td>Link user-defined data item 3</td>
	</tr>
	<tr>
		<td>length</td>
		<td>Link length</td>
	</tr>
	<tr>
		<td>num_lanes</td>
		<td>Number of lanes on the link</td>
	</tr>
	<tr>
		<td>type</td>
		<td>Iteger indicating link type or classification</td>
	</tr>
	<tr>
		<td>volume_delay_func</td>
		<td>The number of the function of type 'VOLUME_DELAY' used on this link.</td>
	</tr>
	<tr>
		<td>isTransit</td>
		<td>True if the link allows transit travel modes</td>
	</tr>
	<tr>
		<td>mode_str</td>
		<td>Allowed travel modes on link</td>
	</tr>
	<tr>
		<td>linkNames</td>
		<td>Comma-separated string concatenation of the link's '#name', '#name_from, and '#name_to' attributes</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### TRANSIT_LINE Network Object

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>@config</td>
		<td>Config ID (same as route name)</td>
	</tr>
	<tr>
		<td>@fare</td>
		<td>Boarding fare ($)</td>
	</tr>
	<tr>
		<td>@fare_per_op</td>
		<td>Off-peak fare perception factor</td>
	</tr>
	<tr>
		<td>@fare_per_pk</td>
		<td>Peak fare perception factor</td>
	</tr>
	<tr>
		<td>@headway_am</td>
		<td>AM Peak actual headway</td>
	</tr>
	<tr>
		<td>@headway_night</td>
		<td>Night actual headway</td>
	</tr>
	<tr>
		<td>@headway_op</td>
		<td>Off-Peak actual headway</td>
	</tr>
	<tr>
		<td>@headway_pm</td>
		<td>PM Peak actual headway</td>
	</tr>
	<tr>
		<td>@headway_rev_am</td>
		<td>AM Peak revised headway</td>
	</tr>
	<tr>
		<td>@headway_rev_op</td>
		<td>Off-Peak revised headway</td>
	</tr>
	<tr>
		<td>@headway_rev_pm</td>
		<td>PM Peak revised headway</td>
	</tr>
	<tr>
		<td>@night_hours</td>
		<td>Night hours</td>
	</tr>
	<tr>
		<td>@route_id</td>
		<td>Transit line internal ID</td>
	</tr>
	<tr>
		<td>@transfer_penalty</td>
		<td>Transfer penalty (min)</td>
	</tr>
	<tr>
		<td>@vehicle_per_op</td>
		<td>Off-Peak in-vehicle perception factor</td>
	</tr>
	<tr>
		<td>@vehicle_per_pk</td>
		<td>Peak in-vehicle perception factor</td>
	</tr>
	<tr>
		<td>data1</td>
		<td>Transit line user-defined data item 1</td>
	</tr>
	<tr>
		<td>data2</td>
		<td>Transit line user-defined data item 2</td>
	</tr>
	<tr>
		<td>data3</td>
		<td>Transit line user-defined data item 3</td>
	</tr>
	<tr>
		<td>description</td>
		<td>The description of the transit line</td>
	</tr>
	<tr>
		<td>headway</td>
		<td>The average interval between the arrival of two consecutive vehicles in minutes</td>
	</tr>
	<tr>
		<td>layover_time</td>
		<td>The time in minutes of the layover at the last transit segment</td>
	</tr>
	<tr>
		<td>speed</td>
		<td>The default average speed in length units per hour</td>
	</tr>
	<tr>
		<td>hasTAP</td>
		<td>True if transit line begins and ends at a TAP</td>
	</tr>
</table>

<a href="#top">Go To Top</a>

### TRANSIT_SEGMENT Network Object

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>#stop_name</td>
		<td>Name of stop</td>
	</tr>
	<tr>
		<td>@coaster_fare_board</td>
		<td>Boarding fare for Coaster</td>
	</tr>
	<tr>
		<td>@coaster_fare_inveh</td>
		<td>Incremental fare for Coaster</td>
	</tr>
	<tr>
		<td>@fare_zone</td>
		<td>Fare zone ID</td>
	</tr>
	<tr>
		<td>@milepost</td>
		<td>Distance from start of line</td>
	</tr>
	<tr>
		<td>@pass_count</td>
		<td>Number of times this stop is passed</td>
	</tr>
	<tr>
		<td>@stop_id</td>
		<td>Stop ID from trcov</td>
	</tr>
	<tr>
		<td>allow_alightings</td>
		<td>Boolean value if alightings are permitted at the I-node of the segment</td>
	</tr>
	<tr>
		<td>allow_boardings</td>
		<td>Boolean value if boardings are permitted at the I-node of the segment</td>
	</tr>
	<tr>
		<td>data1</td>
		<td>Transt segment user-defined data item 1</td>
	</tr>
	<tr>
		<td>data2</td>
		<td>Transt segment user-defined data item 2</td>
	</tr>
	<tr>
		<td>data3</td>
		<td>Transt segment user-defined data item 3</td>
	</tr>
	<tr>
		<td>dwell_time</td>
		<td>The time in minutes that the transit vehicle speds at the I-node of the transit segment</td>
	</tr>
	<tr>
		<td>factor_dwell_time_by_length</td>
		<td>Boolean value indicating if the value of dwell_time should be multiplied by the link length to get the value of dwell time to be used in the assignment</td>
	</tr>
	<tr>
		<td>transit_time_func</td>
		<td>The number of the function of type transit travel time used on this link</td>
	</tr>
	<tr>
		<td>isFirst</td>
		<td>True if the transit segment is the first segment of its corresponding transit line</td>
	</tr>
	<tr>
		<td>isLast</td>
		<td>True if the transit segment is the last segment of its corresponding transit line</td>
	</tr>
</table>

<a href="#top">Go To Top</a>