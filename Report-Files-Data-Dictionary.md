The table below contains brief descriptions of the report files (under the **report** directory) produced by the SANDAG travel model. Note that report files are generally files in the outputs folder with some additional fields that are needed for the SANDAG’s database. This appendix describes only the fields that are added to the existing output file. When fields are skipped, a reference is provided to the parent table that describes them.

### Report Files Directory


<a id="116"></a>
### CT-RAMP Individual Trips - `INDIVTRIPS.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>...</td>
		<td>
			Refer to the <a href="output-files-data-dictionary#individual_trip">Individual Trip Data Output</a> Table
		</td>
	</tr>
	<tr>
		<td>AUTO_IVT</td>
		<td>Auto in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>AUTO_AOC</td>
		<td>Auto operating cost (dollars)</td>
	</tr>
	<tr>
		<td>AUTO_STD</td>
		<td>Standard deviation of travel time (minutes)</td>
	</tr>
	<tr>
		<td>AUTO_TOLL</td>
		<td>Auto toll (cents). Aavailable if the trip is toll-eligible and a toll facility is in the path.</td>
	</tr>
	<tr>
		<td>TRAN_IVT</td>
		<td>Transit in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_WAIT</td>
		<td>Total transit wait time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_WALK</td>
		<td>Total transit walk time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_FARE</td>
		<td>Total transit fare (dollars)</td>
	</tr>
	<tr>
		<td>TRAN_ACCDIST</td>
		<td>Transit access distance (miles)</td>
	</tr>
	<tr>
		<td>TRAN_EGRDIST</td>
		<td>Transit egrees distance (miles)</td>
	</tr>
	<tr>
		<td>TRAN_AUXTIME</td>
		<td>Transit auxiliary time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_ACCTIME</td>
		<td>Transit access time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_EGRTIME</td>
		<td>Transit egress time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_TRANSFERS</td>
		<td>Transit transfers</td>
	</tr>
	<tr>
		<td>WALK_TIME</td>
		<td>Walk mode time from origin to destination (minutes)</td>
	</tr>
	<tr>
		<td>BIKE_TIME</td>
		<td>Trip bicycle time (minutes)</td>
	</tr>
	<tr>
		<td>TRIP_DIST</td>
		<td>Auto distance (miles) – not sure see the spreadsheet</td>
	</tr>
	<tr>
		<td>TRIP_PURPOSE_NAME</td>
		<td>Trip purpose name</td>
	</tr>
	<tr>
		<td>TRIP_MODE_NAME</td>
		<td>Trip mode name</td>
	</tr>
	<tr>
		<td>RECID</td>
		<td></td>
	</tr>
	<tr>
		<td>TRIP_BOARD_TAZ</td>
		<td>Trip boarding zone id</td>
	</tr>
	<tr>
		<td>TRIP_ALIGHT_TAZ</td>
		<td>Trip alighting zone id</td>
	</tr>
	<tr>
		<td>LOC_IVT</td>
		<td>Local bus in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>EXP_IVT</td>
		<td>Express bus in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>BRT_IVT</td>
		<td>BRT in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>LRT_IVT</td>
		<td>Light rail in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>CR_IVT</td>
		<td>Commuter rail in-vehicle time (minutes)</td>
	</tr>
	<tr>
		<td>TRAN_DIST</td>
		<td>Transit distance (miles)</td>
	</tr>
	<tr>
		<td>PARK_WALK_TIME</td>
		<td>Walk time to/from parking (minutes)</td>
	</tr>
	<tr>
		<td>PARK_WALK_DIST</td>
		<td>Walk distance to/from parking (miles)</td>
	</tr>
</table>