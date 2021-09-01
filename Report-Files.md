The table below contains descriptions of report files (under the **report** directory) produced by the SANDAG travel model. The report directory is the only directory that should be accessed by analysts or software reporting results from an ABM model run folder. In addition to accessing the report files directly, the report files are also loaded into SANDAG's MSSQL ABM database. Report files are constructed to minimize data manipulation maximizing analysis and supporting robust reporting procedures.

### Report Files Directory
* <a href="#116">Airport - Cross Border Express Trip List</a>
* <a href="#117">Airport - San Diego Airport Trip List</a>
* <a href="#118">Commercial Vehicle Model Tour List</a>
* <a href="#119">Commercial Vehicle Model Trip List</a>
* <a href="#120">Cross-Border Model Tour List</a>
* <a href="#121">Cross-Border Model Trip List</a>
* <a href="#122">External-External Model Trip List</a>
* <a href="#123">External-Internal Model Trip List</a>
* <a href="#124">Synthetic Households</a>
* <a href="#125">Loaded Highway Network Shape File</a>
* <a href="#126">Loaded Highway Network by ABM Five Time of Day</a>
* <a href="#127">Individual Model Tour List</a>
* <a href="#128">Individual Model Trip List</a>
* <a href="#129">Internal-External Model Tour List</a>
* <a href="#130">Internal-External Model Trip List</a>
* <a href="#131">Joint Model Tour List</a>
* <a href="#132">Joint Model Trip List</a>
* <a href="#133">MGRA-Based Land Use Input File</a>
* <a href="#134">Synthetic Population</a>
* <a href="#135">Aggregated Transit Flow Table</a>
* <a href="#136">Transit Flow Table</a>
* <a href="#137">On and Off Transit File</a>
* <a href="#138">Transit Link File</a>
* <a href="#139">Transit Park and Ride Table</a>
* <a href="#140">Transit Route File</a>
* <a href="#141">Transit Stop File</a>
* <a href="#142">Transit TAP File</a>
* <a href="#143">Truck Model Trip List</a>
* <a href="#144">Visitor Model Tour List</a>
* <a href="#145">Visitor Model Trip List</a>
* <a href="#146">Zombie 0-passenger AV Trip List</a>
* <a href="#147">Zombie 0-passenger TNC Trip List</a>

<a id="116"></a>
### Airport - Cross Border Express Trip List - `airportCBXTrips.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>tripPurpose</td>
		<td>trip purpose</td>
	</tr>
	<tr>
		<td>incomeCategory</td>
		<td>household income category of travel party</td>
	</tr>
	<tr>
		<td>nightsStayed</td>
		<td>number of nights stayed by travel party</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>arrivalMode</td>
		<td>trip airport arrival mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="117"></a>
### Airport - San Diego Airport Trip List - `airportSANTrips.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>tripPurpose</td>
		<td>trip purpose</td>
	</tr>
	<tr>
		<td>incomeCategory</td>
		<td>household income category of travel party</td>
	</tr>
	<tr>
		<td>nightsStayed</td>
		<td>number of nights stayed by travel party</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>arrivalMode</td>
		<td>trip airport arrival mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="118"></a>
### Commercial Vehicle Model Tour List - `commercialVehicleTours.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>actorType</td>
		<td>industrial sector of tour</td>
	</tr>
	<tr>
		<td>tourPurpose</td>
		<td>tour purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>tour mode</td>
	</tr>
</table>

<a id="119"></a>
### Commercial Vehicle Model Trip List - `commercialVehicleTrips.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>stopID</td>
		<td>unique identifier of stop within tour</td>
	</tr>
	<tr>
		<td>tripPurposeOrigin</td>
		<td>trip origin purpose</td>
	</tr>
	<tr>
		<td>tripPurposeDestination</td>
		<td>trip destination purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>stopDuration</td>
		<td>time (minutes) spent at destination</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="120"></a>
### Cross Border Model Tour List - `crossBorderTours.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>tourPurpose</td>
		<td>tour purpose</td>
	</tr>
	<tr>
		<td>sentri</td>
		<td>boolean indicator of sentri/global entry availability on tour</td>
	</tr>
	<tr>
		<td>pointOfEntry</td>
		<td>border crossing port of entry used on tour</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>tour mode</td>
	</tr>
</table>

<a id="121"></a>
### Cross Border Model Trip List - `crossBorderTrips.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>stopID</td>
		<td>unique identifier of stop within tour</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>tripPurposeOrigin</td>
		<td>trip origin purpose</td>
	</tr>
	<tr>
		<td>tripPurposeDestination</td>
		<td>trip destination purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>costParking</td>
		<td>cost ($) spent on parking on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="122"></a>
### External-External Model Trip List - `externalExternalTrips.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="123"></a>
### External-Internal Model Trip List - `externalInternalTrips.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>tripPurpose</td>
		<td>trip purpose</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="124"></a>
