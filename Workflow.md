## Project connection
To extract the last code version, the following steps should be conducted:
1. Enter the folder where the project will be placed
2. In the command line, enter `git clone {link to the repository}` which will copy the project to the local environment.

## Data extraction
### Initial processing
After gathering data in the form of [Input Data](https://github.com/TimKozak/Lviv_Transport/wiki/Available-Data) it should be processed through functions in `json_generator.py` module to get JSON versions for further manipulations. 

### Note: 
In case gathered data has missing coordinates, process your CSVs using `find_missing_coords.py` followed by `fill_missing_coords.py`. 

## Graph construction
Having JSON generated in the **initial processing** which represents each route of the transport system, the process of the construction can be started. First thing which needs to be done is dividing this JSON into 2 JSONs where first will represent routes in the [forward direction](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_even.json) and second in the [backward direction](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_odd.json).

For further tranformations responsible module `construct_graph.py` in this [folder](https://github.com/TimKozak/Lviv_Transport/tree/main/models/graph).

## Graph testing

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




