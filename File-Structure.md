# Lviv_Transport
```
├── README.md
├── data
│   ├── shape.csv
│   ├── stations.csv
│   └── stops.csv
├── jsons
│   ├── shapes
│   │   ├── pure_shapes.json
│   │   ├── shapes_routes_all.json
│   │   ├── shapes_routes_even.json
│   │   └── shapes_routes_odd.json
│   ├── stations
│   │   ├── routes_all.json
│   │   ├── routes_even.json
│   │   ├── routes_odd.json
│   │   └── stations.json
│   └── traffic
│       └── response_traffic.json
├── models
│   └── graph
│       ├── construct_graph.py
│       ├── edge.py
│       ├── location.py
│       ├── node.py
│       └── transport_graph.py
└── tools
    ├── data_tools
    │   ├── build_routes.py
    │   ├── json_generator.py
    │   ├── missed_coord_generators
    │   │   ├── fill_missing_coords.py
    │   │   └── find_missing_coords.py
    │   ├── route_json.py
    │   └── shapes_converter.py
    └── graph_tools
        ├── __pycache__
        │   └── retrieve_routes.cpython-310.pyc
        ├── build_graph.py
        ├── coverage.py
        ├── display_traffic.py
        ├── gmap_plot.py
        ├── isochrones.py
        ├── retrieve_routes.py
        ├── retrieve_traffic.py
        └── route_isochrones.py
```