### Synthetic Households - `households.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hhID</td>
		<td>unique identifier of household</td>
	</tr>
	<tr>
		<td>autos</td>
		<td>number of autos owned</td>
	</tr>
	<tr>
		<td>autosHumanVehicles</td>
		<td>number of person operated autos owned</td>
	</tr>
	<tr>
		<td>autosAutonomousVehicles</td>
		<td>number of autonomous driving autos owned</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder ownership</td>
	</tr>
	<tr>
		<td>homeMGRA</td>
		<td>household location MGRA</td>
	</tr>
	<tr>
		<td>homeTAZ</td>
		<td>household location TAZ</td>
	</tr>
	<tr>
		<td>hhIncomeCategory</td>
		<td>household income category</td>
	</tr>
	<tr>
		<td>hhIncome</td>
		<td>household income ($)</td>
	</tr>
	<tr>
		<td>hhWorkers</td>
		<td>number of workers in household</td>
	</tr>
	<tr>
		<td>hhPersons</td>
		<td>number of persons in household</td>
	</tr>
	<tr>
		<td>buildingCategory</td>
		<td>household building category</td>
	</tr>
	<tr>
		<td>unitType</td>
		<td>household unit type</td>
	</tr>
    	<tr>
        	<td>poverty</td>
        	<td>percentage value where value &lt;= 2 (200% of the <a href="https://aspe.hhs.gov/2020-poverty-guidelines">Federal Poverty Level</a>) indicates household is classified under poverty</td>
    	</tr>
</table>

