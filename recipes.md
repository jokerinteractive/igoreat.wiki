# Ресурс «Рецепты»

`GET /recipes` — вывод списка рецептов (массив json объектов)
### output
```json
[
  {
    "recipe_id": "<integer>",
    "alias": "<string>",
    "title": "<string>",
    "image": "<string>",
    "images": [
      {
        "url": "<string>",
        "alt": "<string>"
      },
      {
        "...": "..."
      }
    ],
    "time": "<integer>"
  },
  {
    "...": "..."
  }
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
    "alias": "<string>",
    "title*": "<string>",
    "image": "<string>?",
    "images": [
      {
        "url": "<string>",
        "alt": "<string>"
      },
      {
        "...": "..."
      }
    ],
    "time": "<integer>"
  }
]
```
* `HTTP/1.1 201 Created` — рецепт успешно добавлен