The table below contains brief descriptions of the output files (under the **output** directory) produced by the SANDAG travel model. 

### Output Files Directory
* <a href="#auto_skim">Auto Skim by Time Period</a>
* <a href="#transit_skim">Transit Skims</a>
* <a href="#comm_veh_toll">Commercial Vehicle Skims by Classes for Toll</a>
* <a href="#comm_veh_skim_dist">Commercial Vehicle Distance Skim</a>
* <a href="#comm_veh_skim_time">Commercial Vehicle Time Skim</a>
* <a href="#auto_owner">Auto Ownership Output</a>
* <a href="#work_school_location">Work and School Location Output</a>
* <a href="#household_data">Household Data Output</a>
* <a href="#person_data">Person Data Output</a>
* <a href="#individual_tour">Individual Tour Data Output</a>
* <a href="#joint_tour">Joint Tour Output Data</a>
* <a href="#individual_trip">Individual Trip Data Output</a>
* <a href="#joint_trip">Joint Trip Data Output</a>
* <a href="#resident_auto_trips">Residential Auto Trips Matrix</a>
* <a href="#resident_transit_trips">Residential Transit Trips Matrix</a>
* <a href="#resident_non_motor_trips">Residential Non-Motorized Trips Matrix</a>
* <a href="#resident_other_trips">Residential Other Trips Matrix</a>
* <a href="#airport_data">Airport Data Output</a>
* <a href="#airport_auto_trips">Airport Auto Trips Matrix</a>
* <a href="#airport_transit_trips">Airport Transit Trips Matrix</a>
* <a href="#airport_non_motor_trips">Airport Non-Motorized Trips Matrix</a>
* <a href="#airport_other_trips">Airport Other Trips Matrix</a>
* <a href="#cross_border_tour">Cross Border Tour Data</a>
* <a href="#cross_border_trip">Cross Border Trip Data</a>
* <a href="#cross_border_auto_trips">Cross Border Auto Trips Matrix</a>
* <a href="#cross_border_non_motor_trip">Cross Border Non-Motorized Trips Matrix</a>
* <a href="#cross_border_other_trips">Cross Border Other Trips Matrix</a>
* <a href="#visitor_tour">Visitor Tour Data</a>
* <a href="#visitor_trip">Visitor Trip Data</a>
* <a href="#visitor_auto_trips">Visitor Auto Trips Matrix</a>
* <a href="#visitor_transit_trips">Visitor Transit Trips Matrix</a>
* <a href="#visitor_non_motor_trips">Visitor Non-Motorized Trips Matrix</a>

<a id="auto_skim"></a>
### Auto Skim by Time Period - `TRAFFIC_SKIMS_<TIME_PERIOD>.OMX`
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

<a id="transit_skim"></a>
### Transit Skim - `TRANSIT_SKIMS.OMX`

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

<a id="comm_veh_toll"></a>
### Commercial Vehicle Skims by Classes for Toll - `IMP*HD<TOLL_CLASS>_MD_DU.TXT` 
*where \*HD = LHD, MHD, HHD, and TOLL_CLASS = T (Toll) and N (Non-TOLL)*

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
</table>

<a id="comm_veh_skim_dist"></a>
### Commercial Vehicle Distance Skim - `IMPLDT_MD_DIST.TXT`

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
</table>

<a id="comm_veh_skim_time"></a>
### Commercial Vehicle Time Skim - `IMPLDT_MD_TIME.TXT`

<table>
	<tr>
		<th>Table Name</th>
		<th>Description</th>
	</tr>
</table>

<a id="auto_owner"></a>
### Auto Ownership Output - `AORESULTS_PRE.CSV` and `AORESULTS.CSV`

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

