## tools/data_tools

### [missed_coord_generators/find_missing_coords.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/missed_coord_generators/find_missing_coords.py)
Функції, що містяться в модулі, дозволяють знайти в даних відсутні координати зупинок громадського транспорту.


### [missed_coord_generators/fill_missing_coords.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/missed_coord_generators/fill_missing_coords.py)
Функції, що містяться в модулі, дозволяють заповнити дані відсутні координати зупинок громадського транспорту.

### [build_routes.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/build_routes.py)

- get_transporters_from_mp()

    Дістати перевізників з moovitapp.com

- get_routes(url)

    Отримати URL-адресу сторінки з усіх станцій маршруту.

- get_route_station(url)

    Дістати зупинки з даного маршруту.

- get_tran_type(id)

    Перевірити тип транспорту.

- get_route_name(url)

    Дістати назви маршрутів разом із типом транспорту.

- get_data()

    Дістати всі маршрути разом із їхніми станціями.

### [json_generator.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/json_generator.py)
- read_file(filename)

    Отримати інформацію з .csv файлу у вигляді списку.

- generate_coord_view_json(rows)

    Згенерувати вигляд за унікальними координатами.

- generate_route_view_json(rows)

    Згенерувати вигляд за унікальними зупинками.

- stations_without_coords(stations_dict)

    Знайти зупинки без координат.


### [route_json.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/route_json.py)

- find_stops(dct, df)
- find_within_10m(x, y, df)
- get_df_lst(filename="stop3.csv")

Перераховані вище функції фільтрують зупинки громадського транспорту. Маючи список маршрутів, кожен з яких представлений у вигляді списку зупинок, функції перебирають кожну зупинку маршруту. Якщо зупинка є єдиною точкою в радіусі 10 метрів, вона додається до списку зупинок, що був попередньо відфільтрований.

### [shapes_converter.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/data_tools/shapes_converter.py)

- read_file(filename)
- convert_shapes_to_json(shapes)

Наведені вище функції перетворюють дані з csv у формат json.


<hr>

## tools/graph_tools

### [build_graph.py](https://github.com/TimKozak/Lviv_Transport/blob/alina/tools/graph_tools/build_graph.py)

- read_routes(path_to_file)
- transform_routes(routes, count=None)
- visualize_graph(routes)

Наведені вище функції будують технічний графік маршрутів громадського транспорту.

### [coverage.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/coverage.py)
- display_coverage(routes, central_point, radius)

    Згенерувати folium карту із зображенням покриття міста зупинками громадського транспорту.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/coverage.png" width="400" />


### [display_traffic.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/display_traffic.py)

- generate_map(n)

    Згенерувати фоліум-карту із зображенням транспортного покриття міста на основі <n> координат зупинок громадського транспорту кожного маршруту.

- display_traffic(datalist, map)

    Відобразити трафік на основі точок руху з <datalist> на карті folium <map>.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/display_traffic.png" width="400" />



### [gmap_plot.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/gmap_plot.py)

Генерує HTML-файл із візуалізацією графіка.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/graph.jpg" width="400" />



### [isochrones.py](https://github.com/TimKozak/Lviv_Transport/blob/main/tools/graph_tools/isochrones.py)

- def plot_isochrone_map(routes: list, radius=8, save_map=True)

    Отримуючи на вхід набір координат, генерує карту охоплення к-хвилинної ходьби, побудовану з ізохрон.

<img src="https://github.com/TimKozak/Lviv_Transport/blob/main/images/isochrones.jpg" width="400" />

### [retrieve_routes.py]()

- retrieve_routes()

    Сформувати список маршрутів з файлу json.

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
    
    Завантажити файл JSON до словника Python.

- change_keys(data, direction="forward")

    Змінити номер маршруту, щоб розрізняти напрямок маршруту (додає **>** до кінця назви маршруту, якщо напрямок прямий, і **<** в іншому випадку).

- create_graph(data)

    Основна функція, де дані маршрутів зі словника Python перетягуються в клас TransportGraph, де відбувається весь аналіз.

Наведені вище функції створюють зважений граф, де кожен вузол є зупинкою громадського транспорту, а кожне ребро — це шлях між ними.

### [edge.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py)

```
@dataclass(frozen=True)
class Edge:
    start: StationNode
    end: StationNode
    distance: float
    weight: float = 1
```

Наведений вище клас представляє ребра в транспортному графі.

### [location.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/location.py)

```
@dataclass(frozen=True)
class Location:
    lat: float = 0.0
    long: float = 0.0
```

Вищенаведений клас представляє локації в транспортному графі.

### [node.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/node.py)

```
@dataclass(frozen=True)
class StationNode:
    location: Location
    name: str = None
```

Наведений вище клас представляє вузли зупинки у транспортному графі.

### [transport_graph.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/transport_graph.py)

```
class TransportGraph
```

Наведений вище клас представляє загальний граф транспортної системи, що має такі методи:

- _process_edges(self, edges)

    Обробити ребра, повертаючи список суміжності та список усіх зупинок.

- check_connectivity(self)

    Перевірити зв'язність графа за допомогою алгоритму пошуку в глибину (DFS).

- generate_route_changes_csv(self)

    Згенерувати файл CSV з усіма можливими парами станцій міста з кількістю змін маршрутів, необхідних для досягнення однієї станції з іншої.

- add_edges_for_close_stations(self)

    Додати ребра які з'єднують вершини між якими дистанція менше ніж 500 метрів.

- _dfs(self, start)

   Виконати DFS (пошук у глибину) на графі, починаючи з вказаного вузла.

- _dijkstra(self, start)

    Виконати алгоритм Дейкстри на графі від зазначеного вузла (для знаходження найкоротших відстаней до кожного вузла у зваженому графі).

- _zero_one_bfs(self, start)

    Виконати алгоритм 01BFS на графі від зазначеного вузла (для знаходження найкоротших відстаней до кожного вузла в двійковому зваженому графі).

- _get_close_pairs(self, threshold)

    Знайти всі пари вершин в графі, між якими дистанція становить менше ніж 500 метрів.

### [add_district_and_distance.py](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/add_district_and_distance.py)

Запустивши цей модуль можна згенерувати файл з пересадками `route_changes_districts.csv`
