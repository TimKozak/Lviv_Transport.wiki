## 10-min Isochrone Overlay Generation
One of the primary research objectives was to construct a 10-min-walk overlay based on a set of all city stations. Two approaches were chosen to solve the aforementioned problem.

### **Open Street Map (osmnx) approach**
With the help of the osmnx library, a city was converted to a graph, where all the stations were plotted as primary vertices. Then, based on built-in library methods, a k-minute points set was generated based on what territory a passenger can reach during k minutes from a given station. The obtained points were converted into a polygon to cover the whole area. Finally, the results for each station were combined into one graph and plotted on the resulting map.

### **Folium approach**
This method focuses more on the overall coverage of the city with public transport stations. The obtained coordinates of all the city stations were added to the map layer using the folium library. The resulting map displays the relative coverage with the stops, with more saturated colour representing more concentration with the stops areas of the city.


### **Isochrone Overlay Results**
With the help of the generated maps described above, five problems (uncovered) in city areas have been detected for further analysis and research.

## Transport System Simulation

### **Transport Connection Analysis**
One of the primary tasks was to create some recommendations regarding current bus routes in the city and the locations of the stations. Due to the fact of having no information about traffic on each route and the number of people who are using each bus, it was rather hard to give such recommendations (but it is important to mention that the graph model is ready for extension with traffic data). That's why the main idea was to analyze routes and the current location of stations by several changes in the bus a passenger needs to do for reaching a certain station from the current point. Stations that needed at least 3 changes were called "problem pairs". 

A graph model representing a transport connection in the city was built. Each route was divided into two parts: 2 lists of stations in forwarding and backward directions accordingly. To find the number of changes an individual needs to make to reach the final destination, the 01BFS algorithm was used: it finds the shortest way between 2 nodes in a binary-weighted graph (the weight can only be 0 or 1). In the constructed model, a 0 weight was put for all edges which connect stations from one route (so it means an individual doesn't need to do a change within one route) and put 1 for the imaginary edge between the same station but on a different route (e.g. the first node is a station A on the route 1 and second node is the same station A but on the route 2, so the weight for such edge is 1 which means individual changes the route on this station).

### **Transport System Simulation Results**
The algorithm returns the number of changes needed to be done between each pair of stations which exist in the city.