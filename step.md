# Ресурс «Шаг приготовления»

`GET /recipes/<recipe_id>/step` — вывод этапа приготовления рецепта (json объекты)
### output
```json
[
  {
    "step_id": "<integer>",
    "title": "<string>",
    "description": "<string>",
    "time": "<integer>",
    "indegrients": [],
    "next_step_id": "<integer> || 0",
    "next_step_title": "<string> || null",
    "prev_step_id": "<integer> || 0",
    "prev_step_title": "<string> || null",
    "image": "<string>",
  }
]
```

* `HTTP/1.1 200 OK` — всё ок
* `HTTP/1.1 404 Not Found` — нет такого рецепта или этапа

***

`POST /recipes/<recipe_id>/step` — создание рецепта
### input:
```json
[
  {
    "step_number": "<integer>",
    "title": "<string>",
    "description": "<string>",
    "time": "<integer>",
    "indegrients": [],
    "image": "<string>"
  }
]
```
* `HTTP/1.1 201 Created` — шаг успешно добавлен

***

`DELETE /recipes/<recipe_id>/step` — создание рецепта
### input:
```json
[
  {
    "step_number": "<integer>"
  }
]
```
* `HTTP/1.1 200 OK` — шаг удалён
* `HTTP/1.1 404 Not Found` — нет такого рецепта или этапа

***

`PATCH /recipes/<recipe_id>/step` — создание рецепта
### input:
```json
[
  {
    "title": "<string>",
    "description": "<string>",
    "time": "<integer>",
    "indegrients": [],
    "next_step_title": "<string> || null",
    "prev_step_title": "<string> || null",
    "image": "<string>"
  }
]
```
* `HTTP/1.1 202 Accepted` — шаг изменён
* `HTTP/1.1 404 Not Found` — нет такого рецепта или этапа
* `HTTP/1.1 304 Not Modified` — ничего не изменилось