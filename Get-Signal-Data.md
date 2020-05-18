## POST: Get Signal Data

* Параметры запроса передаются в виде JSON-объекта с полями:
<table><thead><tr><th>Параметр</th><th>Тип</th><th>Описание</th></tr></thead><tbody><tr><td>lat</td><td>Double</td><td>Широта </td></tr><tr><td>lng</td><td>Double</td><td>Долгота</td></tr><tr><td>from</td><td>String</td><td>Дата(yy.mm.dd)</td></tr><tr><td>to</td><td>String</td><td>Дата(yy.mm.dd)</td></tr></tbody></table>

* Ожидается JSON-объект с полями:
<table><thead><tr><th>Свойство</th><th>Тип</th><th>Описание</th></tr></thead><tbody><tr><td>error_code</td><td>Number</td><td>Возвращает код, 0 в случае успеха,<br>иной в случае неудачи</td></tr><tr><td>data</td><td>Object</td><td>Возвращает значения за период,<br>только если error_code = 0</td></tr></tbody></table>