<a id="125"></a>
### Loaded Highway Network Shape File - `hwyLoad.shp`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hwycovid</td>
		<td>unique identifier of highway link</td>
	</tr>
	<tr>
		<td>link_name</td>
		<td>link name</td>
	</tr>
	<tr>
		<td>len_mile</td>
		<td>link length (miles)</td>
	</tr>
	<tr>
		<td>count_jur</td>
		<td>count jurisdiction code</td>
	</tr>
	<tr>
		<td>count_stat</td>
		<td>count station number</td>
	</tr>
	<tr>
		<td>count_loc</td>
		<td>count location code</td>
	</tr>
	<tr>
		<td>ifc</td>
		<td>initial functional class</td>
	</tr>
	<tr>
		<td>ifc_desc</td>
		<td>initial functional class description</td>
	</tr>
	<tr>
		<td>ihov</td>
		<td>link operation type</td>
	</tr>
	<tr>
		<td>itruck</td>
		<td>truck restriction code</td>
	</tr>
	<tr>
		<td>post_speed</td>
		<td>posted speed limit</td>
	</tr>
	<tr>
		<td>iway</td>
		<td>one or two way operations</td>
	</tr>
	<tr>
		<td>imed</td>
		<td>median type</td>
	</tr>
	<tr>
		<td>from_node</td>
		<td>A node number</td>
	</tr>
	<tr>
		<td>from_nm</td>
		<td>cross street name at from end of link</td>
	</tr>
	<tr>
		<td>to_node</td>
		<td>B node number</td>
	</tr>
	<tr>
		<td>to_nm</td>
		<td>cross street name at to end of link</td>
	</tr>
	<tr>
		<td>total_flow</td>
		<td>total vehicle flow</td>
	</tr>
	<tr>
		<td>abTotFlow</td>
		<td>AB directional vehicle flow</td>
	</tr>
	<tr>
		<td>baTotFlow</td>
		<td>BA directional vehicle flow</td>
	</tr>
	<tr>
		<td>ab_vmt</td>
		<td>AB directional vehicle miles travelled</td>
	</tr>
	<tr>
		<td>ba_vmt</td>
		<td>BA directional vehicle miles travelled</td>
	</tr>
	<tr>
		<td>vmt</td>
		<td>total vehicle miles travelled</td>
	</tr>
	<tr>
		<td>ab_vht</td>
		<td>AB directional vehicle hours travelled</td>
	</tr>
	<tr>
		<td>ba_vht</td>
		<td>BA directional vehicle hours travlled</td>
	</tr>
	<tr>
		<td>vht</td>
		<td>total vehicle hours travelled</td>
	</tr>
	<tr>
		<td>ab_ea_flow</td>
		<td>AB directional vehicle flow for ABM early am time period</td>
	</tr>
	<tr>
		<td>ba_ea_flow</td>
		<td>BA directional vehicle flow for ABM early am time period</td>
	</tr>
	<tr>
		<td>ab_am_flow</td>
		<td>AB directional vehicle flow for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ba_am_flow</td>
		<td>BA directional vehicle flow for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ab_md_flow</td>
		<td>AB directional vehicle flow for ABM midday time period</td>
	</tr>
	<tr>
		<td>ba_md_flow</td>
		<td>BA directional vehicle flow for ABM midday time period</td>
	</tr>
	<tr>
		<td>ab_pm_flow</td>
		<td>AB directional vehicle flow for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ba_pm_flow</td>
		<td>BA directional vehicle flow for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ab_ev_flow</td>
		<td>AB directional vehicle flow for ABM evening time period</td>
	</tr>
	<tr>
		<td>ba_ev_flow</td>
		<td>BA directional vehicle flow for ABM evening time period</td>
	</tr>
	<tr>
		<td>abAutoFlow</td>
		<td>AB directional vehicle flow for autos (sov, sr2, sr3)</td>
	</tr>
	<tr>
		<td>baAutoFlow</td>
		<td>BA directional vehicle flow for autos (sov, sr2, sr3)</td>
	</tr>
	<tr>
		<td>abSovFlow</td>
		<td>AB directional vehicle flow for single occupancy vehicles</td>
	</tr>
	<tr>
		<td>baSovFlow</td>
		<td>BA directional vehicle flow for single occupancy vehicles</td>
	</tr>
	<tr>
		<td>abHov2Flow</td>
		<td>AB directional vehicle flow for high occupancy (2 persons) vehicles</td>
	</tr>
	<tr>
		<td>baHov2Flow</td>
		<td>BA directional vehicle flow for high occupancy (2 persons) vehicles</td>
	</tr>
	<tr>
		<td>abHov3Flow</td>
		<td>AB directional vehicle flow for high occupancy (3+ persons) vehicles</td>
	</tr>
	<tr>
		<td>baHov3Flow</td>
		<td>BA directional vehicle flow for high occupancy (3+ persons) vehicles</td>
	</tr>
	<tr>
		<td>abTrucFlow</td>
		<td>AB directional vehicle flow for trucks</td>
	</tr>
	<tr>
		<td>baTrucFlow</td>
		<td>BA directional vehicle flow for trucks</td>
	</tr>
	<tr>
		<td>abBusFlow</td>
		<td>AB directional vehicle flow for preloaded bus</td>
	</tr>
	<tr>
		<td>baBusFlow</td>
		<td>BA directional vehicle flow for preloaded bus</td>
	</tr>
	<tr>
		<td>ab_ea_mph</td>
		<td>AB directional loaded speed (miles/hour) for ABM early am time period</td>
	</tr>
	<tr>
		<td>ba_ea_mph</td>
		<td>BA directional loaded speed (miles/hour) for ABM early am time period</td>
	</tr>
	<tr>
		<td>ab_am_mph</td>
		<td>AB directional loaded speed (miles/hour) for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ba_am_mph</td>
		<td>BA directional loaded speed (miles/hour) for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ab_md_mph</td>
		<td>AB directional loaded speed (miles/hour) for ABM midday time period</td>
	</tr>
	<tr>
		<td>ba_md_mph</td>
		<td>BA directional loaded speed (miles/hour) for ABM midday time period</td>
	</tr>
	<tr>
		<td>ab_pm_mph</td>
		<td>AB directional loaded speed (miles/hour) for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ba_pm_mph</td>
		<td>BA directional loaded speed (miles/hour) for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ab_ev_mph</td>
		<td>AB directional loaded speed (miles/hour) for ABM evening time period</td>
	</tr>
	<tr>
		<td>ba_ev_mph</td>
		<td>BA directional loaded speed (miles/hour) for ABM evening time period</td>
	</tr>
	<tr>
		<td>ab_ea_min</td>
		<td>AB directional loaded travel time (minutes) for ABM early am time period</td>
	</tr>
	<tr>
		<td>ba_ea_min</td>
		<td>BA directional loaded travel time (minutes) for ABM early am time period</td>
	</tr>
	<tr>
		<td>ab_am_min</td>
		<td>AB directional loaded travel time (minutes) for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ba_am_min</td>
		<td>BA directional loaded travel time (minutes) for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ab_md_min</td>
		<td>AB directional loaded travel time (minutes) for ABM midday time period</td>
	</tr>
	<tr>
		<td>ba_md_min</td>
		<td>BA directional loaded travel time (minutes) for ABM midday time period</td>
	</tr>
	<tr>
		<td>ab_pm_min</td>
		<td>AB directional loaded travel time (minutes) for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ba_pm_min</td>
		<td>BA directional loaded travel time (minutes) for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ab_ev_min</td>
		<td>AB directional loaded travel time (minutes) for ABM evening time period</td>
	</tr>
	<tr>
		<td>ba_ev_min</td>
		<td>BA directional loaded travel time (minutes) for ABM evening time period</td>
	</tr>
	<tr>
		<td>ab_ea_lane</td>
		<td>AB directional lanes for ABM early am time period</td>
	</tr>
	<tr>
		<td>ba_ea_lane</td>
		<td>BA directional lanes for ABM early am time period</td>
	</tr>
	<tr>
		<td>ab_am_lane</td>
		<td>AB directional lanes for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ba_am_lane</td>
		<td>BA directional lanes for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ab_md_lane</td>
		<td>AB directional lanes for ABM midday time period</td>
	</tr>
	<tr>
		<td>ba_md_lane</td>
		<td>BA directional lanes for ABM midday time period</td>
	</tr>
	<tr>
		<td>ab_pm_lane</td>
		<td>AB directional lanes for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ba_pm_lane</td>
		<td>BA directional lanes for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ab_ev_lane</td>
		<td>AB directional lanes for ABM evening time period</td>
	</tr>
	<tr>
		<td>ba_ev_lane</td>
		<td>BA directional lanes for ABM evening time period</td>
	</tr>
	<tr>
		<td>ab_ea_voc</td>
		<td>AB directional volume to capacity for ABM early am time period</td>
	</tr>
	<tr>
		<td>ba_ea_voc</td>
		<td>BA directional volume to capacity for ABM early am time period</td>
	</tr>
	<tr>
		<td>ab_am_voc</td>
		<td>AB directional volume to capacity for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ba_am_voc</td>
		<td>BA directional volume to capacity for ABM am peak time period</td>
	</tr>
	<tr>
		<td>ab_md_voc</td>
		<td>AB directional volume to capacity for ABM midday time period</td>
	</tr>
	<tr>
		<td>ba_md_voc</td>
		<td>BA directional volume to capacity for ABM midday time period</td>
	</tr>
	<tr>
		<td>ab_pm_voc</td>
		<td>AB directional volume to capacity for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ba_pm_voc</td>
		<td>BA directional volume to capacity for ABM pm peak time period</td>
	</tr>
	<tr>
		<td>ab_ev_voc</td>
		<td>AB directional volume to capacity for ABM evening time period</td>
	</tr>
	<tr>
		<td>ba_ev_voc</td>
		<td>BA directional volume to capacity for ABM evening time period</td>
	</tr>
	<tr>
		<td>geometry</td>
		<td>linestring geometry of highway link</td>
	</tr>
</table>

