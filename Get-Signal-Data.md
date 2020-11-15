## POST: Get Signal Data

* Параметры запроса передаются в виде JSON-объекта с полями:
<table><thead><tr><th>Параметр</th><th>Тип</th><th>Описание</th></tr></thead><tbody><tr><td>lat</td><td>Double</td><td>Широта </td></tr><tr><td>lng</td><td>Double</td><td>Долгота</td></tr><tr><td>from</td><td>String</td><td>Дата(yy.mm.dd)</td></tr><tr><td>to</td><td>String</td><td>Дата(yy.mm.dd)</td></tr></tbody></table>

* Ожидается JSON-объект с полями:
<table><thead><tr><th>Свойство</th><th>Тип</th><th>Описание</th></tr></thead><tbody><tr><td>response_code</td><td>Число</td><td>Возвращает код запроса, 0 в случае успеха,<br>иной в случае неудачи</td></tr><tr><td>data</td><td>Массив</td><td>Возвращает значения за период<br>только в случае response_code = 0</td></tr><tr><td>cached</td><td>Boolean</td><td>Флаг необходимости кэшировать,<br> true - данные необходимо кэшировать<br> false - данные не подлежат кэшированию<br>Возвращается только в случае response_code = 0</td></tr></tbody></table>