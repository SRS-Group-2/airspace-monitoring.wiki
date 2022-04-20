# Requirements:

### Service (API) requirements:
1. Provide distance traveled by planes in the Italian airspace in the last: 1h, 6h, 24h.
2. Provide cumulative CO2 produced (estimated) by planes in the Italian airspace in the last: 1h, 6h, 24h.
3. Provide historic values of cumulative distance and cumulative CO2 emission statistics for a selectable interval of time, within the last 30 days. Historic values are daily/hourly values.
4. Provide a list of aircraft currently in the Italian airspace.
5. Provide a stream of coordinates of a specified aircraft in Italian airspace.
6. Provide a list of Italian airports:
    - icao24,
    - name (IATA)
7. Provide a stream of events filterable by (Italian) airport: 
    - takeoffs, 
    - landings.
8. Provide information regarding a specified aircraft in Italian airspace:
    - registration country,
    - operator,
    - registration number,
    - model

### Dashboard requirements:
1. Show cumulative distance traveled by planes in the Italian airspace in the last: 1h, 6h, 24h.
2. Show cumulative CO2 produced (estimated) by planes in the Italian airspace in the last: 1h, 6h, 24h.
3. Show historic values of cumulative distance and cumulative CO2 emission statistics for a selectable interval of time, within the last 30 days. Historic values are daily/hourly values.
4. Show a real-time list of events, filterable by Italian airport, regarding: departures, arrivals.
5. Show real-time position (as simple coordinates) of a user queried aircraft while inside the Italian airspace.
6. Show details regarding a user queried aircraft:
    - registration country,
    - operator,
    - registration number,
    - model.

### Optional requirements:
- Dashboard 30d history:
    - Let user select different coarseness of sums (day, hour).

### Requirement issues:

# Exposed API

| Endpoint | Method   | Parameters | Values   | Data needed |
| -------- | -------- | ---------- | -------- | -- |
| /distance | GET | timeframe {1h, 6h, 24h} | cumulative_distance | past and current coordinates of same aircraft, for all aircraft (past might just be 15 seconds) |
| /distance/history | GET | start_timestamp, stop_timestamp | array of values | x minutes (e.g. 5) distance sums for each x minute increment.
| /co2 | GET     | timeframe {1h, 6h, 24h} | cumulative_co2 | distance + potentially aircraft info for more accurate estimate |
| /co2/history | GET     | start_timestamp, stop_timestamp | array of values | x minutes co2 sums for each x minute increment.
| /airports | GET | - | array of <icao24, name(?)> | database (could be static, e.g. from wikipedia) of Italian airports| 
| /airports/{code}/takeoffs | GET/websocket | - | array of <icao24, timestamp> | list of planes departed in the last x time (short as possible) from y airport |
| /airports/{code}/landings | GET/websocket | - | array of <icao24, timestamp> | list of planes arrived in the last x time (short as possible) to y airport  |
| /aircraft | GET | - | array of icao24 | list of aircraft in italian territory at the moment |
| /aircraft/{code}/position | GET/websocket | - | current_position | current position of queried aircraft |
| /aircraft/{code}/info  | GET | - | registration country, model, operator, registration number of queried aircraft | |

# Implicit Requirements:

### Service (API) requirements:
### Dashboard requirements:

## Initial Analysis of requirements
1. [Required+Optional] To satisfy this requirement it is necessary to compute the distance traveled by the planes in a given time frame. The CO2 emitted can simply be computed from the distance. The distance traveled by a plane in a given time frame can be obtained by getting all the positions (inside the Italian air space) in which the plane has been detected in that time frame, then computing the difference between each two consecutive positions, then summing up all the differences. Every plane that enters the Italian air space must be tracked, to get every position at which it is found.
For the mandatory part of the requirement, this computation must be done in real time or near real time (with an adequate resolution): older positions are excluded from the computation (for example: the ones older than six hours when considering the six hour representation, the ones older than one hour when considering the one hour representation and so on) and new ones are included. For example, having the positions (p1, t - 1h 5min), (p2, t - 1h), (p3, t - 5m), (p4, t) and the distance traveled in the previous hour d1 updated at time (t - 5m) and computed using p1, p2 and p3, the new distance traveled in the last hour at time t would be (d1 - |p2 - p1| + |p4 - p3|). The alternative to this calculation is to recompute the distance using all the relevant positions.
For the optional part of the requirement, all the positions and their time of detection must be preserved for thirty days, allowing a batch computation to satisfy the user request of visualizing the metrics for a given time frame in the last thirty days. An alternative to conserve all positions would be to save the aggregated distance for the last hour every time it is computed: this would allow to show the historic data with an hour resolution.
Data required: positions of the planes in the Italian air space and time of detection of the positions

2. To satisfy the requirement it is necessary to check all planes in the Italian air space, focusing on when they are landing and taking off, and giving the user the possibility of seeing this data for a single airport. This also requires to show the user a list of all the Italian airports. Alternatively, if possible data on the airports should be used, instead of inferring the airport data from the flights data.
Data required: landing and taking off from every airport

3. To satisfy the requirement, each plane must be tracked, making its position available in real time on an endpoint. The dashboard should make use of this endpoint and show the position on a map
[Question] Only the current position could be shown, or the sequence of positions since the user has started listening (maybe relying on a local cache in the browser).
Data required: positions of the planes

4. To satisfy the requirement, data about each plane must be obtained and shown to the user
Data required: model, operator, registration country and registration.