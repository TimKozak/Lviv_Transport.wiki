## Project connection
To extract the last code version, the following steps should be conducted:
1. Enter the folder where the project will be placed
2. In the command line, enter `git clone {link to the repository}` which will copy the project to the local environment.

## Data extraction
### Initial processing
After gathering data in the form of [Input Data](https://github.com/TimKozak/Lviv_Transport/wiki/Available-Data-EN) it should be processed through functions in `json_generator.py` module to get JSON versions for further manipulations. 

### Note: 
In case gathered data has missing coordinates, process your CSVs using `find_missing_coords.py` followed by `fill_missing_coords.py`. 

## Graph construction
Having JSON generated in the **initial processing** which represents each route of the transport system, the process of the construction can be started. First thing which needs to be done is dividing this JSON into 2 JSONs where first will represent routes in the [forward direction](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_even.json) and second in the [backward direction](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_odd.json).

For further tranformations will be responsible module `construct_graph.py` in this [folder](https://github.com/TimKozak/Lviv_Transport/tree/main/models/graph).

Each of these JSON files should be converted to the Python dictionary using function `read_routes` from `construct_graph.py` and then function `change_keys` should be applied to both Python dictionaries (it changes the number of the route to distinguish the direction, so it adds **>** to the end of route's name if the direction is forward and **<** otherwise). After, these 2 dictionaries should be united to one dictionary.

The last step of constructing graph is calling the function `create_graph` from `construct_graph.py` with a dictionary received in the previous step as an argument. This function defines what form the graph will obtain, so it is a place where code can be changed for different represantions of the graph. **There are such possibilities**:
1. To create a binary graph where every 2 neighbor stations of the route are connected with the [edge](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py) of weight 0 and the same stations but on different routes are connected with the edge of the weight 1. This form of graph helps to easily find the number of changes of the routes the person needs to perform for reaching certain station from current station. (**This form is used currently!**)
2. To create a graph where every 2 neighbor stations of the route are connected with the [edge](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py) of weight which equals distance between these stations. This form helps to run different algorithms for finding the shortest ways from one station to another.
3. To create a graph where every 2 neighbor stations of the route are connected with the [edge](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py) of weight which equals time needed to pass between these stations considering the traffic. This form helps to run different algorithms with the flows on the graph. This method should be used only after obtaining the traffic flow information between each 2 neighbor stations.


## Graph operations
After the graph is constructed in chosen represantion there are some [algorithms](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/transport_graph.py) which can be performed for this graph:
* `check_connectivity` which will check the connectivity of the transport system using DFS algorithm.
* `dijkstra` which will find the shortest path to every station from defined one.
* `zero_one_bfs` which will find the number of changes of the routes the person needs to perform for reaching the station from defined one (**should be used only in binary represantion of the graph**)

The main function which is used for now is `generate_route_changes_csv` which uses `zero_one_bfs` under the hood. It generates a CSV file with all possible pairs of the stations in the city and the minimum number of changes of the routes needed to perform to reach second station from the first one:

<img src="https://user-images.githubusercontent.com/52649965/169164961-d30e13de-571d-4259-be5c-1364f3f4f6c7.png" width="400">

## Isochrone overlay construction
### The osmnx approach
To construct the isochrone map, an osmnx needs to be installed via Anaconda. The following **[source](https://osmnx.readthedocs.io/en/stable/)** describes the process.

After the installation, in the `isochrones.py` module, the `retrieve_routes` method needs to be run to collect the routes and points data. A detailed description of the data type the information gets extracted into can be found in the function's documentation. Then, the `plot_isochrone_map` method receives the data about routes and the k-minutes radius as `routes` and `radius` parameters, respectively.

```python
if __name__ == '__main__':
    routes, _ = retrieve_routes()
    plot_isochrone_map(routes=routes, radius=10, save_map=True)
```

After the `plot_isochrone_map` method is launched, the log messages will inform the user about the construction stages and the number of routes that have been processed. The function iterates over each route and collects isochrones for every station within it. Together with the inner method `make_iso_polys` that collects isochrones for a given station, the constructed method is based on the **[examples](https://github.com/gboeing/osmnx-examples)** and the **[documentation](https://osmnx.readthedocs.io/en/stable/osmnx.html)** of the osmnx library.
Finally, the method returns the isochrone overlay of the city for the further analysis:

<img src="https://user-images.githubusercontent.com/72151480/169014296-44dbe1ca-eafc-4da7-a705-8f7406c43142.png" width="400">

Setting the parameter `save_map` as `True` saves the resulting map to the following **[folder](https://github.com/TimKozak/Lviv_Transport/blob/main/images)**.

### The folium approach

To be able to plot a map of city coverage with public transport stops, the folium library must be installed. Run the following in the terminal:
```
pip install folium
```
After the package is successfully installed, similarly to the previous approach, the `retrieve_routes` method needs to be run to collect the routes and points data. A detailed description of the data type the information gets extracted into can be found in the function's documentation. Then the `display_coverage` method is to be run to generate an HTML-map.

```python
if __name__ == '__main__':
    routes, names = retrieve_routes()
    display_coverage(routes, central_point=(49.8397, 24.0297), radius=10)
```

The routes are passed to the function in the `routes` variable. The `central_point` parameter is in charge of the view of the map, defining the location where the map will be opened at the start when the function is launched. The `radius` parameter defines the radius of each "point" on the map. The resulting HMTL-file is saved as "coverage_map.html" file to the following **[folder](https://github.com/TimKozak/Lviv_Transport/blob/main/images)**.

An example of the output map is as follows:

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/coverage.png" width="400" />




