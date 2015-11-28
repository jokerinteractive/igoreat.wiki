# Ресурс «Главная страница»

`GET .` — вывод списка популярных рецептов, популярных категорий и отзывов (массив json объектов)
### output
```json
[
  {
    "id": "<integer>",
    "title": "<string>",
    "description": "<string>",
    "time": "<integer>",
    "indegrients": "<integer>",
    "recommend": "<integer>",
    "image": "<string>"
  },
  {
    "...": "..."
  },
  {
    "href": "<integer>",
    "title": "<string>",
    "image": "<string>"
  },
  {
    "...": "..."
  },
  {
    "name": "<string>",
    "review": "<string>",
    "date_day": "<integer>",
    "date_mounth": "<string>",
    "date_year": "<integer>",
    "avatar": "<string>"
  },
  {
    "...": "..."
  },
]
```
* Первые объекты - Рецепты, Вторые - категории, Третьи - отзывы
* Не лучше ли будет разбить это всё на три блока?..
* Сервер выдаёт 4-6 популярных рецептов, 4-5 популярных категорий и 4-6 последних отзыва (договариваемся об этом)

* `HTTP/1.1 200 OK` — за один запрос получили все записи
* `HTTP/1.1 500 Server Error` — ошибка на сервере