<a id="126"></a>
### Loaded Highway Network by ABM Five Time of Day - `hwyload_<<TOD>>.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>ID1</td>
		<td>unique identifier of highway link</td>
	</tr>
	<tr>
		<td>AB_Flow_PCE</td>
		<td>AB directional flow passenger car equivalents</td>
	</tr>
	<tr>
		<td>BA_Flow_PCE</td>
		<td>BA directional flow passenger car equivalents</td>
	</tr>
	<tr>
		<td>AB_Time</td>
		<td>AB directional loaded travel time (minutes)</td>
	</tr>
	<tr>
		<td>BA_Time</td>
		<td>BA directional loaded travel time (minutes)</td>
	</tr>
	<tr>
		<td>AB_VOC</td>
		<td>AB directional volume to capacity</td>
	</tr>
	<tr>
		<td>BA_VOC</td>
		<td>BA directional volume to capacity</td>
	</tr>
	<tr>
		<td>AB_V_Dist_T</td>
		<td>AB directional vehicle miles of travel</td>
	</tr>
	<tr>
		<td>BA_V_Dist_T</td>
		<td>BA directional vehicle miles of travel</td>
	</tr>
	<tr>
		<td>AB_VHT</td>
		<td>AB directional vehicle hours of travel</td>
	</tr>
	<tr>
		<td>BA_VHT</td>
		<td>BA directional vehicle hours of travel</td>
	</tr>
	<tr>
		<td>AB_Speed</td>
		<td>AB directional loaded speed</td>
	</tr>
	<tr>
		<td>BA_Speed</td>
		<td>BA directional loaded speed</td>
	</tr>
	<tr>
		<td>AB_VDF</td>
		<td>AB directional volume delay function</td>
	</tr>
	<tr>
		<td>BA_VDF</td>
		<td>BA directional volume delay function</td>
	</tr>
	<tr>
		<td>AB_MSA_Flow</td>
		<td>AB directional average of iterations flow</td>
	</tr>
	<tr>
		<td>BA_MSA_Flow</td>
		<td>BA directional average of iterations flow</td>
	</tr>
	<tr>
		<td>AB_MSA_Time</td>
		<td>AB directional average of iterations loaded travel time</td>
	</tr>
	<tr>
		<td>BA_MSA_Time</td>
		<td>BA directional average of iterations loaded travel time</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_NTPL</td>
		<td>AB directional flow for drive alone non-transponder low value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_NTPL</td>
		<td>BA directional flow for drive alone non-transponder low value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_TPL</td>
		<td>AB directional flow for drive alone transponder low value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_TPL</td>
		<td>BA directional flow for drive alone transponder low value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SR2L</td>
		<td>AB directional flow for shared ride 2 low value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SR2L</td>
		<td>BA directional flow for shared ride 2 low value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SR3L</td>
		<td>AB directional flow for shared ride 3+ low value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SR3L</td>
		<td>BA directional flow for shared ride 3+ low value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_NTPM</td>
		<td>AB directional flow for drive alone non-transponder medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_NTPM</td>
		<td>BA directional flow for drive alone non-transponder medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_TPM</td>
		<td>AB directional flow for drive alone transponder medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_TPM</td>
		<td>BA directional flow for drive alone transponder medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SR2M</td>
		<td>AB directional flow for shared ride 2 medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SR2M</td>
		<td>BA directional flow for shared ride 2 medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SR3M</td>
		<td>AB directional flow for shared ride 3+ medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SR3M</td>
		<td>BA directional flow for shared ride 3+ medium value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_NTPH</td>
		<td>AB directional flow for drive alone non-transponder high value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_NTPH</td>
		<td>BA directional flow for drive alone non-transponder high value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_TPH</td>
		<td>AB directional flow for drive alone transponder high value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_TPH</td>
		<td>BA directional flow for drive alone transponder high value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SR2H</td>
		<td>AB directional flow for shared ride 2 high value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SR2H</td>
		<td>BA directional flow for shared ride 2 high value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_SR3H</td>
		<td>AB directional flow for shared ride 3+ high value of time vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_SR3H</td>
		<td>BA directional flow for shared ride 3+ high value of time vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_lhd</td>
		<td>AB directional flow for light heavy duty truck vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_lhd</td>
		<td>BA directional flow for light heavy duty truck vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_mhd</td>
		<td>AB directional flow for medium heavy duty truck vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_mhd</td>
		<td>BA directional flow for medium heavy duty truck vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow_hhd</td>
		<td>AB directional flow for heavy heavy duty truck vehicle class</td>
	</tr>
	<tr>
		<td>BA_Flow_hhd</td>
		<td>BA directional flow for heavy heavy duty truck vehicle class</td>
	</tr>
	<tr>
		<td>AB_Flow</td>
		<td>AB directional flow</td>
	</tr>
	<tr>
		<td>BA_Flow</td>
		<td>BA directional flow</td>
	</tr>
</table>

<a id="127"></a>
### Individual Model Tour List - `individualTours.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>personID</td>
		<td>unique identifier of person</td>
	</tr>
	<tr>
		<td>tourCategory</td>
		<td>tour category</td>
	</tr>
	<tr>
		<td>tourPurpose</td>
		<td>tour purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>tour mode</td>
	</tr>
</table>

<a id="128"></a>
### Individual Model Trip List - `individualTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>personID</td>
		<td>unique identifier of person</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>stopID</td>
		<td>unique identifier of stop within tour</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>tripPurposeOrigin</td>
		<td>trip origin purpose</td>
	</tr>
	<tr>
		<td>tripPurposeDestination</td>
		<td>trip destination purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>microMobilityTransitAccess</td>
		<td>mode (walk/micro-mobility/micro-transit) used for transit access on trip, if applicable</td>
	</tr>
	<tr>
		<td>microMobilityTransitEgress</td>
		<td>mode (walk/micro-mobility/micro-transit) used for transit egress on trip, if applicable</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>costParking</td>
		<td>cost ($) spent on parking on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeAutoTerminalWalk</td>
		<td>time (minute) walking associated with terminus of auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceAutoTerminalWalk</td>
		<td>distance (miles) walking associated with terminus of auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="129"></a>
