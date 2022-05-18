## Data extraction

## Graph construction

## Graph testing

## Isochrone overlay construction
### The osmnx approach
To construct the isochrone map, an osmnx needs to be installed via Anaconda. The following **[source](https://osmnx.readthedocs.io/en/stable/)** describes the process.

After the installation, the `retrieve_routes` method needs to be run to collect the routes and points data. A detailed description of the data type the information gets extracted into can be found in the function's documentation. Then, the `plot_isochrone_map` method receives the data about routes and the k-minutes radius as `routes` and `radius` parameters, respectively.
![image](https://user-images.githubusercontent.com/72151480/169013614-019d0515-000e-4e3f-9eba-2a2e0af86456.png)

After the `plot_isochrone_map` method is launched, the log messages will inform the user about the construction stages and the number of routes that have been processed. Finally, the method returns the isochrone overlay of the city for the further analysis:
![image](https://user-images.githubusercontent.com/72151480/169014296-44dbe1ca-eafc-4da7-a705-8f7406c43142.png)
Setting the parameter `save_map` as `True` saves the resulting map to the following [folder](https://github.com/TimKozak/Lviv_Transport/blob/main/isochrones)



