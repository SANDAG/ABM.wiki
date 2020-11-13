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
* <a href="#125">Truck Trips</a>
* <a href="#126">Commercial Vehicle Model Trips</a>
* <a href="#127">TAZ to TAP File</a>
* <a href="#128">Highway Network</a>
* <a href="#129">Highway Flow File by Time Period</a>
* <a href="#130">On and Off Transit File</a>
* <a href="#131">Transit Flow Table</a>
* <a href="#132">Aggregated Flow Table</a>
* <a href="#133">Transit Stops File</a>
* <a href="#134">Transit Route File</a>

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
### Truck Trips - `TRUCKTRIP.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>OTAZ</td>
		<td>Origin TAZ</td>
	</tr>
	<tr>
		<td>DTAZ</td>
		<td>Destination TAZ</td>
	</tr>
	<tr>
		<td>TOD</td>
		<td>
			Tiime of day:<br>
			EA = Early AM<br>
			AM = AM Peak<br>
			MD = Mid-day<br>
			PM = PM Peak<br>
			EV = Evening/Late Night
		</td>
	</tr>
	<tr>
		<td>MODE</td>
		<td>
			Mode:<br>
			lhdt = Light-heavy truck<br>
			mhdt = Medium-heavy truck<br>
			hhdt = Heavy-heavy truck
		</td>
	</tr>
	<tr>
		<td>TRIPS</td>
		<td>Number of trips</td>
	</tr>
	<tr>
		<td>TIME</td>
		<td>Travel time (minutes)</td>
	</tr>
	<tr>
		<td>DIST</td>
		<td>Travel distance (miles)</td>
	</tr>
	<tr>
		<td>AOC</td>
		<td>Auto operating cost</td>
	</tr>
	<tr>
		<td>TOLLCOST</td>
		<td>Toll cost (cents?)</td>
	</tr>
</table>

<a id="126"></a>
### Commercial Vehicle Model Trips - `CVM_TRIPS.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>SerialNo</td>
		<td>Tour id</td>
	</tr>
	<tr>
		<td>Trip</td>
		<td>Trip id</td>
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
		<td>Model</td>
		<td></td>
	</tr>
	<tr>
		<td>StartTime</td>
		<td>continuous start time of trip</td>
	</tr>
	<tr>
		<td>HomeZone</td>
		<td>Tour origin TAZ (13-4996)</td>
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
		<td>Person</td>
		<td></td>
	</tr>
	<tr>
		<td>Tour</td>
		<td>Tour number</td>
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
		<td>TollAvailable</td>
		<td>
			Boolean of toll availability - Always True:<br>
			TRUE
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
		<td>TourType</td>
		<td>
			Tour type/purpose:<br>
			G = Goods<br>
			S = Service<br>
			O = Other
		</td>
	</tr>
	<tr>
		<td>TripTime</td>
		<td>
			Trip time by truck type and toll eligibility<br>
			CVM_&lt;&lt;time_period&gt;&gt;:&lt;&lt;Mode&gt;&gt;&lt;&lt;TripMode&gt;&gt;
		</td>
	</tr>
	<tr>
		<td>TripMode</td>
		<td>
			Always Non-Toll:<br>
			NT = Non-Toll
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
		<td>TIME</td>
		<td>Total travel time (minutes)</td>
	</tr>
	<tr>
		<td>DIST</td>
		<td>Total distance (miles)</td>
	</tr>
	<tr>
		<td>AOC</td>
		<td>Auto operating cost</td>
	</tr>
	<tr>
		<td>TOLLCOST</td>
		<td>Toll cost (cents?)</td>
	</tr>
	<tr>
		<td>TRIPS</td>
		<td>Number of trips</td>
	</tr>
</table>

<a id="127"></a>
### TAZ to TAP File - `TAZTOTAP.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>TAZ</td>
		<td>TAZ Id</td>
	</tr>
	<tr>
		<td>TAP</td>
		<td>TAP Id</td>
	</tr>
	<tr>
		<td>TIME</td>
		<td>Travel time (minutes)</td>
	</tr>
	<tr>
		<td>DISTANCE</td>
		<td>Travel distance (miles)</td>
	</tr>
	<tr>
		<td>MODE</td>
		<td>
			Travel mode:<br>
			4 = <br>
			5 = <br>
			6 = <br>
			8 = <br>
			9 = <br>
			10 = 
		</td>
	</tr>
</table>

<a id="128"></a>
### Highway Network - `HWYTCAD.CSV`