### Internal-External Model Tour List - `internalExternalTours.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>personID</td>
		<td>unique identifier of person</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>tour mode</td>
	</tr>
</table>

<a id="130"></a>
### Internal-External Model Trip List - `internalExternalTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>personID</td>
		<td>unique identifier of person</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>stopID</td>
		<td>unique identifier of stop within tour</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="131"></a>
### Joint Model Tour List - `jointTours.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>hhID</td>
		<td>unique identifier of household</td>
	</tr>
	<tr>
		<td>tourParticipants</td>
		<td>space separated list of unique identifiers of persons within household on tour</td>
	</tr>
	<tr>
		<td>tourCategory</td>
		<td>tour category</td>
	</tr>
	<tr>
		<td>tourPurpose</td>
		<td>tour purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>tour mode</td>
	</tr>
</table>

<a id="132"></a>
### Joint Model Trip List - `jointTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>personID</td>
		<td>unique identifier of person</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>stopID</td>
		<td>unique identifier of stop within tour</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>tripPurposeOrigin</td>
		<td>trip origin purpose</td>
	</tr>
	<tr>
		<td>tripPurposeDestination</td>
		<td>trip destination purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>costParking</td>
		<td>cost ($) spent on parking on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeAutoTerminalWalk</td>
		<td>time (minute) walking associated with terminus of auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceAutoTerminalWalk</td>
		<td>distance (miles) walking associated with terminus of auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="133"></a>
### MGRA-Based Land Use Input File - `mgraBasedInput.csv`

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
        <td>hotelroomtotal</td>
        <td>Total number of hotel rooms</td>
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
        <td>remoteAVParking</td>
        <td>
            Remote AV parking available at MGRA:<br>
            0 = Not available<br>
            1 = Available
        </td>
    </tr>
    <tr>
        <td>refueling_stations</td>
        <td>Number of refueling stations at MGRA</td>
    </tr>
    <tr>
        <td>totint</td>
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

<a id="134"></a>
### Synthetic Population - `persons.csv`

<table>
    <tr>
        <th>Column Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>personId</td>
        <td>unique identifier of person</td>
    </tr>
    <tr>
        <td>hhId</td>
        <td>unique identifier of household</td>
    </tr>
    <tr>
        <td>personNumber</td>
        <td>unique identifier of person within household</td>
    </tr>
    <tr>
        <td>age</td>
        <td>age</td>
    </tr>
    <tr>
        <td>sex</td>
        <td>sex</td>
    </tr>
    <tr>
        <td>militaryStatus</td>
        <td>military status</td>
    </tr>
    <tr>
        <td>employmentStatus</td>
        <td>employment status</td>
    </tr>
    <tr>
        <td>studentStatus</td>
        <td>student status</td>
    </tr>
    <tr>
        <td>abmPersonType</td>
        <td>ABM person type</td>
    </tr>
    <tr>
        <td>education</td>
        <td>highest level of education</td>
    </tr>
    <tr>
        <td>grade</td>
        <td>current school grade</td>
    </tr>
    <tr>
        <td>weeks</td>
        <td>weeks worked per year</td>
    </tr>
    <tr>
        <td>hours</td>
        <td>hours worked per week</td>
    </tr>
    <tr>
        <td>race</td>
        <td>race</td>
    </tr>
    <tr>
        <td>hispanic</td>
        <td>hispanic ethnicity</td>
    </tr>
    <tr>
        <td>abmActivityPattern</td>
        <td>ABM coordinated daily activity pattern model result</td>
    </tr>
    <tr>
        <td>freeParkingChoice</td>
        <td>ABM free parking choice model result, if applicable</td>
    </tr>
    <tr>
        <td>parkingReimbursementPercentage</td>
        <td>ABM free parking choice model employer parking reimbursement percentage result, if applicable</td>
    </tr>
    <tr>
        <td>telecommuteChoice</td>
        <td>ABM telecommute model result, if applicable</td>
    </tr>
    <tr>
        <td>workSegment</td>
        <td>employment industry, if applicable</td>
    </tr>
    <tr>
        <td>schoolSegment</td>
        <td>school district, if applicable</td>
    </tr>
    <tr>
        <td>workLocation</td>
        <td>ABM work location choice model MGRA result, if applicable</td>
    </tr>
    <tr>
        <td>schoolLocation</td>
        <td>ABM school location choice model MGRA result, if applicable</td>
    </tr>
</table>

