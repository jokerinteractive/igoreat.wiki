# Ресурс «Шаг приготовления»

`GET /recipes/id/step` — вывод этапа приготовления рецепта (json объекты)
### output
```json
[
  {
    "title": "<string>",
    "description": "<string>",
    "time": "<integer>",
    "indegrients": "<integer>",
    "prev": "<string>",
    "next": "<string>",
    "step_name": "<string>",
    "step_description": "<string>",
    "step_image": "<string>",
    "step_time": "<string>"
  }
]
```

* `HTTP/1.1 200 OK` — всё ок
* `HTTP/1.1 404 Not Found` — нет такого рецепта или этапа