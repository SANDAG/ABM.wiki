The table below lists all property tokens that vary across model scenario years. Users should pay special attention to the listed properties to ensure accurate model run results.

<table>
	<tr>
		<th>Section</th>
		<th>Properties</th>
		<th>Notes</th>
	</tr>
	<tr>
		<td>AV Mobility Scenario Parameters</td>
		<td>Mobility.AV.Share</td>
		<td>Set to 0 for all future years in 2021 Regional Plan</td>
	</tr>
	<tr>
		<td rowspan="2">Scenario Properties</td>
		<td>aoc.fuel</td>
		<td rowspan="2">Derived from ParametersByYears.csv input file</td>
	</tr>
	<tr>
		<td>aoc.maintenance</td>
	</tr>
	<tr>
		<td rowspan="3">Smart Signal Properties</td>
		<td>smartSignal.factor.LC = 1.0</td>
		<td rowspan="3">Based on policy. The value is 0.8 for a 20% reduction in delay</td>
	</tr>
	<tr>
		<td>smartSignal.factor.MA = 1.0</td>
	</tr>
	<tr>
		<td>smartSignal.factor.PA = 1.0</td>
	</tr>
	<tr>
		<td>ATDM Properties</td>
		<td>atdm.factor = 1.0</td>
		<td>Based on policy. The value is 0.93 for a 7% reduction in unreliability</td>
	</tr>
	<tr>
		<td rowspan="2">Transit Tier 1</td>
		<td>transit.newMode = TIER 1 RAIL</td>
		<td rowspan="2">For future year when Tier 1 is present. The property parameter will work for years without Tier 1</td>
	</tr>
	<tr>
		<td>transit.newMode.route = 581, 582, 583, 585</td>
	</tr>
	<tr>
		<td>UECs for Mandatory tour destination choice model</td>
		<td>uwsl.dc.uec.file = TourDestinationChoiceXXXX.xls</td>
		<td rowspan="2">Contains Telecommute targets set for 2020, 2025, 2035 and 2050. No build years assume the same rate as build years. Non-standard future years use the closest standard year earlier than the given non-standard year</td>
	</tr>
	<tr>
		<td>nmdc.uec.file = TourDestinationChoiceXXXX.xls</td>
	</tr>
	<tr>
		<td rowspan="2">Core Model Run Properties</td>
		<td>UsualWorkLocationChoice.ShadowPrice.Input.File = input/ShadowPricingOutput_work_9.csv</td>
		<td rowspan="2">Need to regenerate for new land use scenarios</td>
	</tr>
	<tr>
		<td>UsualSchoolLocationChoice.ShadowPrice.Input.File = input/ShadowPricingOutput_school_9.csv</td>
	</tr>
	<tr>
		<td>Cross-Border Model Settings</td>
		<td>crossBorder.tour.mc.uec.file = CrossBorderTourModeChoiceXXXX.xls</td>
		<td>Dependent on SR-11 toll road in/out of Jacumba Port of Entry (open in 2050)</td>
	</tr>
</table>

<a href="#top">Go To Top</a>