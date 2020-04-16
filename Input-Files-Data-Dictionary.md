The table below contains brief descriptions of the input files (under the **input** directory) produced by the SANDAG travel model.

### Input Files Directory
* <a href="#mgra_based_input">Master Geographic Reference Areas Inputs</a>
* <a href="#activity_mapping">Activity Mapping to Industry Codes</a>
* <a href="#pecas_occ">PECAS SOC-Defined Occupational Codes</a>
* <a href="#external_zones">Listing of External Zones Attributes</a>
* <a href="#population_synth_households">Population Synthesizer Household Data</a>
* <a href="#population_synth_persons">Population Synthesizer Person Data</a>
* <a href="#esri_hwy_node">ESRI Highway Network Node Input</a>
* <a href="#esri_hwy_link">ESRI Highway Network Link Input</a>

<a id="mgra_based_input"></a>
### Master Geographic Reference Areas Inputs - `MGRA13_BASED_INPUT<<SCENARIO_YEAR>>.CSV`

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
		<td>Pseudo MSA</td>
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

<a id="activity_mapping"></a>
### Activity Mapping to Industry Codes – `ACTIVITY_CODE_INDCEN_ACS.CSV`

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

<a id="pecas_occ"></a>
### PECAS SOC-Defined Occupational Codes - `PECAS_OCC_OCCSOC_ACS.CSV`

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

<a id="external_zones"></a>
### Listing of External Zones Attributes – `EXTERNALZONES.XLS`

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

<a id="population_synth_households"></a>
### Population Synthesizer Household Data – `HOUSEHOLDS.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>HIHD</td>
		<td>Unique Household ID</td>
	</tr>
	<tr>
		<td>household_serial_no</td>
		<td>Household serial number</td>
	</tr>
	<tr>
		<td>TAZ</td>
		<td>TAZ of household</td>
	</tr>
	<tr>
		<td>MGRA</td>
		<td>MGRA of household</td>
	</tr>
	<tr>
		<td>HINCCAT1</td>
		<td>
			Household income category:<br>
			<$30k<br>
			$30-60k<br>
			$60-100k<br>
			$100-150k<br>
			$150k+
		</td>
	</tr>
	<tr>
		<td>HINC</td>
		<td>Household income</td>
	</tr>
	<tr>
		<td>HWORKERS</td>
		<td>Number of workers in household</td>
	</tr>
	<tr>
		<td>VEH</td>
		<td>Number of vehicles in household</td>
	</tr>
	<tr>
		<td>PERSONS</td>
		<td>Number of persons in household</td>
	</tr>
	<tr>
		<td>HHT</td>
		<td>
			Household/family type:<br>
			Not in universe (vacant or GQ)<br>
			Family household: married-couple<br>
			Family household: male householder, no wife present<br>
			Family household: female householder, no husband present<br>
			Nonfamily household: male householder, living alone<br>
			Nonfamily household: male householder, not living alone<br>
			Nonfamily household: female householder, living alone<br>
			Nonfamily household: female householder, not living alone
		</td>
	</tr>
	<tr>
		<td>BLDGSZ</td>
		<td>
			Building size - Number of Units in Structure & Quality:<br>
			Mobile home or trailer<br>
			One-family house detached<br>
			One-family house attached<br>
			2 Apartments<br>
			3-4 Apartments<br>
			5-9 Apartments<br>
			10-19 Apartments<br>
			20-49 Apartments<br>
			50 or more apartments<br>
			Boad, RV, van, etc.
		</td>
	</tr>
	<tr>
		<td>UNITTYPE</td>
		<td>Household unit type. Prsently set to 0.</td>
	</tr>
	<tr>
		<td>VERSION</td>
		<td>Synthetic population run version. Presently set to 0.</td>
	</tr>
	<tr>
		<td>POVERTY</td>
		<td></td>
	</tr>
</table>

<a id="population_synth_persons"></a>
### POPULATION SYNTHESIZER PERSON DATA – `PERSONS.CSV`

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
		<td>Gender of person 1 = Male, 2 = Female</td>
	</tr>
	<tr>
		<td>military</td>
		<td>
			0 = N/A Less than 17 Years Old<br>
			1 = Yes, Now on Active Duty<br>
			2 = Yes, on Active Duty in Past, but Not Now<br>
			3 = No, Training for Reserves/National Guard Only<br>
			4 = No, Never Served in the Military
		</td>
	</tr>
	<tr>
		<td>pemploy</td>
		<td>
			1 = Employed Full-Time<br>
			2 = Employed Part-Time<br>
			3 = Unemployed or Not in Labor Force<br>
			4 = Less than 16 Years Old
		</td>
	</tr>
	<tr>
		<td>pstudent</td>
		<td>
			1 = Pre K-12<br>
			2 = College Undergrad+Grad and Prof. School<br>
			3 = Not Attending School
		</td>
	</tr>
	<tr>
		<td>ptype</td>
		<td>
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
			Educational Attainment:<br>
			0 = N/A (Under 3 years)<br>
			1 = No schooling completed<br>
			2 = Nursery school to 4th grade<br>
			3 = 5th grade or 6th grade<br>
			4 = 7th grade or 8th grade<br>
			5 = 9th grade<br>
			6 = 10th grade<br>
			7 = 11th grade<br>
			8 = 12th grade no diploma<br>
			9 = High school graduate<br>
			10 = Some college but less than 1 year<br>
			11 = One or more years of college no degree<br>
			12 = Associate degree<br>
			13 = Bacehlor's degree<br>
			14 = Master's degree<br>
			15 = Professional degree<br>
			16 = Doctorate degree
		</td>
	</tr>
	<tr>
		<td>grade</td>
		<td>
			0 = N/A (not attending school)<br>
			1 = Nursery school/preschool<br>
			2 = Kindergarten<br>
			3 = Grade 1 to grade 4<br>
			4 = Grade 5 to grade 8<br>
			5 = Grade 9 to grade 12<br>
			6 = College undergraduate<br>
			7 = Graduate or professional school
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
			0 = N/A (less than 16 years old/did not work in past 12 months)<br>
			1 = 50 to 52 weeks<br>
			2 = 48 to 49 weeks<br>
			3 = 40 to 47 weeks<br>
			4 = 27 to 39 weeks<br>
			5 = 14 to 26 weeks<br>
			6 = 13 weeks or less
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
			1 = White Alone<br>
			2 = Black or African American Alone<br>
			3 = American Indian Alone<br>
			4 = Alaska Native Alone<br>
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
		<td></td>
	</tr>
	<tr>
		<td>timeFactorNonWork</td>
		<td></td>
	</tr>
	<tr>
		<td>activity_pattern_id</td>
		<td>
			0 = Home<br>
			1 = Non-Mandatory<br>
			2 = Mandatory
		</td>
	</tr>
</table>

<a id="esri_hwy_node"></a>
### ESRI Highway Network Node Input - `HWYCOV.E00`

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
			1 = Traffic Control<br>
			2 = All-Way Stop Sign<br>
			3 = Two-Way Stop Sign<br>
			4 = Ramp Meter<br>
			5 = Ramp Meter with HOV lane meter<br>
			6 = Light Rail Crossing<br>
			7 = Toll Booth<br>
			9 = Prevent Control
		</td>
	</tr>
</table>

<a id="esri_hwy_link"></a>
### ESRI Highway Network Link Input - `HWYCOV.E00`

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
			4 = Eastbound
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
			5 = Local facilities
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