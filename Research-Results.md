## 10-min Isochrone Overlay generation
One of the primary research objectives was to construct a 10-min-walk overlay based on a set of all city stations. Two approaches were chosen to solve the aforementioned problem.

### **Open Street Map (osmnx) approach**
With the help of the osmnx library, a city was converted to a graph, where all the stations were plotted as primary vertices. Then, based on built-in library methods, a k-minute points set was generated based on what territory a passenger can reach during k minutes from a given station. The obtained points were converted into a polygon to cover the whole area. Finally, the results for each station were combined into one graph and plotted on the resulting map.

### **Folium approach**
...

### **Results**
With the help of the generated maps, described above, five problem (uncovered) city areas have been detected for the further analysis and research.