<table>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>...</td>
		<td>
			Refer to the <a href="input-files#esri-highway-network-link-input">ESRI Highway Network Link Input</a> Table
		</td>
	</tr>
	<tr>
		<td>relifac</td>
		<td></td>
	</tr>
	<tr>
		<td>ITOLL2_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>ITOLL3_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>ITOLL4_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>ITOLL5_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>ITOLL_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BACP_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BACX_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BATM_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BATX_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BALN_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BASCST_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BAH2CST_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA H3CST_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA STM_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA HTM_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA PRELOAD_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA _GCRatio</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA _Cycle</td>
		<td></td>
	</tr>
	<tr>
		<td>ALPHA1</td>
		<td></td>
	</tr>
	<tr>
		<td>BETA1</td>
		<td></td>
	</tr>
	<tr>
		<td>ALPHA2</td>
		<td></td>
	</tr>
	<tr>
		<td>BETA2</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA _GCRATIO_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA _Cycle_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>AB/BA _PF_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>ALPHA1_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>BETA1_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>ALPHA2_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
	<tr>
		<td>BETA2_&lt;&lt;time_period&gt;&gt;</td>
		<td></td>
	</tr>
</table>

<a id="129"></a>
### Highway Flow File by Time Period - `HWYLOAD_<<TIME PERIOD>>.CSV`
*where TIME PERIOD = EA, AM, MD, PM, EV*

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>ID1</td>
		<td>Unique link ID</td>
	</tr>
	<tr>
		<td>AB_Flow_PCE</td>
		<td>A-B Direction Flow Passenger Car Equivalents</td>
	</tr>
	<tr>
		<td>BA_Flow_PCE</td>
		<td>B-A Direction Flow Passenger Car Equivalents</td>
	</tr>
	<tr>
		<td>Tot_Flow_PCE</td>
		<td>Total Flow Passenger Car Equivalents</td>
	</tr>
	<tr>
		<td>AB_Time</td>
		<td>A-B Direction Loaded Travel Time</td>
	</tr>
	<tr>
		<td>BA_Time</td>
		<td>B-A Direction Loaded Travel Time</td>
	</tr>
	<tr>
		<td>Max_Time</td>
		<td>Max Time of both directions</td>
	</tr>
	<tr>
		<td>AB_VOC</td>
		<td>A-B Direction Volume to Capacity</td>
	</tr>
	<tr>
		<td>BA_VOC</td>
		<td>B-A Direction Volume to Capacity</td>
	</tr>
	<tr>
		<td>Max_VOC</td>
		<td>Max VOC of both direction</td>
	</tr>
	<tr>
		<td>AB_V_Dist_T</td>
		<td>A-B Direction Vehicle miles of Travel</td>
	</tr>
	<tr>
		<td>BA_V_Dist_T</td>
		<td>B-A Direction Vehicle miles of Travel</td>
	</tr>
	<tr>
		<td>AB_VHT</td>
		<td>A-B Direction Vehicle hours of Travel</td>
	</tr>
	<tr>
		<td>BA_VHT</td>
		<td>B-A Direction Vehicle hours of Travel</td>
	</tr>
	<tr>
		<td>AB_Speed</td>
		<td>A-B Direction Loaded Speed</td>
	</tr>
	<tr>
		<td>BA_Speed</td>
		<td>B-A Direction Loaded Speed</td>
	</tr>
	<tr>
		<td>AB_VDF</td>
		<td>A-B Direction Volume delay function</td>
	</tr>
	<tr>
		<td>BA_VDF</td>
		<td>B-A Direction Volume delay function</td>
	</tr>
	<tr>
		<td>AB_MSA_Flow</td>
		<td>A-B Direction Average of iterations Flow</td>
	</tr>
	<tr>
		<td>BA_MSA_Flow</td>
		<td>B-A Direction Average of iterations Flow</td>
	</tr>
	<tr>
		<td>AB_MSA_Time</td>
		<td>A-B Direction Average of iterations Loaded Travel time</td>
	</tr>
	<tr>
		<td>BA_MSA_Time</td>
		<td>B-A Direction Average of iterations Loaded Travel time</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_NTPL</td>
		<td>A-B Direction Flow for Drive Alone Non-Transponder Low VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_NTPL</td>
		<td>B-A Direction Flow for Drive Alone Non-Transponder Low VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_TPL</td>
		<td>A-B Direction Flow for Drive Alone Transponder Low VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_TPL</td>
		<td>B-A Direction Flow for Drive Alone Transponder Low VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SR2L</td>
		<td>A-B Direction Flow for Shared Ride 2 Low VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SR2L</td>
		<td>B-A Direction Flow for Shared Ride 2 Low VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SR3L</td>
		<td>A-B Direction Flow for Shared Ride 3 Low VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SR3L</td>
		<td>B-A Direction Flow for Shared Ride 3 Low VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_NTPM</td>
		<td>A-B Direction Flow for Drive Alone Non-Transponder Medium VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_NTPM</td>
		<td>B-A Direction Flow for Drive Alone Non-Transponder Medium VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_TPM</td>
		<td>A-B Direction Flow for Drive Alone Transponder Medium VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_TPM</td>
		<td>B-A Direction Flow for Drive Alone Transponder Medium VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SR2M</td>
		<td>A-B Direction Flow for Shared Ride 2 Medium VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SR2M</td>
		<td>B-A Direction Flow for Shared Ride 2 Medium VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SR3M</td>
		<td>A-B Direction Flow for Shared Ride 3 Medium VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SR3M</td>
		<td>B-A Direction Flow for Shared Ride 3 Medium VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_NTPH</td>
		<td>A-B Direction Flow for Drive Alone Non-Transponder High VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_NTPH</td>
		<td>B-A Direction Flow for Drive Alone Non-Transponder High VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SOV_TPH</td>
		<td>A-B Direction Flow for Drive Alone Transponder High VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SOV_TPH</td>
		<td>B-A Direction Flow for Drive Alone Transponder High VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SR2H</td>
		<td>A-B Direction Flow for Shared Ride 2 High VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SR2H</td>
		<td>B-A Direction Flow for Shared Ride 2 High VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_SR3H</td>
		<td>A-B Direction Flow for Shared Ride 3 High VOT</td>
	</tr>
	<tr>
		<td>BA_Flow_SR3H</td>
		<td>B-A Direction Flow for Shared Ride 3 High VOT</td>
	</tr>
	<tr>
		<td>AB_Flow_lhd</td>
		<td>A-B Direction Flow for Light Heavy Duty</td>
	</tr>
	<tr>
		<td>BA_Flow_lhd</td>
		<td>B-A Direction Flow for Light Heavy Duty</td>
	</tr>
	<tr>
		<td>AB_Flow_mhd</td>
		<td>A-B Direction Flow for Medium Heavy Duty</td>
	</tr>
	<tr>
		<td>BA_Flow_mhd</td>
		<td>B-A Direction Flow for Medium Heavy Duty</td>
	</tr>
	<tr>
		<td>AB_Flow_hhd</td>
		<td>A-B Direction Flow for Heavy Heavy Duty</td>
	</tr>
	<tr>
		<td>BA_Flow_hhd</td>
		<td>B-A Direction Flow for Heavy Heavy Duty</td>
	</tr>
	<tr>
		<td>AB_Flow</td>
		<td>A-B Direction Total Flow</td>
	</tr>
	<tr>
		<td>BA_Flow</td>
		<td>B-A direction Total Flow</td>
	</tr>