<a id="135"></a>
### Aggregated Transit Flow Table - `transit_aggflow.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MODE</td>
		<td>Transit mode (BUS, PREM, ALLPEN)</td>
	</tr>
	<tr>
		<td>ACCESSMODE</td>
		<td>Access mode (WLK, PNR, KNR)</td>
	</tr>
	<tr>
		<td>TOD</td>
		<td>Time of day (EA, AM, MD, PM, EV)</td>
	</tr>
	<tr>
		<td>LINK_ID</td>
		<td>Link ID</td>
	</tr>
	<tr>
		<td>AB_TransitFlow</td>
		<td>A-B Direction Transit Flow</td>
	</tr>
	<tr>
		<td>BA_TransitFlow</td>
		<td>B-A Direction Transit Flow</td>
	</tr>
	<tr>
		<td>AB_NonTransit</td>
		<td>A-B Direction Non Transit Flow</td>
	</tr>
	<tr>
		<td>BA_NonTransit</td>
		<td>B-A Direction Non Transit Flow</td>
	</tr>
	<tr>
		<td>AB_TotalFlow</td>
		<td>A-B Direction Total Flow</td>
	</tr>
	<tr>
		<td>BA_TotalFlow</td>
		<td>B-A Direction Total Flow</td>
	</tr>
	<tr>
		<td>AB_Access_Walk_Flow</td>
		<td>A-B Direction Access Walk Flow</td>
	</tr>
	<tr>
		<td>BA_Access_Walk_Flow</td>
		<td>B-A Direction Access Walk Flow</td>
	</tr>
	<tr>
		<td>AB_Xfer_Walk_Flow</td>
		<td>A-B Direction Transfer Walk Flow</td>
	</tr>
	<tr>
		<td>BA_Xfer_Walk_Flow</td>
		<td>B-A Direction Transfer Walk Flow</td>
	</tr>
	<tr>
		<td>AB_Egress_Walk_Flow</td>
		<td>A-B Direction Egress Walk Flow</td>
	</tr>
	<tr>
		<td>BA_Egress_Walk_Flow</td>
		<td>B-A Direction Egress Walk Flow</td>
	</tr>
</table>

<a id="136"></a>
### Transit Flow Table - `transit_flow.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MODE</td>
		<td>Transit mode (BUS, PREM, ALLPEN)</td>
	</tr>
	<tr>
		<td>ACCESSMODE</td>
		<td>Access mode (WLK, PNR, KNR)</td>
	</tr>
	<tr>
		<td>TOD</td>
		<td>Time of day (EA, AM, MD, PM, EV)</td>
	</tr>
	<tr>
		<td>ROUTE</td>
		<td>Sequential Route Number</td>
	</tr>
	<tr>
		<td>FROM_STOP</td>
		<td>From Stop ID</td>
	</tr>
	<tr>
		<td>TO_STOP</td>
		<td>To Stop ID</td>
	</tr>
	<tr>
		<td>CENTROID</td>
		<td>Centroid</td>
	</tr>
	<tr>
		<td>FROMMP</td>
		<td>from milepost</td>
	</tr>
	<tr>
		<td>TOMP</td>
		<td>to milepost</td>
	</tr>
	<tr>
		<td>TRANSITFLOW</td>
		<td>Transit flow</td>
	</tr>
	<tr>
		<td>BASEIVTT</td>
		<td>Base in-vehicle time</td>
	</tr>
	<tr>
		<td>COST</td>
		<td>Cost</td>
	</tr>
	<tr>
		<td>VOC</td>
		<td>Volume to Capacity</td>
	</tr>
</table>

<a id="137"></a>
### On and Off Transit File - `transit_onoff.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>MODE</td>
		<td>Transit mode (BUS, PREM, ALLPEN)</td>
	</tr>
	<tr>
		<td>ACCESSMODE</td>
		<td>Access mode (WLK, PNR, KNR)</td>
	</tr>
	<tr>
		<td>TOD</td>
		<td>Time of day (EA, AM, MD, PM, EV)</td>
	</tr>
	<tr>
		<td>ROUTE</td>
		<td>Sequential Route Number</td>
	</tr>
	<tr>
		<td>STOP</td>
		<td>Stop ID</td>
	</tr>
	<tr>
		<td>BOARDINGS</td>
		<td>Number of boardings</td>
	</tr>
	<tr>
		<td>ALIGHTINGS</td>
		<td>Number of alightings</td>
	</tr>
	<tr>
		<td>WALKACCESSON</td>
		<td>Number of walk access boardings</td>
	</tr>
	<tr>
		<td>DIRECTTRANSFERON</td>
		<td>Number of transfer boardings</td>
	</tr>
	<tr>
		<td>WALKTRANSFERON</td>
		<td>Number of walk transfer boardings</td>
	</tr>
	<tr>
		<td>DIRECTTRANSFEROFF</td>
		<td>Number of transfer alightings</td>
	</tr>
	<tr>
		<td>WALKTRANSFEROFF</td>
		<td>Number of walk transfer alightings</td>
	</tr>
	<tr>
		<td>EGRESSOFF</td>
		<td>Number of walk egress alightings</td>
	</tr>
</table>

<a id="138"></a>
### Transit Link File - `transitLink.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>trcovID</td>
		<td>transit link ID, unique with AB direction field</td>
	</tr>
	<tr>
		<td>AB</td>
		<td>1/0 indicator of AB directionality</td>
	</tr>
	<tr>
		<td>geometry</td>
		<td>transit link linestring geometry</td>
	</tr>
</table>

<a id="139"></a>
### Transit Park and Ride Table - `transitPNR.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tapID</td>
		<td>transit access point (TAP) ID</td>
	</tr>
	<tr>
		<td>lotID</td>
		<td>transit park and ride parking lot ID</td>
	</tr>
	<tr>
		<td>lotTAZ</td>
		<td>TAZ geography park and ride lot resides in</td>
	</tr>
	<tr>
		<td>timeFiveTod</td>
		<td>ABM five time of day time period</td>
	</tr>
	<tr>
		<td>capacity</td>
		<td>parking lot vehicle capacity</td>
	</tr>
	<tr>
		<td>distance</td>
		<td>distance (miles) from parking lot to transit access point</td>
	</tr>
	<tr>
		<td>vehicles</td>
		<td>number of vehicles parked in parking lot</td>
	</tr>
</table>

