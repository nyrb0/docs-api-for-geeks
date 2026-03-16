# Окуу Китеп — API Reference

**Base URL:** `https://new.kabinet.okuukitebi.edu.kg/api/v1`

---

## Аутентификация

Каждый запрос должен содержать заголовок:

```
Authorization: Bearer YOUR_TOKEN
```

Если токен отсутствует или неверный — сервер вернёт:

```json
HTTP 401
{
  "message": "Unauthorized"
}
```

---

---

## Содержание

1. [Отчёт по республике](#1-отчёт-по-республике)
2. [Список школ](#2-список-школ)
3. [Школа по ID](#3-школа-по-id)
4. [Список областей](#4-список-областей)
5. [Область по ID](#5-область-по-id)
6. [Список районов](#6-список-районов)
7. [Район по ID](#7-район-по-id)
8. [Поиск](#8-поиск)
9. [Детальный отчёт Д10](#9-детальный-отчёт-д10)

---

## 1. Отчёт по республике

Итоговая статистика по всей республике.

```
GET /api/v1/report/republic
```

**Ответ:**

```json
{
  "data": {
    "student_count": 1234567,
    "total_books": 2345678,
    "given_books": 1900000,
    "security_percent": 83.5,
    "usage_percent": 81.0
  },
  "pdf": {
    "url": "https://new.kabinet.okuukitebi.edu.kg/storage/d10_api/republic_report.pdf",
    "size_mb": 1.24,
    "type": "pdf"
  }
}
```

**Поля `data`:**

| Поле               | Тип   | Описание            |
|--------------------|-------|---------------------|
| `student_count`    | int   | Кол-во учеников     |
| `total_books`      | int   | Общий фонд книг     |
| `given_books`      | int   | Выдано книг         |
| `security_percent` | float | % обеспеченности    |
| `usage_percent`    | float | % использования     |

**Поля `pdf`:**

| Поле      | Тип         | Описание                              |
|-----------|-------------|---------------------------------------|
| `url`     | string\|null | Ссылка на PDF. `null` — если не готов |
| `size_mb` | float\|null  | Размер в МБ                           |
| `type`    | string      | Всегда `"pdf"`                        |

---

## 2. Список школ

Все школы с их статистикой. Поддерживает фильтрацию.

```
GET /api/v1/schools
```

**Query-параметры (все необязательные):**

| Параметр      | Тип    | Описание                 |
|---------------|--------|--------------------------|
| `region_id`   | int    | Фильтр по области        |
| `district_id` | int    | Фильтр по району         |
| `q`           | string | Поиск по названию школы  |

**Примеры:**

```
GET /api/v1/schools
GET /api/v1/schools?region_id=3
GET /api/v1/schools?district_id=15
GET /api/v1/schools?q=Манас
GET /api/v1/schools?region_id=3&q=Манас
```

**Ответ:**

```json
{
  "data": [
    {
      "id": 42,
      "name": "Средняя школа №5 им. Манаса",
      "security_percent": 76.3,
      "student_count": 450,
      "total_books": 900,
      "given_books": 686,
      "usage_percent": 76.2,
      "region": {
        "id": 3,
        "name": "Чуйская область"
      },
      "district": {
        "id": 15,
        "name": "Аламудунский район"
      },
      "latitude": 42.871,
      "longitude": 74.596,
      "stats_computed_at": "2026-03-06T10:00:00.000000Z"
    }
  ],
  "total": 1
}
```

**Поля элемента:**

| Поле                | Тип          | Описание                                      |
|---------------------|--------------|-----------------------------------------------|
| `id`                | int          | ID школы                                      |
| `name`              | string       | Название                                      |
| `security_percent`  | float\|null  | % обеспеченности учебниками                   |
| `student_count`     | int\|null    | Кол-во учеников                               |
| `total_books`       | int\|null    | Общий фонд книг                               |
| `given_books`       | int\|null    | Выдано книг                                   |
| `usage_percent`     | float\|null  | % использования                               |
| `region`            | object\|null | `{ id, name }` — область                     |
| `district`          | object\|null | `{ id, name }` — район                       |
| `latitude`          | float\|null  | Широта (для карты)                            |
| `longitude`         | float\|null  | Долгота (для карты)                           |
| `stats_computed_at` | string\|null | Дата последнего обновления статистики (ISO 8601) |

> Поля со статистикой (`security_percent`, `student_count` и др.) могут быть `null` если данные ещё не обновлены на сервере.

---

## 3. Школа по ID

Данные одной конкретной школы.

```
GET /api/v1/schools/{id}
```

**Параметр пути:**

| Параметр | Тип | Описание |
|----------|-----|----------|
| `id`     | int | ID школы |

**Ответ:**

```json
{
  "data": {
    "id": 42,
    "name": "Средняя школа №5 им. Манаса",
    "security_percent": 76.3,
    "region": {
      "id": 3,
      "name": "Чуйская область"
    },
    "district": {
      "id": 15,
      "name": "Аламудунский район"
    },
    "latitude": 42.871,
    "longitude": 74.596,
    "stats_computed_at": "2026-03-06T10:00:00.000000Z"
  }
}
```

**Если школа не найдена:**

```json
HTTP 404
{
  "message": "Школа не найдена"
}
```

---

## 4. Список областей

Все активные области.

```
GET /api/v1/regions
```

**Ответ:**

```json
{
  "data": [
    { "id": 1, "name": "Баткенская область" },
    { "id": 2, "name": "Джалал-Абадская область" },
    { "id": 3, "name": "Иссык-Кульская область" },
    { "id": 4, "name": "Нарынская область" },
    { "id": 5, "name": "Ошская область" },
    { "id": 6, "name": "Таласская область" },
    { "id": 7, "name": "Чуйская область" }
  ]
}
```

---

## 5. Область по ID

Статистика Д10 по конкретной области и ссылка на PDF-отчёт.

```
GET /api/v1/regions/{id}
```

**Параметр пути:**

| Параметр | Тип | Описание   |
|----------|-----|------------|
| `id`     | int | ID области |

**Ответ:**

```json
{
  "data": {
    "id": 3,
    "name": "Чуйская область",
    "student_count": 210000,
    "total_books": 400000,
    "given_books": 330000,
    "security_percent": 85.2,
    "usage_percent": 82.5
  },
  "pdf": {
    "url": "https://new.kabinet.okuukitebi.edu.kg/storage/d10_api/region_3.pdf",
    "size_mb": 0.87,
    "type": "pdf"
  }
}
```

**Поля `data`:**

| Поле               | Тип    | Описание            |
|--------------------|--------|---------------------|
| `id`               | int    | ID области          |
| `name`             | string | Название            |
| `student_count`    | int    | Кол-во учеников     |
| `total_books`      | int    | Общий фонд книг     |
| `given_books`      | int    | Выдано книг         |
| `security_percent` | float  | % обеспеченности    |
| `usage_percent`    | float  | % использования     |

**Если область не найдена:**

```json
HTTP 404
{
  "message": "Область не найдена"
}
```

---

## 6. Список районов

Все активные районы.

```
GET /api/v1/districts
```

**Ответ:**

```json
{
  "data": [
    { "id": 1, "name": "Аламудунский район" },
    { "id": 2, "name": "Жайылский район" },
    { "id": 3, "name": "Кеминский район" }
  ]
}
```

---

## 7. Район по ID

Статистика Д10 по конкретному району и ссылка на PDF-отчёт.

```
GET /api/v1/districts/{id}
```

**Параметр пути:**

| Параметр | Тип | Описание  |
|----------|-----|-----------|
| `id`     | int | ID района |

**Ответ:**

```json
{
  "data": {
    "id": 15,
    "name": "Аламудунский район",
    "student_count": 35000,
    "total_books": 67000,
    "given_books": 55000,
    "security_percent": 81.0,
    "usage_percent": 82.1
  },
  "pdf": {
    "url": "https://new.kabinet.okuukitebi.edu.kg/storage/d10_api/district_15.pdf",
    "size_mb": 0.45,
    "type": "pdf"
  }
}
```

**Поля `data`:**

| Поле               | Тип    | Описание            |
|--------------------|--------|---------------------|
| `id`               | int    | ID района           |
| `name`             | string | Название            |
| `student_count`    | int    | Кол-во учеников     |
| `total_books`      | int    | Общий фонд книг     |
| `given_books`      | int    | Выдано книг         |
| `security_percent` | float  | % обеспеченности    |
| `usage_percent`    | float  | % использования     |

**Если район не найден:**

```json
HTTP 404
{
  "message": "Район не найден"
}
```

---

## 8. Поиск

Поиск школ, областей и районов по названию.

```
GET /api/v1/search?q=<запрос>
```

**Query-параметры:**

| Параметр | Тип    | Обязательный | Описание                                                       |
|----------|--------|:------------:|----------------------------------------------------------------|
| `q`      | string | ✓            | Поисковый запрос (минимум 2 символа)                           |
| `type`   | string |              | Фильтр: `school`, `region`, `district`, `all` (по умолчанию `all`) |

**Примеры:**

```
GET /api/v1/search?q=Аламудун
GET /api/v1/search?q=Манас&type=school
GET /api/v1/search?q=Чуйская&type=region
```

**Ответ:**

```json
{
  "data": [
    {
      "id": 3,
      "name": "Чуйская область",
      "type": "region"
    },
    {
      "id": 15,
      "name": "Аламудунский район",
      "type": "district",
      "region": { "id": 3, "name": "Чуйская область" }
    },
    {
      "id": 102,
      "name": "Аламудунская средняя школа №1",
      "type": "school",
      "district": { "id": 15, "name": "Аламудунский район" },
      "region": { "id": 3, "name": "Чуйская область" }
    }
  ],
  "query": "Аламудун"
}
```

**Структура элементов:**

Для `type: "region"`:
```json
{
  "id": 3,
  "name": "Чуйская область",
  "type": "region"
}
```

Для `type: "district"`:
```json
{
  "id": 15,
  "name": "Аламудунский район",
  "type": "district",
  "region": { "id": 3, "name": "Чуйская область" }
}
```

Для `type: "school"`:
```json
{
  "id": 102,
  "name": "Аламудунская средняя школа №1",
  "type": "school",
  "district": { "id": 15, "name": "Аламудунский район" },
  "region": { "id": 3, "name": "Чуйская область" }
}
```

**Если запрос короче 2 символов:**

```json
HTTP 422
{
  "message": "Запрос слишком короткий (минимум 2 символа)"
}
```

> Результаты по школам ограничены 50 записями.

---

## Коды ответов

| Код | Значение                                |
|-----|-----------------------------------------|
| 200 | Успешно                                 |
| 401 | Неверный или отсутствующий токен        |
| 404 | Объект не найден                        |
| 422 | Ошибка валидации (неверные параметры)   |
| 500 | Внутренняя ошибка сервера               |

---

## Работа с PDF

Поле `pdf.url` в ответах `/report/republic`, `/regions/{id}` и `/districts/{id}` содержит прямую ссылку на PDF-файл.

- Если `pdf.url` содержит ссылку — файл готов, можно скачать или открыть
- Если `pdf.url = null` — PDF ещё не сгенерирован на сервере

---

## 9. Детальный отчёт Д10

Подробный отчёт по книгам в разрезе классов и предметов. Аналог отчёта Д10 библиотекаря, но через API с возможностью агрегации по любому уровню (школа → район → область → республика).

```
GET /api/v1/report/d10
```

### Query-параметры (все необязательные)

| Параметр      | Тип    | Значения                                        | По умолчанию | Описание                          |
|---------------|--------|------------------------------------------------|--------------|-----------------------------------|
| `language`    | string | `all`, `kyrgyz`, `russian`, `uzbek`, `tajik`   | `all`        | Язык книги                        |
| `recommended` | int    | `0`, `1`                                        | все          | Фильтр по рекомендованным книгам  |
| `region_id`   | int    | ID из `/regions`                                | —            | Фильтр по области                 |
| `district_id` | int    | ID из `/districts`                              | —            | Фильтр по району                  |
| `school_id`   | int    | ID из `/schools`                                | —            | Фильтр по конкретной школе        |

> **Важно:** параметры передаются через `&`, не через `?`. Правильно: `?region_id=1&language=russian`. Неправильно: `?region_id=1?language=russian`.

### Логика фильтров (приоритет от узкого к широкому)

| Переданные параметры           | Результат                              |
|-------------------------------|----------------------------------------|
| `school_id=42`                | Данные одной школы                     |
| `district_id=15`              | Агрегация по всем школам района        |
| `region_id=3`                 | Агрегация по всем школам области       |
| *(ничего)*                    | Агрегация по всей республике           |
| `district_id=15&language=russian` | Район + только русскоязычные книги |
| `region_id=3&recommended=1`   | Область + только рекомендованные       |

> Если указаны одновременно `school_id` и `district_id` — используется `school_id` (самый узкий фильтр).

### Примеры запросов

```
# Вся республика, все книги
GET /api/v1/report/d10

# Вся республика, только русскоязычные книги
GET /api/v1/report/d10?language=russian

# Вся республика, только кыргызские рекомендованные
GET /api/v1/report/d10?language=kyrgyz&recommended=1

# Одна область
GET /api/v1/report/d10?region_id=3

# Область + язык
GET /api/v1/report/d10?region_id=3&language=russian

# Один район
GET /api/v1/report/d10?district_id=15

# Район + рекомендованные + язык
GET /api/v1/report/d10?district_id=15&language=kyrgyz&recommended=1

# Одна школа
GET /api/v1/report/d10?school_id=42

# Школа + только русскоязычные
GET /api/v1/report/d10?school_id=42&language=russian

# Школа + только нерекомендованные
GET /api/v1/report/d10?school_id=42&recommended=0
```

### Ответ

```json
{
  "data": [
    {
      "grade": "1",
      "count_student": 34000,
      "subjects": [
        {
          "subject_name": "Математика",
          "count_student": 34000,
          "count_found": 28500,
          "usage": 25000,
          "security_percent": 83.82,
          "usage_percent": 87.72,
          "books": [
            {
              "name_book_or_author": "Математика - А.Керезбеков",
              "language": "kyrgyz",
              "count_found": 15000,
              "usage": 13500,
              "security_percent": 44.12,
              "usage_percent": 90.0
            },
            {
              "name_book_or_author": "Математика - Б.Иванов",
              "language": "russian",
              "count_found": 13500,
              "usage": 11500,
              "security_percent": 39.71,
              "usage_percent": 85.19
            }
          ]
        },
        {
          "subject_name": "Кыргыз тили",
          "count_student": 34000,
          "count_found": 30000,
          "usage": 28000,
          "security_percent": 88.24,
          "usage_percent": 93.33,
          "books": [
            {
              "name_book_or_author": "Кыргыз тили - К.Сартбаев",
              "language": "kyrgyz",
              "count_found": 30000,
              "usage": 28000,
              "security_percent": 88.24,
              "usage_percent": 93.33
            }
          ]
        }
      ]
    },
    {
      "grade": "2",
      "count_student": 32000,
      "subjects": []
    },
    {
      "grade": "2-(12)",
      "count_student": 5000,
      "subjects": []
    }
  ],
  "filters": {
    "language": "all",
    "recommended": null,
    "region_id": 3,
    "district_id": null,
    "school_id": null,
    "region_name": "Чуйская область"
  },
  "total_schools": 245
}
```

### Структура ответа

**Корневой уровень:**

| Поле            | Тип    | Описание                                       |
|-----------------|--------|-------------------------------------------------|
| `data`          | array  | Массив классов с предметами и книгами           |
| `filters`       | object | Применённые фильтры (включая названия)          |
| `total_schools` | int    | Сколько школ попало в выборку                   |

**Элемент `data[]` (класс):**

| Поле            | Тип    | Описание                             |
|-----------------|--------|--------------------------------------|
| `grade`         | string | Название класса: `"1"`, `"2-(12)"`   |
| `count_student` | int    | Кол-во учеников в параллели          |
| `subjects`      | array  | Предметы с книгами                   |

**Элемент `subjects[]` (предмет):**

| Поле               | Тип    | Описание                                                    |
|--------------------|--------|-------------------------------------------------------------|
| `subject_name`     | string | Название предмета                                           |
| `count_student`    | int    | Кол-во учеников (дублирует из класса для удобства)          |
| `count_found`      | int    | Всего книг в фонде по этому предмету                        |
| `usage`            | int    | Сколько книг выдано (используется)                           |
| `security_percent` | float  | % обеспеченности: `(count_found / count_student) × 100`     |
| `usage_percent`    | float  | % использования: `(usage / count_found) × 100`              |
| `books`            | array  | Список книг внутри предмета                                  |

**Элемент `books[]` (книга):**

| Поле                  | Тип    | Описание                                             |
|-----------------------|--------|------------------------------------------------------|
| `name_book_or_author` | string | Название и автор: `"Математика - А.Керезбеков"`      |
| `language`            | string | Язык книги: `kyrgyz`, `russian`, `uzbek`, `tajik`    |
| `count_found`         | int    | Кол-во экземпляров в фонде                           |
| `usage`               | int    | Кол-во выданных экземпляров                          |
| `security_percent`    | float  | % обеспеченности этой книгой                         |
| `usage_percent`       | float  | % использования этой книги                           |

**Объект `filters`:**

| Поле            | Тип          | Описание                             |
|-----------------|--------------|--------------------------------------|
| `language`      | string       | Применённый фильтр языка             |
| `recommended`   | int\|null    | Фильтр рекомендованных               |
| `region_id`     | int\|null    | ID области                           |
| `region_name`   | string       | Название области (если указан ID)    |
| `district_id`   | int\|null    | ID района                            |
| `district_name` | string       | Название района (если указан ID)     |
| `school_id`     | int\|null    | ID школы                             |
| `school_name`   | string       | Название школы (если указан ID)      |

### Порядок классов

Классы всегда отсортированы: `1, 2, 2-(12), 3, 4, 5, 5-(12), 6, 7, 7-(12), 8, 9, 10, 11`

### Ошибки валидации

Если параметры указаны неверно, сервер вернёт `HTTP 422`:

```json
{
  "error": "Ошибка валидации параметров",
  "details": {
    "region_id": ["Область с таким ID не найдена"],
    "language": ["Допустимые значения language: all, kyrgyz, russian, uzbek, tajik"]
  },
  "hint": "Параметры передаются через & (не ?). Пример: /api/v1/report/d10?region_id=1&language=russian"
}
```
