# Explicit Requirements:

### Service (API) requirements:
1. Provide a stream of events filterable by (Italian) airport: 
    - takeoffs, 
    - landings.
2. Provide a stream of coordinates of a specified aircraft in Italian airspace.
3. Provide information regarding a specified aircraft in Italian airspace:
    - registration country,
    - operator,
    - registration number,
    - model,
    - number of passengers.

### Dashboard requirements:
1. Show cumulative distance traveled by planes in the Italian airspace in the last: 1h, 6h, 24h.
2. Show cumulative CO2 produced (estimated) by planes in the Italian airspace in the last: 1h, 6h, 24h.
3. Show 30d history values of cumulative distance and cumulative CO2 emission statistics.
4. Show a real-time list of events, filterable by Italian airport, regarding: departures, arrivals.
5. Show real-time position and route of a user queried aircraft.
6. Show details regarding a user queried aircraft:
    - registration country,
    - operator,
    - registration number,
    - model,
    - number of passengers.

### Ambiguities that need clarification:
- Dashboard 30d history:
    - Can user select something less than 30 days?
    - Can user select a range of time to view or just last x days/time?
    - Is history per day or per hour (30 times 24h sums, or 720 times 1h sums)?
    - Can user select different coarseness of sums (day, hour)?
- Dashboard real-time position and route:
    - Is this a graphical view? Like a plane on a map?
    - What is a route?
        1. takeoff airport -> current coordinates -> landing airport?
        2. takeoff -> current coor?
        3. history of coor -> current coor?
        4. takeoff -> history of coor -> current coor -> landing?
        5. only current coor?
    - For planes that don't takeoff or land in Italy, what to show?
    - If history of coordinates is needed, how much history should be kept? All of it? only last h?
    - What aircrafts can be queried? Only active or past as well?

### Requirement issues:
- Haven't found open/free API to obtain number of passengers.

## Old
The system to be created **must** have the following functionalities:
1. present a dashboard to the users showing the distance travelled by planes in the italian air space in the last hour, in the last six hours and in the last twenty-four hours. The CO2 emitted cumulatively by all the planes in these time periods must also be shown. The emitted CO2 can be a simple estimation, given an average of emission per plane per unit of distance, or a more precise calculation, if enough data is publicly available
2. present a dashboard to the users showing, for each italian airport, which planes are leaving and which planes are landing from that specific airport in real time
3. present a dashboard to the users showing the route being followed by a plane chosen by the user in real time. This service should also be offered in the form of a simple API, to allow custom clients access to the data
4. present a dashboard to the users showing model, operator, registration country, registration number and number of passengers (if available) of a given plane

The system **should** have the following functionalities:
1. present a dashboard to the users as per requirement 1., but with the possibility of exploring the data up to thirty days into the past

## Analysis of requirements
1. [Required+Optional] To satisfy this requirement it is necessary to compute the distance travelled by the planes in a given time frame. The CO2 emitted can simply be computed from the distance. The distance travelled by a plane in a given time frame can be obtained by getting all the positions (inside the italian air space) in which the plane has been detected in that time frame, then computing the difference between each two consecutive positions, then summing up all the differences. Every plane that enters the italian air space must be tracked, to get every position at which it is found.
For the mandatory part of the requirement, this computation must be done in real time or near real time (with an adeguate resolution): older positions are excluded from the computation (for example: the ones older than six hours when considering the six hour representation, the ones older than one hour when considering the one hour representation and so on) and new ones are included. For example, having the positions (p1, t - 1h 5min), (p2, t - 1h), (p3, t - 5m), (p4, t) and the distance travelled in the previous hour d1 updated at time (t - 5m) and computed using p1, p2 and p3, the new distance travelled in the last hour at time t would be (d1 - |p2 - p1| + |p4 - p3|). The alternative to this calculation is to recompute the distance using all the relevant positions.
For the optional part of the requirement, all the positions and their time of detection must be preserved for thirty days, allowing a batch computation to satisfy the user request of visualizing the metrics for a given time frame in the last thirty days. An alternative to conserve all positions would be to save the aggregated distance for the last hour every time it is computed: this would allow to show the historic data with an hour resolution.
Data required: positions of the planes in the italian air space and time of detection of the positions

2. To satisfy the requirement it is necessary to check all planes in the italian air space, focusing on when they are landing and taking off, and giving the user the possibility of seeing this data for a single airport. This also requires to show the user a list of all the italian airports. Alternatively, if possible data on the airports should be used, instead of inferring the airport data from the flights data.
Data required: landing and taking off from every airport

3. To satisfy the requirement, each plane must be tracked, making its position available in real time on an endpoint. The dashboard should make use of this endpoint and show the position on a map
[Question] Only the current position could be shown, or the sequence of positions since the user has started listening (maybe relying on a local cache in the browser).
Data required: positions of the planes

4. To satisfy the requirement, data about each plane must be obtained and shown to the user
Data required: model, operator, registration country, registration number and number of passengers