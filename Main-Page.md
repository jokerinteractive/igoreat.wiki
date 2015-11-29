# Ресурс «Главная страница»

`GET /` — вывод списка популярных рецептов, популярных категорий и отзывов (массив json объектов)
### output
```json
[ {
    "recipes" : [
      {
        "recipe_id": "<integer>",
        "title": "<string>",
        "description": "<string>",
        "time": "<integer>",
        "indegrients": [
          {
            "ingredient_id": "<integer>",
            "title": "<string>"
          },
          {
            "...": "..."
          },
        ],
        "recommend(?)": "<integer>",
        "image": "<string>"
      },
      {
        "...": "..."
      }
    ],
    "categories": [
      {
        "category_id": "<integer>",
        "title": "<string>",
        "image": "<string>"
      },
      {
        "...": "..."
      }
    ],
    "feedbacks": [
      {
        "feedback_id": "<integer>",
        "name": "<string>",
        "review": "<string>",
        "date": "<integer>",
        "image": "<string>"
      },
      {
        "...": "..."
      }
    ]
  }
]
```
* Первые объекты - Рецепты, Вторые - категории, Третьи - отзывы
* Не лучше ли будет разбить это всё на три блока?..
* Сервер выдаёт 4-6 популярных рецептов, 4-5 популярных категорий и 4-6 последних отзыва (договариваемся об этом)

* `HTTP/1.1 200 OK` — за один запрос получили все записи
* `HTTP/1.1 500 Server Error` — ошибка на сервере