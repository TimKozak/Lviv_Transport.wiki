# [Дані на вхід (CSVs)](https://github.com/TimKozak/Lviv_Transport/tree/main/data)
### Примітка: Ці дані необхідно збирати через зовнішні джерела для кожного міста, крім Львова

### [shape.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/shape.csv)
Форма мережі громадського транспорту Львова

Колонки:
* shape_id - ID маршруту
* shape_pt_lat - Широта точки на маршруті
* shape_pt_lon - Довгота точки на маршруті
* shape_pt_sequence - Order number within a route
* shape_dist_traveled - Відстань між першим елементом маршрутом та поточним

***

### [stations.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/stations.csv)
Станції львівської мережі громадського транспорту (із напрямками маршруту)

Колонки:
* route_number - ID маршруту
* name - назва зупинки
* street - повна адреса вулиці
* latitude - широта зупинки
* longitude - довгота зупинки
* odd - булевий ідентифікатор напрямку маршруту
* district - район, в якому лежить маршрут

***

### [stops.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/stops.csv)
Станції львівської мережі громадського транспорту (із кодами)

Колонки:
* stop_code - ID маршруту
* stop_name - назва зупинки
* stop_desc - повна адреса вулиці
* latitude - широта зупинки
* longitude - довгота зупинки

***

### [route_changes.csv](https://github.com/TimKozak/Lviv_Transport/blob/main/data/add_district_and_distance.py)
Датасет пересадок між кожною парою станцій у Львові
Примітка: цей файл може бути згенерований за допомогою модуля `add_district_and_distance.py`

Колонки:
* from - Початкова станція
* from_lat - Широта початкової станції
* from_long - Довгота початкової станції
* to - Станція призначення
* to_lat - Широта станції призначення
* to_long - Довгота станції призначення
* changes - Кількість пересадок для здійснення поїздки
* distance - Дистанція по прямій лінії між двома станціями
* from_district - Район початкової станції
* to_district - Район станції призначення

# [Згенеровані Дані (JSONs)](https://github.com/TimKozak/Lviv_Transport/tree/main/jsons)
### Примітка: дані в цьому форма автоматично згенеровані з даних у форматі CSV використовуючи функції з модуля json_generator

### [Shapes](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes)
Вигляд львівської мережі громадського транспорту, включаючи:
* Форми непарних маршрутів - [shapes_routes_odd.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_odd.json)
* Форми парних маршрутів - [shapes_routes_even.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_even.json)
* Усі форми маршрутів - [shapes_routes_all.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/shapes_routes_all.json)
* Форми маршрутів без зупинок - [pure_shapes.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/shapes/pure_shapes.json)

Структура:
`
{ route_number (string) : [ latitude (float), longitude (float), distance_traveled (float), station_name (null / str) ] }
`

***

### [Stations](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations)
Зупинки львівської мережі громадського транспорту, включаючи:
* Непарні зупинки - [routes_odd.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/routes_odd.json)
* Парні зупинки - [routes_even.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/routes_even.json)

Структура:
`
{ route_number (str) : [ station_name (str), station_name (str), ... ] }
`
* All routes by stations - [routes_all.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/routes_all.json)

Структура:
`
{ route_number (str) : [ "stations" : [ {"name": str, "street": str, "district": str, "coords": [float, float] }, ... ] ] }
`
* All stations by routes - [stations.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/stations/stations.json)

Структура:
`
{station_id (str) : { "routes": [ route_id (str), route_id (str), ... ], "name": str, "street": str, "district": str, "coords": [float, float] }
`

***

### [Traffic](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/traffic)
Записи дорожнього руху львівської мережі громадського транспорту - [response_traffic.json](https://github.com/TimKozak/Lviv_Transport/blob/main/jsons/traffic/response_traffic.json)

Структура:
`
{ "flowSegmentData" : { "frc": str, "currentSpeed": int, "freeFlowSpeed": int, "currentTravelTime: int, "freeFlowTravelTime": int, "confidence": float, "roadClosure": bool, "coordinates": { "coordinate": [ {"latitude: float, "longitude": float } ] } } }
`
