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

//image


### [coverage.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/coverage.py)
- display_coverage()

    Generate a folium map, depicting coverage of the city with public transport stops.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/coverage.png" width="400" />


### [display_traffic.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/display_traffic.py)

- generate_map(n: int)

    Generate a folium map, depicting coverage of the city with traffic, based on the coordinates of the public transport stops of each route.

- display_traffic(datalist: list, map)

    Display traffic based on traffic points from <datalist> on the folium map <map>.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/display_traffic.png" width="400" />



### [gmap_plot.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/gmap_plot.py)

### [isochrones.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/isochrones.py)

- def plot_isochrone_map(routes: list, radius=8, save_map=True)

    Given a set of coordinates generates a k-minute-walk coverage map built from isochrones.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/isochrones.jpg" width="400" />

### [retrieve_routes.py]()

- retrieve_routes()

    Form list of routes from a json file.

// json part

### [retrieve_traffic.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/retrieve_traffic.py)

- get_info(point)

//json part

### [route_isochrones.py](https://github.com/TimKozak/Lviv_Transport/blob/tito/tools/graph_tools/route_isochrones.py)

- def gen_layer(route)

//image

<hr>

## models/graph

...