# [Input Data (CSVs)](https://github.com/TimKozak/Lviv_Transport/tree/main/data)
### Note: This data has to be gathered through external sources for every city other than Lviv 

### [shape.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/shape.csv)
Shape of Lviv Public Transport Network

Columns: 
* shape_id - Route ID
* shape_pt_lat - Latitude of points on a route
* shape_pt_lon - Longitude of points on a route
* shape_pt_sequence - Order number within a route
* shape_dist_traveled - Distance between the first element of route and current

***

### [stations.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/stations.csv)
Stations of Lviv Public Transport Network (with route directions)

Columns: 
* route_number - Route ID
* name - Station name
* street - Street full address
* latitude - Latitude of a station
* longitude - Longitude of a station
* odd - Boolean identifier of the direction of a route
* district - District where the station is located

***

### [stops.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/stops.csv)
Stations of Lviv Public Transport Network (with codes)

Columns: 
* stop_code - Route ID
* stop_name - Station name
* stop_desc - Street full address
* latitude - Latitude of a station
* longitude - Longitude of a station

### [route_changes.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/add_district_and_distance.py)
Stations of Lviv Public Transport Network (with route directions)

Columns: 

* from - Starting station
* from_lat - Latitude of the starting station
* from_long - Longtitude of the starting station
* to - Destination station
* to_lat - Latitude of the destination station
* to_long - Longtitude of the destination station
* changes - Number of changes for the trip
* distance - Distance between two stations
* from_district - District of the starting station
* to_district - District of the destination station

***

# [Output Data (JSONs)](https://github.com/TimKozak/Lviv_Transport/tree/main/jsons)
### Note: Data in this format is generated automatically from CSVs using functions from `json_generator` module

### [Shapes](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes)
Shape of Lviv Public Transport Network including:
* Odd routes - [shapes_routes_odd.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_odd.json)
* Even routes - [shapes_routes_even.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_even.json)
* All routes - [shapes_routes_all.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_all.json)
* Pure shapes - [pure_shapes.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/pure_shapes.json)

Structure:
`
{ route_number (string) : [ latitude (float), longitude (float), distance_traveled (float), station_name (null / str) ] }
`

***

### [Stations](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations)
Stations of Lviv Public Transport Network including:
* Odd stations - [routes_odd.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/routes_odd.json)
* Even stations - [routes_even.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/routes_even.json)

Structure:
`
{ route_number (str) : [ station_name (str), station_name (str), ... ] }
`
* All routes by stations - [routes_all.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/routes_all.json)

Structure:
`
{ route_number (str) : [ "stations" : [ {"name": str, "street": str, "district": str, "coords": [float, float] }, ... ] ] }
`
* All stations by routes - [stations.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/stations.json)

Structure:
`
{station_id (str) : { "routes": [ route_id (str), route_id (str), ... ], "name": str, "street": str, "district": str, "coords": [float, float] }
`

***

### [Traffic](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/traffic)
Traffic records of Lviv Public Transport Network - [response_traffic.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/traffic/response_traffic.json)

Structure:
`
{ "flowSegmentData" : { "frc": str, "currentSpeed": int, "freeFlowSpeed": int, "currentTravelTime: int, "freeFlowTravelTime": int, "confidence": float, "roadClosure": bool, "coordinates": { "coordinate": [ {"latitude: float, "longitude": float } ] } } }
`

