#	Abstract 

### GET /states/all:
- **Params**:
    - time (opt)
    - icao24 (opt)
- **Response**: [ ]
    - icao24
    - callsign
    - origin_country
    - time_position
    - longitude
    - latitude
    - velocity
    - on_ground
    - true_track
### GET /flights/all:
- **Params**:
    - begin (req)
    - end (req)(time interval must be less than 2h)
- **Response**: [ ]
    - icao24
    - callsing
    - firstSeen
    - lastSeen
    - estDepartureAirport
    - estArrivalAirport
    - estDepartureAirportHorizDistance
    - estArrivalAirportHorizDistance
### GET /flights/aircraft:
- **Params**:
    - icao24 (req)
    - begin (req)
    - end (req)(time interval must be less than 30d)
- **Response**: [ ]
    - same as flights/all
### GET /flights/arrival:
- **Params**:
    - icao24 (req)
    - begin (req)
    - end (req)(time interval must be less than 7d)
- **Response**: [ ]
    - same as flights/all
### GET /flights/departure:
- **Params**:
    - icao24 (req)
    - begin (req)
    - end (req)(time interval must be less than 7d)
- **Response**: [ ]
    - same as flights/all

## All State Vectors

***Operation***

|	GET /states/all	      |
|	---	|

***Request***

|	Property	|
|	---	|
|	time	|
|	icao24	|	

***Response***

|  Property |
|  ---  |
| icao24 | 
| callsign |
| origin_country |
| last_contact | 
| longitude |
| latitude | 
| velocity | 

## Flights in Time Interval

***Operation***

|	GET /flights/all	      |
|	---	|

***Request***

|	Property	|	
|	---	|	
|	begin	|
|	end	|

The given time interval must not be larger than two hours!

***Response***

| Property |
|	---	|	
| icao24 | 
| firstSeen |
| estDepartureAirport |
| lastSeen |
| estArrivalAirport | 
| callsign | 
| estDepartureAirportHorizDistance |
| estDepartureAirportVertDistance |
| estArrivalAirportHorizDistance |
| estArrivalAirportVertDistance | 

## Flights by Aircraft

***Operation***

|	GET /flights/aircraft	      |
|	---	|

***Request***

|	Property	|	
|	---	|	
| icao24 | lower case |
|	begin	|	
|	end	|	

The given time interval must not be larger than 30 days!

***Response***

| Property |	
|	---	|
| icao24 | 
| firstSeen | 
| lastSeen |
| estArrivalAirport |
| callsign |
| estDepartureAirportHorizDistance | 
| estDepartureAirportVertDistance | 
| estArrivalAirportHorizDistance | 
| estArrivalAirportVertDistance | 

## Arrivals by Airport

***Operation***

|	GET /flights/arrival	      |
|	---	|

***Request***

|	Property	|
|	---	|	
| airport | 
|	begin	|	
|	end	|

The given time interval must not be larger than seven days!

***Response***

| Property |
|	---	|	
| icao24 |
| firstSeen |
| lastSeen |
| callsign |
| estDepartureAirportHorizDistance |
| estDepartureAirportVertDistance | 
| estArrivalAirportHorizDistance |
| estArrivalAirportVertDistance |

## Departures by Airport

***Operation***

|	GET /flights/departure	      |
|	---	|

***Request***

|	Property	|
|	---	|
| airport |
|	begin	|
|	end	|

The given time interval must not be larger than seven days!

***Response***

| Property |
|	---	|
| icao24 |
| firstSeen |
| lastSeen |
| callsign |
| estDepartureAirportHorizDistance | 
| estDepartureAirportVertDistance |
| estArrivalAirportHorizDistance |
| estArrivalAirportVertDistance |

#	All State Vectors

