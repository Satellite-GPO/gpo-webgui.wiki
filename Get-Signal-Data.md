## POST: Get Signal Data
**URL: /services/get_signal_data**
* Параметры запроса передаются в виде JSON-объекта с полями:
<table><thead><tr><th>Параметр</th><th>Тип</th><th>Описание</th></tr></thead><tbody><tr><td>lat</td><td>Double</td><td>Широта </td></tr><tr><td>lng</td><td>Double</td><td>Долгота</td></tr><tr><td>from</td><td>String</td><td>Дата(yy.mm.dd)</td></tr><tr><td>to</td><td>String</td><td>Дата(yy.mm.dd)</td></tr></tbody></table>

* Ожидается JSON-объект с полями:
<table><thead><tr><th>Свойство</th><th>Тип</th><th>Описание</th></tr></thead><tbody><tr><td>success</td><td>Boolean</td><td>true - в случае успеха,<br>false - в случае неудачи</td></tr><tr><td>errorCode</td><td>Number</td><td>Возвращает код, только если<br>success = false</td></tr><tr><td>data</td><td>Object</td><td>Возвращает значения за период,<br>только если success = true</td></tr></tbody></table>