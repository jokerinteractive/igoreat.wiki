# Ресурс «Шаг приготовления» (пересмотреть; добавить `POST`, `PATCH/PUT`, `DELETE`)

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