## Request parameters
|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|	
|	time	|	integer	|	The time in seconds since epoch (Unix time stamp to retrieve states for. Current time will be used if omitted.	|
|	icao24	|	string	|	One or more ICAO24 transponder addresses represented by a hex string (e.g. abc9f3). To filter multiple ICAO24 append the property once for each address. If omitted, the state vectors of all aircraft are returned.	|

In addition it is possibile to use a bounding box to delimit the area of interest.


|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|
|	lamin	|	float	|	lower bound for the latitude in decimal degrees	|
|	lomin	|	float	|	lower bound for the longitude in decimal degrees	|
|	lamax	|	float	|	upper bound for the latitude in decimal degrees	|
|	lomax	|	float	|	upper bound for the longitude in decimal degrees	|

## Response schema
| Index	| Property |	Type	| Description |
|	----	|	---	|	---	|	---	|
|	0	| 	icao24 	|	string	| Unique ICAO 24-bit address of the transponder in hex string representation.|
|	1	| 	callsign	|	string	|	Callsign of the vehicle (8 chars). Can be null if no callsign has been received.	|
|	2	| 	origin_country 	|	string	|	Country name inferred from the ICAO 24-bit address.	|
|	3	| 	time_position	|	int	|	Unix timestamp (seconds) for the last position update. Can be null if no position report was received by OpenSky within the past 15s.	|
|	4	| 	last_contact 	|	int	|	Unix timestamp (seconds) for the last update in general. This field is updated for any new, valid message received from the transponder.	|
|	5	|	longitude	|	float	|	WGS-84 longitude in decimal degrees. Can be null.	|
|	6	|	latitude	|	float	|	WGS-84 latitude in decimal degrees. Can be null.	|
|	7	|	baro_altitude	|	float	|	Barometric altitude in meters. Can be null.	|
|	8	|	on_ground	|	boolean	|	Boolean value which indicates if the position was retrieved from a surface position report.	|
|	9	|	velocity	|	float	|	Velocity over ground in m/s. Can be null.	|
|	10	|	true_track	|	float	|	True track in decimal degrees clockwise from north (north=0°). Can be null.	|
|	11	|	vertical_rate	|	float	|	Vertical rate in m/s. A positive value indicates that the airplane is climbing, a negative value indicates that it descends. Can be null.	|
|	12	|	sensors	|	int[]	|	IDs of the receivers which contributed to this state vector. Is null if no filtering for sensor was used in the request.	|
|	13	|	geo_altitude	|	float	|	Geometric altitude in meters. Can be null.	|
|	14	|	squawk	|	string	|	The transponder code aka Squawk. Can be null.	|
|	15	|	spi	|	boolean	|	Whether flight status indicates special purpose indicator.	|
|	16	|	position_source	|	int	|	Origin of this state’s position: 0 = ADS-B, 1 = ASTERIX, 2 = MLAT	|

## Response example (as Python list)
```
['a808c4', 'PDT6223 ', 'United States', 1650029977, 1650029977, -75.6041, 38.196, 5600.7, False, 173.48, 206.03, -6.83, None, 5676.9, '3311', False, 0]
```

#	Flights in time interval

##	Request parameters
|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|	
|	begin	|	integer	|	Start of time interval to retrieve flights for as Unix time (seconds since epoch)	|
|	end	|	integer	|	End of time interval to retrieve flights for as Unix time (seconds since epoch)	|


***LIMITATIONS***


Given time interval must not be larger than two hours

##	Response schema (as json array)

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|
|	icao24	|	string	|	Unique ICAO 24-bit address of the transponder in hex string representation. All letters are lower case.	|
|	firstSeen	|	integer	|	Estimated time of departure for the flight as Unix time (seconds since epoch).	|
|	estDepartureAirport	|	string	|	ICAO code of the estimated departure airport. Can be null if the airport could not be identified.	|
|	lastSeen	|	integer	|	Estimated time of arrival for the flight as Unix time (seconds since epoch)	|
|	estArrivalAirport	|	string	|	ICAO code of the estimated arrival airport. Can be null if the airport could not be identified.	|
|	callsign	|	string	|	Callsign of the vehicle (8 chars). Can be null if no callsign has been received. If the vehicle transmits multiple callsigns during the flight, we take the one seen most frequently	|
|	estDepartureAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated departure airport in meters	|
|	estDepartureAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated departure airport in meters	|
|	estArrivalAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated arrival airport in meters	|
|	estArrivalAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated arrival airport in meters	|
|	departureAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to estDepartureAirport.	|	arrivalAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estArrivalAirport_.	|



#	Flights by aircraft

##	Request parameters

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|	
|	icao24	|	string	|	Unique ICAO 24-bit address of the transponder in hex string representation. All letters need to be lower case	|
|	begin	|	integer	|	Start of time interval to retrieve flights for as Unix time (seconds since epoch)	|
|	end	|	integer	|	End of time interval to retrieve flights for as Unix time (seconds since epoch)	|


***LIMITATIONS***

Given time interval must not be larger than 30 days

##	Response schema (as json array)

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|
|	icao24	|	string	|	Unique ICAO 24-bit address of the transponder in hex string representation. All letters are lower case.	|
|	firstSeen	|	integer	|	Estimated time of departure for the flight as Unix time (seconds since epoch).	|
|	estDepartureAirport	|	string	|	ICAO code of the estimated departure airport. Can be null if the airport could not be identified.	|
|	lastSeen	|	integer	|	Estimated time of arrival for the flight as Unix time (seconds since epoch)	|
|	estArrivalAirport	|	string	|	ICAO code of the estimated arrival airport. Can be null if the airport could not be identified.	|
|	Callsign	|	string	|	Callsign of the vehicle (8 chars). Can be null if no callsign has been received. If the vehicle transmits multiple callsigns during the flight, we take the one seen most frequently	|
|	estDepartureAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated departure airport in meters	|
|	estDepartureAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated departure airport in meters	|
|	estArrivalAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated arrival airport in meters	|
|	estArrivalAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated arrival airport in meters	|
|	departureAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estDepartureAirport_.|
|	arrivalAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estArrivalAirport_.	|

#	Arrivals by airport

##	Request parameters

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|	
|	airport	|	string	|	ICAO identier for the airport	|
|	begin	|	integer	|	Start of time interval to retrieve flights for as Unix time (seconds since epoch)	|
|	end	|	integer	|	End of time interval to retrieve flights for as Unix time (seconds since epoch)	|

##	Response schema (as json array)

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|
|	icao24	|	string	|	Unique ICAO 24-bit address of the transponder in hex string representation. All letters are lower case.	|
|	firstSeen	|	integer	|	Estimated time of departure for the flight as Unix time (seconds since epoch).	|
|	estDepartureAirport	|	string	|	ICAO code of the estimated departure airport. Can be null if the airport could not be identified.	|
|	lastSeen	|	integer	|	Estimated time of arrival for the flight as Unix time (seconds since epoch)	|
|	estArrivalAirport	|	string	|	ICAO code of the estimated arrival airport. Can be null if the airport could not be identified.	|
|	callsign	|	string	|	Callsign of the vehicle (8 chars). Can be null if no callsign has been received. If the vehicle transmits multiple callsigns during the flight, we take the one seen most frequently	|
|	estDepartureAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated departure airport in meters	|
|	estDepartureAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated departure airport in meters	|	
|	estArrivalAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated arrival airport in meters	|
|	estArrivalAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated arrival airport in meters	|
|	departureAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estDepartureAirport_.	|
|	arrivalAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estArrivalAirport_.	|


#	Departures by airport

##	Request parameters

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|	
|	airport	|	string	|	ICAO identier for the airport	|
|	begin	|	integer	|	Start of time interval to retrieve flights for as Unix time (seconds since epoch)	|
|	end	|	integer	|	End of time interval to retrieve flights for as Unix time (seconds since epoch)	|

##	Response schema (as json array)

|	Property	|	Type	|	Description	|
|	---	|	---	|	---	|
|	icao24	|	string	|	Unique ICAO 24-bit address of the transponder in hex string representation. All letters are lower case.	|
|	firstSeen	|	integer	|	Estimated time of departure for the flight as Unix time (seconds since epoch).	|
|	estDepartureAirport	|	string	|	ICAO code of the estimated departure airport. Can be null if the airport could not be identified.	|
|	lastSeen	|	integer	|	Estimated time of arrival for the flight as Unix time (seconds since epoch)	|
|	estArrivalAirport	|	string	|	ICAO code of the estimated arrival airport. Can be null if the airport could not be identified.	|
|	callsign	|	string	|	Callsign of the vehicle (8 chars). Can be null if no callsign has been received. If the vehicle transmits multiple callsigns during the flight, we take the one seen most frequently	|
|	estDepartureAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated departure airport in meters	|
|	estDepartureAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated departure airport in meters	|	
|	estArrivalAirportHorizDistance	|	integer	|	Horizontal distance of the last received airborne position to the estimated arrival airport in meters	|
|	estArrivalAirportVertDistance	|	integer	|	Vertical distance of the last received airborne position to the estimated arrival airport in meters	|
|	departureAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estDepartureAirport_.	|
|	arrivalAirportCandidatesCount	|	integer	|	Number of other possible departure airports. These are airports in short distance to _estArrivalAirport_.	|