</table>

<a id="130"></a>
### On and Off Transit File - `TRANSIT_ONOFF.CSV`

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

<a id="131"></a>
### Transit Flow Table - `TRANSIT_FLOW.CSV`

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
		<td>FROM_MP</td>
		<td>From MP</td>
	</tr>
	<tr>
		<td>TO_MP</td>
		<td>To MP</td>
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

<a id="132"></a>
### Aggregated Flow Table - `TRANSIT_AGGFLOW.CSV`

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

<a id="133"></a>
### Transit Stops File - `TRSTOP.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Stop_ID</td>
		<td>Sequential Stop ID</td>
	</tr>
	<tr>
		<td>Route_ID</td>
		<td>Route Number</td>
	</tr>
	<tr>
		<td>Link_ID</td>
		<td>Link ID</td>
	</tr>
	<tr>
		<td>Pass_Count</td>
		<td></td>
	</tr>
	<tr>
		<td>Milepost</td>
		<td>Milepost</td>
	</tr>
	<tr>
		<td>Longitude</td>
		<td>Longitude of the stop</td>
	</tr>
	<tr>
		<td>Lattitude</td>
		<td>Lattitude of the stop</td>
	</tr>
	<tr>
		<td>NearNode</td>
		<td>Nearest node id</td>
	</tr>
	<tr>
		<td>FareZone</td>
		<td>Fare zone</td>
	</tr>
	<tr>
		<td>StopName</td>
		<td>Stop name</td>
	</tr>
</table>

<a id="134"></a>
### Transit Route File - `TRRT.CSV`

<table>
	<tr>
		<th>Column Name</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>Route_ID</td>
		<td>Sequential Route Number</td>
	</tr>
	<tr>
		<td>Route_Name</td>
		<td>Route name and configuration</td>
	</tr>
	<tr>
		<td>Mode</td>
		<td>
			Line Haul Mode of route:<br>
			4 = coaster<br>
			5 = sprinter/trolley<br>
			8 = prem express<br>
			9 = regular express<br>
			10 = local bus
		</td>
	</tr>
	<tr>
		<td>AM_Headway</td>
		<td>AM Period Headway</td>
	</tr>
	<tr>
		<td>PM_Headway</td>
		<td>PM Period Headway</td>
	</tr>
	<tr>
		<td>OP_Headway</td>
		<td>Off-peak period headway</td>
	</tr>
	<tr>
		<td>Config</td>
		<td>Same as Route_Name</td>
	</tr>
	<tr>
		<td>Fare</td>
		<td>Route fare</td>
	</tr>
</table>

<a href="#top">Go To Top</a>