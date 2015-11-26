# Ресурс «Рецепты»

`GET /recipes` — вывод списка рецептов (массив json объектов)
### output
```json
[
  {
    "id": "<integer>",
    "title": "<string>",
    "time": "<integer>"
  },
  {
    "...": "..."
  },
]
```
* `HTTP/1.1 200 OK` — за один запрос получили все записи
* `HTTP/1.1 206 Partial Content` — смотрим количество записей в заголовке `Content-Range:`
* `HTTP/1.1 404 Not Found` — записей нет

***

`POST /recipes` — создание рецепта
### input:
```json
[
  {
    "title": "<integer>",
    "time": "<integer>"
  }
]
```
* `HTTP/1.1 201 Created` — рецепт успешно добавлен

# Ресурс «Фильтр»

`GET /recipes?` — вывод списка рецептов подходящих выборке (массив json объектов)
### input
```json
[
  {
    "name": "<string> || '' ",
    "type": "<string> || '' ",
    "time": "<integer> || 0"
  }
]
```

* Что писать в GET /?
* || '' (0) - возвращаемое значение, в случае, если пользователю не важен этот пункт

* `HTTP/1.1 202 Accepted` — запрос получен

***

### output:
```json
[
  {
    "id": "<integer>",
    "title": "<string>",
    "time": "<integer>",
    "description" : "<string>",
    "imgUrl" : "<string>",
    "indegrients" : "<integer>",
    "recommend" : "<integer>"
  },
  {
    "...": "..."
  },
]
```
* `HTTP/1.1 200 OK` — за один запрос получили все записи
* `HTTP/1.1 206 Partial Content` — смотрим количество записей в заголовке `Content-Range:`
* `HTTP/1.1 404 Not Found` — записей нет