<a id="140"></a>
### Transit Route File - `transitRoute.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Route_ID</td>
		<td>transit route ID</td>
	</tr>
	<tr>
		<td>Route_Name</td>
		<td>route number (first three digits), direction(1/2), and configuration (last two digits)</td>
	</tr>
	<tr>
		<td>Mode</td>
		<td>line haul mode of route:<br>
			4 = coaster<br>
			5 = sprinter/trolley<br>
			8 = prem express<br>
			9 = regular express<br>
			10 = local bus</td>
	</tr>
	<tr>
		<td>AM_Headway</td>
		<td>ABM five time of day am peak time period headway</td>
	</tr>
	<tr>
		<td>PM_Headway</td>
		<td>ABM five time of day pm peak time period headway</td>
	</tr>
	<tr>
		<td>OP_Headway</td>
		<td>ABM five time of day midday time period headway</td>
	</tr>
	<tr>
		<td>Night_Headway</td>
		<td>ABM five time of day early am and evening time period headway</td>
	</tr>
	<tr>
		<td>Night_Hours</td>
		<td>hours of transit route operation during ABM five time of day early am and evening time periods</td>
	</tr>
	<tr>
		<td>Config</td>
		<td>route number (first three digits), direction(1/2), and configuration (last two digits)</td>
	</tr>
	<tr>
		<td>Fare</td>
		<td>transit fare cost ($) of route</td>
	</tr>
	<tr>
		<td>geometry</td>
		<td>transit route linestring geometry</td>
	</tr>
</table>

<a id="141"></a>
### Transit Stop File - `transitStop.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Stop_ID</td>
		<td>transit stop ID</td>
	</tr>
	<tr>
		<td>Route_ID</td>
		<td>transit route ID</td>
	</tr>
	<tr>
		<td>Link_ID</td>
		<td>transit link ID</td>
	</tr>
	<tr>
		<td>Pass_Count</td>
		<td></td>
	</tr>
	<tr>
		<td>Milepost</td>
		<td>mile post</td>
	</tr>
	<tr>
		<td>Longitude</td>
		<td>longitude of stop location</td>
	</tr>
	<tr>
		<td>Latitude</td>
		<td>latitude of stop location</td>
	</tr>
	<tr>
		<td>NearNode</td>
		<td>transit node ID</td>
	</tr>
	<tr>
		<td>FareZone</td>
		<td>fare zone</td>
	</tr>
	<tr>
		<td>StopName</td>
		<td>name of transit stop</td>
	</tr>
	<tr>
		<td>geometry</td>
		<td>transit stop point geometry</td>
	</tr>
</table>

<a id="142"></a>
### Transit TAP File - `transitTap.csv`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tapID</td>
		<td>transit access point (TAP) ID</td>
	</tr>
	<tr>
		<td>geometry</td>
		<td>transit access point (TAP) point geometry</td>
	</tr>
</table>

<a id="143"></a>
### Truck Model Trip List - `truckTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="144"></a>
### Visitor Model Tour List - `visitorTours.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>segment</td>
		<td>tour segment/category</td>
	</tr>
	<tr>
		<td>tourPurpose</td>
		<td>tour purpose</td>
	</tr>
	<tr>
		<td>partySize</td>
		<td>number of persons in tour party</td>
	</tr>
	<tr>
		<td>income</td>
		<td>income category of persons in tour party</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>arriveTimeAbmHalfHour</td>
		<td>trip arrival time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>arriveTimeFiveTod</td>
		<td>trip arrival time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>tourMode</td>
		<td>tour mode</td>
	</tr>
</table>