<a id="work_school_location"></a>
### Work and School Location Output - `WSLOCRESULTS_<<ITERATION>>.CSV`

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
			3 = Non-student (Workers/Non-workers)
		</td>
	</tr>
	<tr>
		<td>WorkSegment</td>
		<td>
			Work segment = work district:<br>
			-1 = non-worker<br>
			0 – 5 = work district<br>
			99999 = work-at-home
		</td>
	</tr>
	<tr>
		<td>SchoolSegment</td>
		<td>
			School Segment = school district:<br>
			-1 = non-student<br>
			0 – 56 = school district<br>
			88888 = home schooling
		</td>
	</tr>
	<tr>
		<td>WorkLocation</td>
		<td>
			Work location MGRA<br>
			-1 = non-worker<br>
			99999 = work-at-home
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

<a id="household_data"></a>
### Household Data Output - `HOUSEHOLDDATA_<<ITERATION>>.CSV`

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

<a id="person_data"></a>
### Person Data Output - `PERSONDATA_<<ITERATION>>.CSV`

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
			3 = 4 days a week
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

<a id="individual_tour"></a>
### Individual Tour Data Output - `INDIVTOURDATA_<<ITERATION>>.CSV`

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

<a id="joint_tour"></a>
### Joint Tour Data Output - `JOINTTOURDATA_<<ITERATION>>.CSV`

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

<a id="individual_trip"></a>
### Individual Trip Data Output - `INDIVTRIPDATA_<<ITERATION>>.CSV`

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

<a id="joint_trip"></a>
### Joint Trip Data Output - `JOINTTRIPDATA_<<ITERATION>>.CSV`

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

<a id="resident_auto_trips"></a>
### Residential Auto Trips Matrix - `AUTOTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX` 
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

<a id="resident_transit_trips"></a>
### Residential Transit Trips Matrix - `TRANTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="resident_non_motor_trips"></a>
### Residential Non-Motorized Trips Matrix - `NMOTTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="resident_other_trips"></a>
### Residential Other Trips Matrix - `OTHRTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="airport_data"></a>
### Airport Data Output - `AIRPORT_OUT.<<AIRPORT>>.CSV`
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

<a id="airport_auto_trips"></a>
### Airport Auot Trips Matrix - `AUTOAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>_<<VOT>>.OMX`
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

<a id="airport_transit_trips"></a>
### Airport Transit Trips Matrix - `TRANAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>.OMX`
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

<a id="airport_non_motor_trips"></a>
### Airport Non-Motorized Trips Matrix - `NMOTAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>.OMX`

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

<a id="airport_other_trips"></a>
### Airport Other Trips Matrix - `OTHRAIRPORTTRIPS.<<AIRPORT>>_<<TIME PERIOD>>.OMX`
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

<a id="cross_border_tour"></a>
### Cross Border Tour Data - `CROSSBORDERTOURS.CSV`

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

<a id="cross_border_trip"></a>
### Cross Border Trip Data - `CROSSBORDERTRIPS.CSV`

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

<a id="cross_border_auto_trips"></a>
### Cross Border Auto Trips Matrix - `AUTOCROSSBORDERTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX`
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

<a id="cross_border_transit_trip"></a>
### Cross Border Transit Trips Matrix - `TRANCROSSBORDERTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="cross_border_non_motor_trip"></a>
### Cross Border Non-Motorized Trips Matrix - `NMOTCROSSBORDERTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="cross_border_other_trips"></a>
### Cross Border Other Trips Matrix - `OTHRCROSSBORDERTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="visitor_tour"></a>
### Visitor Tour Data - `VISITORTOURS.CSV`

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

<a id="visitor_trip"></a>
### Visitor Trip Data - `VISITORTRIPS.CSV`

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

<a id="visitor_auto_trips"></a>
### Visitor Auto Trips Matrix - `AUTOVISITORTRIPS_<<TIME PERIOD>>_<<VOT>>.OMX`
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

<a id="visitor_transit_trips"></a>
### Visitor Transit Trips Matrix - `TRANVISITORTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="visitor_non_motor_trips"></a>
### Visitor Non-Motorized Trips Matrix - `NMOTVISITORTRIPS_<<TIME PERIOD>>.OMX`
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

<a id="visitor_other_trips"></a>
### Visitor Other Trips Matrix - `OTHRVISITORTRIPS_<<TIME PERIOD>>.OMX`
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