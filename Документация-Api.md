## Rest Api
1. [Статистика](https://github.com/SuperBugCompany/politrange.webapi/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-Api#%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B0)
1. [Сайт](https://github.com/SuperBugCompany/politrange.webapi/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-Api#%D0%A1%D0%B0%D0%B9%D1%82)
1. [Персонажи](https://github.com/SuperBugCompany/politrange.webapi/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-Api#%D0%9F%D0%B5%D1%80%D1%81%D0%BE%D0%BD%D0%B0%D0%B6%D0%B8)
1. [Ключевое слово](https://github.com/SuperBugCompany/politrange.webapi/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-Api#%D0%9A%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D0%BE%D0%B5-%D1%81%D0%BB%D0%BE%D0%B2%D0%BE)

### Статистика
Адресс | Тип запроса | Описание | Сделано | Пример ответа JSON
---------- | ---------------- | ------------- | ------------ | --------------------
/api/stats/1 | get |Получить список имена с упоминанием указанного сайта | + | 1
api/stats/1?begin=10.01.15&end=12.31.15 | get | Получить список имена и упоминаний за период | + | 2

1.
```json
[
  {
    "personName": "Медведев",
    "rank": 25
  },
  {
    "personName": "Навальный",
    "rank": 25
  }
]
```
2.
``` json
[
  {
    "date": "2015-12-24T21:45:38",
    "persons": [
      {
        "name": "Путин",
        "rank": 662
      },
      {
        "name": "Медведев",
        "rank": 263
      },
      {
        "name": "Навальный",
        "rank": 81
      }
    ]
  }
]
```
### Сайт

Адресс | Тип запроса | Описание | Сделано | Пример ответа JSON
---------- | ---------------- | ------------- | ------------ | --------------------
/api/sites | get | Получить список сайтов | + | 1
/api/sites/1 | get | Получить сайт | + | 2
/api/sites | post | Добавить сайт | + | 3
/api/sites/1 | put | Обновить запись | + | 4
/api/sites | delete | Удалить сайт | + | 5
/api/sites/1/pages | get | Получить список страниц сайта | + | 6

1.
``` json
[
  {
    "siteId": 1,
    "name": "Lenta.ru"
  },
  {
    "siteId": 2,
    "name": "Gazeta.ru"
  }
] 
```

2.
``` json
{
  "siteId": 1,
  "name": "Lenta.ru"
} 
```

3.
``` json
{
  "siteId": 3,
  "name": "Lenta.ru"
} 
```

4.
` Status: OK or NotFound `

5.
` Status: OK or NotFound `

6.
``` json
[
  {
    "pageId": 1,
    "uri": "www.lenta.ru/new/100500"
  }
] 
```

### Персонажи
Адресс | Тип запроса | Описание | Сделано | Пример ответа JSON
---------- | ---------------- | ------------- | ------------ | --------------------
/api/persons | get | Получить список персонажи | + | 1
/api/persons/1 | get | Получить персонаж | + | 2
/api/persons | post | Добавить новый персонаж | + | 3
/api/persons/1 | put| Обновить персонаж | + | 4
/api/persons/1 | delete | Удалить персонаж | + | 5
/api/persons/1/keywords | get | Получить список ключевого слова | + | 6
/api/persons/1/keywords | post | Добавить ключевого слова | + | 7

1.
``` json
[
  {
    "personId": 1,
    "name": "Медведев"
  },
  {
    "personId": 3,
    "name": "Шойгу"
  }
]
```

2.
``` json
{
  "personId": 1,
  "name": "Медведев"
}
```

3.
``` json
{
  "personId": 4,
  "name": "Достоевский"
}
```

4.
` Status: OK or NotFound `

5.
` Status: OK or NotFound `

6.
``` json
[
  {
    "keywordId": 1,
    "name": "Медведеву"
  },
  {
    "keywordId": 2,
    "name": "Медведева"
  }
]
```

7.
``` json
{
  "keywordId": 9,
  "name": "Медведевым"
}
```

### Ключевое слово
Адресс | Тип запроса | Описание | Сделано | Пример ответа JSON
---------- | ---------------- | ------------- | ------------ | --------------------
/api/keywords/1 | put | Обновить ключевое слово | + | 1
/api/keywords/1 | delete | Удалить ключевое слово | + | 2

1.
` Status: OK or NotFound `

2.
` Status: OK or NotFound `