<a id="145"></a>
### Visitor Model Trip List - `visitorTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>tourID</td>
		<td>unique identifier of tour</td>
	</tr>
	<tr>
		<td>stopID</td>
		<td>unique identifier of stop within tour</td>
	</tr>
	<tr>
		<td>inbound</td>
		<td>boolean indicator of inbound directionality of trip</td>
	</tr>
	<tr>
		<td>tripPurposeOrigin</td>
		<td>trip origin purpose</td>
	</tr>
	<tr>
		<td>tripPurposeDestination</td>
		<td>trip destination purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>boardingTAP</td>
		<td>trip boarding TAP, if applicable</td>
	</tr>
	<tr>
		<td>alightingTAP</td>
		<td>trip alighting TAP, if applicable</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>costParking</td>
		<td>cost ($) spent on parking on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareDrive</td>
		<td>cost ($) spent on auto mode(s) fares (taxi, TNC, etc...) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWaitDrive</td>
		<td>time (minutes) waiting associated with auto mode(s) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInVehicle</td>
		<td>time (minutes) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTier1TransitInVehicle</td>
		<td>time (minutes) travelled in Tier 1 transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeFreewayRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Freeway Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeArterialRapidTransitInVehicle</td>
		<td>time (minutes) travelled in Arterial Rapid Transit transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeExpressBusTransitInVehicle</td>
		<td>time (minutes) travelled in Express Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLocalBusTransitInVehicle</td>
		<td>time (minutes) travelled in Local Bus transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeLightRailTransitInVehicle</td>
		<td>time (minutes) travelled in Light Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeCommuterRailTransitInVehicle</td>
		<td>time (minutes) travelled in Commuter Rail transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitInitialWait</td>
		<td>time (minutes) initially waiting (post-arrival at first TAP) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWait</td>
		<td>time (minutes) waiting (including initial wait time) associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalk</td>
		<td>time (minutes) walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitInVehicle</td>
		<td>distance (miles) travelled in transit vehicle on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalk</td>
		<td>distance (miles) travelled walking associated with transit (excluding access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransit</td>
		<td>cost ($) spent on transit fares on trip, if applicable</td>
	</tr>
	<tr>
		<td>transfersTransit</td>
		<td>number of transfers associated with transit on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDriveTransit</td>
		<td>time (minutes) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceDriveTransit</td>
		<td>distance (miles) travelled via auto mode(s) associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitWalkAccessEgress</td>
		<td>time (minutes) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitWalkAccessEgress</td>
		<td>distance (miles) travelled via walk mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMMAccessEgress</td>
		<td>time (minutes) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMMAccessEgress</td>
		<td>distance (miles) travelled via micro-mobility mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMMAccessEgress</td>
		<td>cost ($) spent on micro-mobility mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTransitMTAccessEgress</td>
		<td>time (minutes) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceTransitMTAccessEgress</td>
		<td>distance (miles) travelled via micro-transit mode associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareTransitMTAccessEgress</td>
		<td>cost ($) spent on micro-transit mode fares associated with transit (access/egress) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeWalk</td>
		<td>time (minutes) travelled using walk mode (excluding walk time associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceWalk</td>
		<td>distance (miles) travelled using walk mode (excluding walk distance associated with auto and transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMM</td>
		<td>time (minutes) travelled using micro-mobility mode (excluding micro-mobility time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMM</td>
		<td>distance (miles) travelled using micro-mobility mode (excluding micro-mobility distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMM</td>
		<td>cost ($) spent on micro-mobility mode fares (excluding micro-mobility fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeMT</td>
		<td>time (minutes) travelled using micro-transit mode (excluding micro-transit time associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceMT</td>
		<td>distance (miles) travelled using micro-transit mode (excluding micro-transit distance associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>costFareMT</td>
		<td>cost ($) spent on micro-transit mode fares (excluding micro-transit fares associated with transit modes) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeBike</td>
		<td>time (minutes) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>distanceBike</td>
		<td>distance (miles) travelled using bicycle mode on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="146"></a>
### Zombie 0-passenger AV Trip List - `zombieAVTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>hhID</td>
		<td>unique identifier of household that owns the autonomous vehicle</td>
	</tr>
	<tr>
		<td>vehID</td>
		<td>unique identifier of autonomous vehicle within household</td>
	</tr>
	<tr>
		<td>vehicleTripID</td>
		<td>unique identifier of trip within vehicle</td>
	</tr>
	<tr>
		<td>originIsHome</td>
		<td>boolean indicator if trip origin is home location</td>
	</tr>
	<tr>
		<td>destinationIsHome</td>
		<td>boolean indicator if trip destination is home location</td>
	</tr>
	<tr>
		<td>originIsRemoteParking</td>
		<td>boolean indicator if trip origin is remote parking location</td>
	</tr>
	<tr>
		<td>destinationIsRemoteParking</td>
		<td>boolean indicator if trip destination is remote parking location</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>costParking</td>
		<td>cost ($) spent on parking on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a id="147"></a>
### Zombie 0-passenger TNC Trip List - `zombieTNCTrips.csv`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>tripID</td>
		<td>unique identifier of trip</td>
	</tr>
	<tr>
		<td>originPurpose</td>
		<td>trip origin purpose</td>
	</tr>
	<tr>
		<td>destinationPurpose</td>
		<td>trip destination purpose</td>
	</tr>
	<tr>
		<td>departTimeAbmHalfHour</td>
		<td>trip departure time ABM half hour period</td>
	</tr>
	<tr>
		<td>departTimeFiveTod</td>
		<td>trip departure time ABM five time of day period</td>
	</tr>
	<tr>
		<td>originMGRA</td>
		<td>trip origin MGRA</td>
	</tr>
	<tr>
		<td>destinationMGRA</td>
		<td>trip destination MGRA</td>
	</tr>
	<tr>
		<td>parkingMGRA</td>
		<td>trip parking MGRA, if applicable</td>
	</tr>
	<tr>
		<td>originTAZ</td>
		<td>trip origin TAZ</td>
	</tr>
	<tr>
		<td>destinationTAZ</td>
		<td>trip destination TAZ</td>
	</tr>
	<tr>
		<td>parkingTAZ</td>
		<td>trip parking TAZ, if applicable</td>
	</tr>
	<tr>
		<td>tripMode</td>
		<td>trip mode</td>
	</tr>
	<tr>
		<td>valueOfTimeCategory</td>
		<td>trip value of time category</td>
	</tr>
	<tr>
		<td>transponderAvailable</td>
		<td>boolean indicator of toll transponder availability on trip</td>
	</tr>
	<tr>
		<td>avUsed</td>
		<td>boolean indicator of autonomous vehicle usage on trip</td>
	</tr>
	<tr>
		<td>weightTrip</td>
		<td>weight of record to use for trip metrics</td>
	</tr>
	<tr>
		<td>weightPersonTrip</td>
		<td>weight of record to use for person trip metrics</td>
	</tr>
	<tr>
		<td>timeDrive</td>
		<td>time (minutes) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>distanceDrive</td>
		<td>distance (miles) travelled using auto mode(s) on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costTollDrive</td>
		<td>cost ($) spent on auto mode(s) tolls on trip (excluding transit access/egress), if applicable</td>
	</tr>
	<tr>
		<td>costOperatingDrive</td>
		<td>cost ($) spent on auto mode(s) operation (gas/maintenance/fees) on trip, if applicable</td>
	</tr>
	<tr>
		<td>timeTotal</td>
		<td>time (minutes) travelled on trip</td>
	</tr>
	<tr>
		<td>distanceTotal</td>
		<td>distance (miles) travelled on trip</td>
	</tr>
	<tr>
		<td>costTotal</td>
		<td>cost ($) of trip</td>
	</tr>
</table>

<a href="#top">Go To Top</a>