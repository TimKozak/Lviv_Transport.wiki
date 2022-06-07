## tools/data_tools

### [missed_coord_generators/find_missing_coords.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/missed_coord_generators/find_missing_coords.py)
Functions contained in the module allow to find missing coordinates for public transport stops in the data.


### [missed_coord_generators/fill_missing_coords.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/missed_coord_generators/fill_missing_coords.py)
Functions contained in the module allow to fill missing coordinates for public transport stops in the data.

### [build_routes.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/build_routes.py)

- get_transporters_from_mp()

    Extracts all transporters from moovitapp.com

- get_routes(url)

    Gets url to the page with route's all stations.

- get_route_station(url)

    Extracts stations from the given route.

- get_tran_type(id)

    Check transport's type.

- get_route_name(url)

    Extracts routes name together with transport's type.

- get_data()

    Extracts all routes together with their stations.

### [json_generator.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/json_generator.py)
- read_file(filename)

    Get information from csv file as a list.

- generate_coord_view_json(rows)

    Generates a view on unique coordinates.

- generate_route_view_json(rows)

    Generates a view on unique stations.

- stations_without_coords(stations_dict)

    Finds stations without coordinates.


### [route_json.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/route_json.py)

- find_stops(dct, df)
- find_within_10m(x, y, df)
- get_df_lst(filename="stop3.csv")

The above functions filter public transport stops. Having the list of routes, each one represented as a list of stops, iterate through every stop in a route. If the stop is the only point in the radius of 10 metres, it is added to the filtered stops list.

### [shapes_converter.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/shapes_converter.py)

- read_file(filename)
- convert_shapes_to_json(shapes)

The above functions convert data from csv into json format.


<hr>

## tools/graph_tools

### [build_graph.py](https://github.com/TimKozak/Lviv_Transport/blob/alina/tools/graph_tools/build_graph.py)

- read_routes(path_to_file)
- transform_routes(routes, count=None)
- visualize_graph(routes)

The above functions build a technical graph of the public transport routes.

### [coverage.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/coverage.py)
- display_coverage(routes, central_point, radius)

    Generate a folium map, depicting coverage of the city with public transport stops.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/coverage.png" width="400" />


### [display_traffic.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/display_traffic.py)

- generate_map(n)

    Generate a folium map, depicting coverage of the city with traffic, based on the coordinates of the public transport stops of each route.

- display_traffic(datalist, map)

    Display traffic based on traffic points from <datalist> on the folium map <map>.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/display_traffic.png" width="400" />



### [gmap_plot.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/gmap_plot.py)

Generated an HTML file with a graph visualization.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/graph.jpg" width="400" />



### [isochrones.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/isochrones.py)

- def plot_isochrone_map(routes: list, radius=8, save_map=True)

    Given a set of coordinates generates a k-minute-walk coverage map built from isochrones.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/isochrones.jpg" width="400" />

### [retrieve_routes.py]()

- retrieve_routes()

    Form list of routes from a json file.

```
routes, names = retrieve_routes()
print(routes[12])
```

```
[(49.78793, 24.0168), (49.7881, 24.01501), (49.79261, 24.016), (49.79471, 24.01647), (49.798, 24.01719), (49.80168, 24.01804), (49.80192, 24.01799), (49.80199, 24.01724), (49.80223, 24.01483), (49.80232, 24.01473), (49.80238, 24.01409)]
```

### [retrieve_traffic.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/retrieve_traffic.py)

- get_info(point)

```
data = get_info((49.79804897912645, 24.0173781631986))
points = data['flowSegmentData']['coordinates']['coordinate'][:5]
for point in points:
    print(point)
```

```
{'latitude': 49.76954833444993, 'longitude': 24.014383220117168}
{'latitude': 49.76961004905914, 'longitude': 24.01438187901266}
{'latitude': 49.771146934026454, 'longitude': 24.014347010295467}
{'latitude': 49.771731684574966, 'longitude': 24.01432957593687}
{'latitude': 49.772512171028055, 'longitude': 24.014308118264722}
```

<hr>

## models/graph

### [construct_graph.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/construct_graph.py)

- read_routes(path_to_file)
    
    Loads JSON file to the Python dictionary.

- change_keys(data, direction="forward")

    Change the number of the route to distinguish the direction of the route (adds **>** to the end of route's name if the direction is forward and **<** otherwise.

- create_graph(data)

    The main function where the data of the routes from the Python dictionary pulls to the TransportGraph class where all analysis happens.

The above functions create a weighted graph, where every node is a public transport stop, and every edge is a path between them.

### [edge.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py)

```
@dataclass(frozen=True)
class Edge:
    start: StationNode
    end: StationNode
    distance: float
    weight: float = 1
```

The above class represents edges in the transport graph.

### [location.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/location.py)

```
@dataclass(frozen=True)
class Location:
    lat: float = 0.0
    long: float = 0.0
```

The above class represents locations in the transport graph.

### [node.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/node.py)

```
@dataclass(frozen=True)
class StationNode:
    location: Location
    name: str = None
```

The above class represents station nodes in the transport graph.

### [transport_graph.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/transport_graph.py)

```
class TransportGraph
```

The above class represents the overall transport system graph, having the following methods:

- _process_edges(self, edges)

    Processes the edges, returning the adjacency list and the list of all stations.

- check_connectivity(self)

    Checks connectivity of the graph with the help of DFS algorithm.

- generate_route_changes_csv(self)

    Generate the CSV file with all possible pairs of stations in the city with the number of changes of the routes needed to perform for reaching the second station from the first one.

- add_edges_for_close_stations(self)

    Add edges connecting the vertices between which the distance is less than 500 meters.

- _dfs(self, start)

   Performs DFS (depth-first search) on the graph starting from the specified node.

- _dijkstra(self, start)

    Performs Dijkstra algorithm on the graph from the specified node (for finding the shortest distances to every node in weighted graph).

- _zero_one_bfs(self, start)

    Performs 01BFS algorithm on the graph from the specified node (for finding the shortest distances to every node in binary weighted graph).

- _get_close_pairs(self, threshold)

    Find all pairs of vertices in the graph between which the distance is less than 500 meters.

### [add_district_and_distance.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/add_district_and_distance.py)

By running this module you can generate a file with changes called `route_changes_districts.csv`