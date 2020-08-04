The table below lists all input files that vary across model scenario years. Users should pay special attention to the listed files to ensure accurate model run results.

<table>
	<tr>
		<th>Category</th>
		<th>Files</th>
		<th>Notes</th>
	</tr>
	<tr>
		<td>Conrols for AOC, Airports and Crossborder parameters by year</td>
		<td>ParametersByYears.csv</td>
		<td>AOC parameters should be updated with year/scenario specific assumptions. Use <a href="https://github.com/SANDAG/ABM/wiki/files/cpi_abm2_plus.pdf">BLS CPI for San Diego</a> to convert VMT fee to 2010 $ and add to the <code>aoc.fuel</code> properties parameter. Non-standard years must be added.</td>
	</tr>
	<tr>
		<td rowspan="3">Land-Use</td>
		<td>mgra13_based_input&lt;&lt;SCENARIO_YEAR&gt;&gt;.csv</td>
		<td>Attention should be payed to parking and mobility hub access time (<code>MicroAccessTime</code>) for micromobility</td>
	</tr>
	<tr>
		<td>mobilityHubMGRA.csv</td>
		<td>Used for microtransit. Varies by year depending on mobility hub active year.</td>
	</tr>
	<tr>
		<td>mobilityHubTAPs.csv</td>
		<td>Year specific mobility hub and transit network, which is generated from transit network build process.</td>
	</tr>
	<tr>
		<td rowspan="2">Synthetic Population</td>
		<td>households.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>persons.csv</td>
		<td></td>
	</tr>
	<tr>
		<td rowspan="4">Network: Highway</td>
		<td>hwycov.e00</td>
		<td></td>
	</tr>
	<tr>
		<td>turns.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>vehicle_class_factor.csv</td>
		<td>Include all years. Must add non-standard years as well. If toll or ML (managed lane) facilities or year values are missing, default values will be used.</td>
	</tr>
	<tr>
		<td>Custom process to generate highway network</td>
		<td>Needed for preliminary runs</td>
	</tr>
	<tr>
		<td rowspan="8">Network: Transit</td>
		<td>trcov.e00</td>
		<td></td>
	</tr>
	<tr>
		<td>trlink.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>trrt.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>trstop.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>tapcov.dbf</td>
		<td></td>
	</tr>
	<tr>
		<td>tap.ptype</td>
		<td></td>
	</tr>
	<tr>
		<td>timexfer_XX.csv</td>
		<td rowspan="2">Special treatment for scenarios without COASTER present</td>
	</tr>
	<tr>
		<td>special_fares.txt</td>
		<td></td>
	</tr>
	<tr>
		<td rowspan="4">Network: Active Transportation</td>
		<td>SANDAG_Bike_Net.dbf</td>
		<td rowspan="4">Need to generate non-standard years and create logsums</td>
	</tr>
	<tr>
		<td>SANDAG_Bike_Node.dbf</td>
	</tr>
	<tr>
		<td>bikeTazLogsum.csv</td>
	</tr>
	<tr>
		<td>bikeMgraLogsum.csv</td>
	</tr>
	<tr>
		<td>Warm start vehicle trip matrix</td>
		<td>trip_XX.omx</td>
		<td>Copy from latest runs</td>
	</tr>
	<tr>
		<td rowspan="3">Controls for external trips for all years</td>
		<td>externalExternalTripsByYear.csv</td>
		<td rowspan="3">Inputs for all forecasted years, including non-standard years, must be included</td>
	</tr>
	<tr>
		<td>externalInternalControlTotalsByYear.csv</td>
	</tr>
	<tr>
		<td>specialGenerators.csv</td>
	</tr>
	<tr>
		<td rowspan="3">Truck Model</td>
		<td>regionalIEtrips&lt;year&gt;.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>regionalEItrips&lt;year&gt;.csv</td>
		<td></td>
	</tr>
	<tr>
		<td>regionalEEtrips&lt;year&gt;.csv</td>
		<td></td>
	</tr>
</table>

<a href="#top">Go To Top</a>