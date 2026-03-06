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

## Быстрый старт

```js
const BASE_URL = 'https://new.kabinet.okuukitebi.edu.kg/api/v1'
const TOKEN = 'ваш_токен'

const headers = {
  'Authorization': `Bearer ${TOKEN}`,
  'Accept': 'application/json'
}

// Пример запроса
const res = await fetch(`${BASE_URL}/report/republic`, { headers })
const data = await res.json()
```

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

---

## 1. Отчёт по республике

Итоговая статистика по всей республике.

```
GET /api/v1/report/republic
```

**Запрос:**

```js
const res = await fetch(`${BASE_URL}/report/republic`, { headers })
const { data, pdf } = await res.json()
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

**Запрос:**

```js
// Все школы
const res = await fetch(`${BASE_URL}/schools`, { headers })

// Школы одной области
const res = await fetch(`${BASE_URL}/schools?region_id=3`, { headers })

// Поиск по названию
const res = await fetch(`${BASE_URL}/schools?q=Манас`, { headers })

const { data, total } = await res.json()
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

**Запрос:**

```js
const res = await fetch(`${BASE_URL}/schools/42`, { headers })
const { data } = await res.json()
```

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

**Запрос:**

```js
const res = await fetch(`${BASE_URL}/regions`, { headers })
const { data } = await res.json()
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

**Запрос:**

```js
const res = await fetch(`${BASE_URL}/regions/3`, { headers })
const { data, pdf } = await res.json()
```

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

**Запрос:**

```js
const res = await fetch(`${BASE_URL}/districts`, { headers })
const { data } = await res.json()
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

**Запрос:**

```js
const res = await fetch(`${BASE_URL}/districts/15`, { headers })
const { data, pdf } = await res.json()
```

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

**Запрос:**

```js
const query = encodeURIComponent('Аламудун')
const res = await fetch(`${BASE_URL}/search?q=${query}&type=all`, { headers })
const { data, query: q } = await res.json()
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

## Примеры на JavaScript

### Fetch API

```js
const BASE_URL = 'https://new.kabinet.okuukitebi.edu.kg/api/v1'
const TOKEN = 'ваш_токен'

async function apiRequest(path) {
  const res = await fetch(`${BASE_URL}${path}`, {
    headers: {
      'Authorization': `Bearer ${TOKEN}`,
      'Accept': 'application/json'
    }
  })

  if (!res.ok) {
    const err = await res.json()
    throw new Error(err.message || `HTTP ${res.status}`)
  }

  return res.json()
}

// Примеры использования
const republic      = await apiRequest('/report/republic')
const schools       = await apiRequest('/schools?region_id=3')
const school        = await apiRequest('/schools/42')
const regions       = await apiRequest('/regions')
const region        = await apiRequest('/regions/3')
const districts     = await apiRequest('/districts')
const district      = await apiRequest('/districts/15')
const searchResults = await apiRequest('/search?q=Манас&type=school')
```

### Axios

```js
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://new.kabinet.okuukitebi.edu.kg/api/v1',
  headers: {
    'Authorization': 'Bearer ваш_токен',
    'Accept': 'application/json'
  }
})

// Примеры
const { data: republic }  = await api.get('/report/republic')
const { data: schools }   = await api.get('/schools', { params: { region_id: 3 } })
const { data: school }    = await api.get('/schools/42')
const { data: regions }   = await api.get('/regions')
const { data: region }    = await api.get('/regions/3')
const { data: districts } = await api.get('/districts')
const { data: district }  = await api.get('/districts/15')
const { data: results }   = await api.get('/search', { params: { q: 'Манас', type: 'school' } })
```

---

## Работа с PDF

Поле `pdf.url` в ответах `/report/republic`, `/regions/{id}` и `/districts/{id}` содержит прямую ссылку на файл.

```js
const { pdf } = await apiRequest('/regions/3')

if (pdf.url) {
  // Открыть в новой вкладке
  window.open(pdf.url, '_blank')

  // Или скачать
  const a = document.createElement('a')
  a.href = pdf.url
  a.download = 'report.pdf'
  a.click()

  console.log(`Размер: ${pdf.size_mb} МБ`)
} else {
  console.log('PDF пока не готов')
}
```

> `pdf.url` может быть `null` — в этом случае PDF ещё не сгенерирован на сервере. Просто скрывайте кнопку скачивания если `pdf.url === null`.
