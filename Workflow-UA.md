## Під'єднання до проекту
Щоб отримати останню версію коду, слід виконати такі дії:
1. Введіть шлях до теки, де буде розміщено проект
2. У командному рядку введіть git clone {лінк на репозиторій}, який скопіює проект у локальне середовище.


## Вилучення даних
### Початкова обробка
Після збору даних у вигляді [Вхідних Даних](https://github.com/TimKozak/Lviv_Transport/wiki/Available-Data-UA) їх слід обробити за допомогою функцій модуля `json_generator.py`, щоб отримати версії JSON для подальшої роботи.

### Примітка: 
Якщо у зібраних даних відсутні координати, обробіть файли CSV за допомогою методів `find_missing_coords.py`, а потім `fill_missing_coords.py`. 

## Побудова графу
Після створення JSON під час **початкової обробки**, який представляє кожен маршрут транспортної системи, можна розпочати процес побудови. Перше, що потрібно зробити, це розділити цей JSON на два JSON-и, де перший представлятиме маршрути в [прямому напрямку](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_even.json), а другий — у [зворотному напрямку](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_odd.json).

За подальші перетворення відповідатиме модуль `construct_graph.py` у цій папці [папці(https://github.com/TimKozak/Lviv_Transport/tree/main/models/graph).

Кожен із цих JSON-файлів слід конвертувати до словника Python за допомогою функції `read_routes` із модулю `construct_graph.py`, а потім функцію `change_keys` слід застосувати до обох словників Python (вона змінює номер маршруту, щоб розрізняти напрямок, тому додає **>** до кінця назви маршруту, якщо напрямок прямий і **<** в іншому випадку). Після цього ці два словники мають бути об’єднані в один словник.


Останнім кроком побудови графіка є виклик функції `create_graph` із `construct_graph.py` зі словником, отриманим на попередньому кроці (він вказується до функції у вигляді аргументу). Ця функція визначає, яку форму отримає граф, тому це місце, де можна змінити код для різних представлень графа. 

**Є наступні шляхи**:

1. Створити двійковий граф, де кожні 2 сусідні станції маршруту з’єднані ребром з вагою 0, а ті самі станції, але на різних маршрутах, з’єднані  [ребром](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py) з вагою 1. Такий підхід допомагає легко знайти кількість пересадок, які необхідно виконати людині, щоб дістатися до певної станції з даної станції. (**Такий підхід використовується зараз!**)
2. Створити граф, де кожні 2 сусідні зупинки маршруту пов’язані [ребром](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py) з вагою, що дорівнює відстані між цими зупинками. Ця форма допомагає запускати різні алгоритми пошуку найкоротших зупинки від однієї станції до іншої.
3. Створити граф, де кожні 2 сусідні зупинки маршруту пов’язані [ребром](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/edge.py) з вагою, що дорівнює часу, необхідному для проходження між цими зупинками, враховуючи завантаженість. Цей підхід допомагає запускати різні алгоритми з потоками на графіку. Такий метод слід використовувати тільки після отримання інформації про потік трафіку між кожними 2 сусідніми станціями.


## Операції над графами
Після побудови графіка в обраному представленні є кілька [алгоритмів](https://github.com/TimKozak/Lviv_Transport/blob/main/models/graph/transport_graph.py), які можна виконати для цього графа:
* `check_connectivity`, який перевіряє зв’язність транспортної системи за допомогою алгоритму DFS.
* `dijkstra`, який знайде найкоротший шлях до кожної станції від даної.
* `zero_one_bfs`, який знайде кількість пересадок, які потрібно виконати людині, щоб дістатися до станції з даної (**використовується тільки в бінарному відображенні графа**)


Основна функція, яка наразі використовується - `generate_route_changes_csv`, яка базується на `zero_one_bfs`. Вона генерує CSV файл з всіма можливими парами станцій у місті і мінімальну кількість пересадок, яка потрібна для здійснення поїздки між двома станціями:

<img src="https://user-images.githubusercontent.com/52649965/169164961-d30e13de-571d-4259-be5c-1364f3f4f6c7.png" width="400">

## Побудова ізохронного покриття
### Підхід OSMNX
Для створення ізохронної карти необхідно встановити osmnx через Anaconda. Наступне **[джерело](https://osmnx.readthedocs.io/en/stable/)** описує процес.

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




