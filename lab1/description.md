# Лабораторная работа №1: Проектирование сервиса сокращения URL

## Постановка задачи

Необходимо спроектировать сервис сокращения URL, аналогичный **TinyURL**.  
Сервис должен принимать длинный URL и возвращать уникальный короткий URL.  
При переходе по короткому URL пользователь должен быть перенаправлен на исходный длинный URL.

---

## Функциональные требования

1. Пользователь может ввести длинный URL и получить короткий.  
2. При переходе по короткому URL происходит HTTP-редирект на оригинальный URL.  
3. Пользователи могут задавать кастомные короткие URL (псевдонимы).  
4. Короткие URL должны иметь ограниченный срок действия (например, 1 год).

---

## Нефункциональные требования

1. **Высокая доступность:** сервис должен быть доступен 99.9% времени.  
2. **Низкая задержка:** редирект должен происходить <100 мс.  
3. **Масштабируемость:** система должна поддерживать до 10 млн новых URL в месяц.  
   Соотношение чтений (редиректов) к записям (создание URL) — **100:1**.

---

## Задания:

1. Оценочные расчеты: Рассчитайте ожидаемое количество запросов в секунду (QPS) на чтение и запись, а также требуемый объем хранилища на 5 лет.
2. Проектирование API: Определите эндпоинты REST API для создания и получения URL.
3. Модель данных: Спроектируйте схему базы данных. Обоснуйте выбор между SQL и NoSQL.
4. Технические решения:
- Предложите и сравните 2-3 алгоритма для генерации уникальной короткой части URL (например, хэширование + Base62, инкрементальный счетчик + Base62).
- Опишите, как будет реализована поддержка кастомных псевдонимов и как обрабатывать конфликты.
- Предложите стратегию кэширования для ускорения редиректов.
5. UML-диаграмма: Нарисуйте компонентную диаграмму высокого уровня, показывающую основные сервисы (например, веб-сервер, сервис приложений, базу данных, кэш) и связи между ними.
6. Анализ узких мест: Определите потенциальные узкие места в вашем дизайне (например, генерация уникальных ключей при высокой нагрузке на запись, нагрузка на базу данных) и предложите способы их устранения.

--- 

## Ход работы

### 1. Оценочные расчёты

#### Расчёт QPS

Запросы на запись: 10 млн / (30 \* 24 \* 3600) ≈ 4 RPS

Запросы на чтение (редирект): 10 млн \* 100 / (30 \* 24 * 3600) ≈ 400 RPS

Система не требует запредельной производительности на запись, но должна уверенно обрабатывать тысячи запросов в секунду на чтение (редирект).

#### Объём хранилища

Общее количество записей: 10 млн \* 12 мес \* 5 лет = 600 млн 

Размер одной записи: 2048 + 8 + metadata(50) ≈ 2 Кб

Общий объем данных (без учета индексов и репликации):
600 млн \* 2 Кб ≈ 1,15 Гб.

C учетом индексов и репликации, общий объем данных составит примерно 1 ТБ.

---

### 2. Проектирование API

#### Создание короткой ссылки

Создает новую короткую ссылку. Позволяет указать кастомный псевдоним и срок жизни.

**Эндпоинт:**

`POST /api/urls`

**Тело запроса (JSON):**

```json
{
  "original_url": "https://www.example.com/very/long/path?with=params",
  "custom_alias": "myconf24", // необязательный параметр
  "ttl_seconds": 31536000 // необязательный параметр, по умолчанию 1 год (в секундах)
}
```

**Успешный ответ:**

- `201 Created`

```json
{
  "short_url": "https://short_url",
  "original_url": "https://www.example.com/very/long/with_huge_and_difficult_parametres",
  "expires_at": "2025-04-23T18:25:43Z",
  "created_at": "2024-04-23T18:25:43Z"
}
```

**Ошибки:**

- `400 Bad Request` - некорректный URL

- `409 Conflict` - кастомный псевдоним уже занят:

```json
{
"error": "ALIAS ALREADY EXISTS",
"message": "The requested custom alias is already in use",
"custom_alias": "my-custom-link"
}
```

#### Редирект по короткой ссылке

**Эндпоинт:**  
`GET /{short_key}` -> redirect `https://example.com/very/long/url` 

**Успешный ответ:**

Если понадобится аналитика, стоит выбрать код ответа `302 Found`

Header: Location: <original_long_url>

**Ошибки:**

- `404 Not Found` – ссылка не найдена

```json
{
  "error": "URL NOT FOUND",
  "message": "The requested short URL does not exist",
  "short_key": "abc123"
}
```

- `410 Gone` – ссылка просрочена 

```json
{
  "error": "URL EXPIRED",
  "message": "This short URL has expired and is no longer active",
  "short_key": "abc123",
  "expired_at": "2024-01-01T00:00:00Z"
}
```

- `400 Bad Request` – некорректный формат короткой ссылки 

```json
{
  "error": "INVALID SHORT KEY",
  "message": "Short key contains invalid characters",
  "short_key": "ab@c12!",
  "allowed_characters": "a-z, A-Z, 0-9, hyphen, underscore"
}
```

#### Удаление ссылки 

**Эндпоинт:** 
`DELETE /api/urls/{short_key}`

**Успешный ответ:**
`204 No Content` 

**Ошибки:**
- `404 Not Found` - ссылка не найдена
- `400 Bad Request` – некорректный формат короткой ссылки 

---

## 3. Модель данных

### БД: PostgreSQL

**Обоснование выбора:**

- ACID: Нам важна атомарность операций при проверке уникальности кастомного алиаса. Два пользователя не должны одновременно создать один и тот же кастомный ключ.

- Структура данных: Данные строго структурированы и не меняются (четкая схема).

- Индексы: Отлично работают для поиска exact match по ключу.

- Объем: 1 ТБ — комфортный объем для PostgreSQL.

- Необходимо удалять просроченные ссылки — в SQL это реализуется проще.  

### Схема таблицы links

| Поле        | Тип данных            | Описание                                   |
|--------------|-----------------------|-------------------------------------------------|
| id           | BIGINT | Первичный ключ (автоинкремент)                           |
| short_key    | VARCHAR(20)           | Уникальный ключ       |
| original_url     | VARCHAR(2048)         | Исходная ссылка                     |
| created_at   | TIMESTAMP             | Дата и время создания ссылки                |
| expires_at   | TIMESTAMP             | Дата и время окончания срока действия       |
| is_custom    | BOOLEAN               | Флаг, указывает, является ли ссылка кастомной |


Индексы:

- PRIMARY KEY (id) — для внутренних операций.

- UNIQUE INDEX (short_key) — для быстрого поиска по ключу и гарантии уникальности.

- INDEX (expires_at) — для фонового процесса удаления/архивации старых записей.

---

## 4. Технические решения

### Алгоритмы генерации коротких ключей

#### Хэширование (MD5/SHA-256) + Base62

- **Описание:** Берется original_url, считается хэш (например, MD5 -> 128 бит), берутся первые 48 бит, переводятся в Base62 (число в строку из [a-zA-Z0-9]). Получается строка длиной ~6-7 символов
- **Плюсы:**  
  - Детерминированность (один URL -> один ключ, экономия места)
  - Нет единой точки отказа
- **Минусы:**  
  - Возможны коллизии (разные URL могут дать одинаковый short code)
  - Нужно убедиться, что short code
не занят другим URL

#### 2. Инкрементальный счётчик + Base62

- **Описание:** Используется автоинкрементный ID из БД, затем кодируется в Base62
- **Плюсы:**  
  - Гарантированная уникальность
  - Простота реализации
- **Минусы:**  
  - Единая точка отказа (централизованный генератор ID)
  - Ключи предсказуемы

#### 3. Распределенный генератор ID (Snowflake-like)

- **Описание:** Генерация 64-битного числа из следующих компонентов:  
  - **Timestamp (41 бит)** — миллисекунды с эпохи (~69 лет)
  - **Node ID (10 бит)** — уникальный ID инстанса (до 1024 нод)
  - **Sequence (12 бит)** — последовательный номер (до 4096/мс) 
  Затем число кодируется в Base62 (≈11 символов)
- **Плюсы:**  
  - Уникальность без координации между нодами -> подходит для распределенных систем
  - Высокая производительность, генерация в памяти
  - Время встроено в ID, что упрощает отладку и шардирование  
- **Минусы:**  
  - Требуется управление уникальными Node ID 
  - Сложнее в реализации

#### 4. Случайная генерация + проверка коллизий

- **Описание:** Генерируется случайная строка длиной 6–8 символов из алфавита Base62, проверяется, есть ли она в БД, если есть - строка генерируется заново
- **Плюсы:**  
  - Высокая непредсказуемость  
  - Отсутствие координации между серверами (каждый сервер генерирует сам) -> подходит для распределенных систем
  - Простая реализация и масштабирование
- **Минусы:**  
  - Необходима проверка уникальности в БД 
  - Возможны редкие коллизии

Кастомные псевдонимы и конфликты
Реализация: Пользователь отправляет custom_alias. Сервер проверяет наличие такого short_key в БД.

Обработка конфликтов:

Если short_key свободен и срок действия не истек — создаем запись с флагом is_custom = true.

Если short_key занят (даже истекшей ссылкой — политика безопасности) — возвращаем HTTP 409 Conflict с сообщением "Alias already taken". Не перезаписываем.

---

### Обработка кастомных псевдонимов и конфликтов

Реализация: 
- Пользователь отправляет запрос `POST /api/urls` с параметром `custom_alias` 
- Сервис проверяет наличие `short_key = custom_alias` в БД

Обработка конфликтов:
- Если алиас свободен — создается запись с `is_custom = true`
- Если алиас существует и активен — возвращается `409 Conflict`

Защита от злоупотреблений:
- ограничение длины (3-8 символов);
- разрешены только буквы, цифры, дефис;
- не более 10 попыток в минуту.

---

### Стратегия кеширования

Так как у нас высокая нагрузка на чтение (редиректы), кэширование критически важно. Для кеширования будет использоваться Redis с политикой
вытеснения LRU (Least Recently Used). 

**Ключ:** `short_key`  
**Значение:** Полная запись из БД (включая `original_url`)

#### Логика работы

1. При запросе `GET /{short_key}` сначала проверяется кэш Redis 
2. Если в кэше есть (cache hit) — отдается редирект
3. Если нет (cache miss) — запрос к БД и сохранение результата в кэш 
4. При истечении срока действия ссылка удаляется из кэша

**Политика удаления (Eviction):**: LRU (Least Recently Used), так как старые/непопулярные ссылки не должны занимать память.

**Время жизни (TTL) кэша:**: Устанавливаем TTL, равный остаточному времени жизни ссылки, но не более 24 часов. Это гарантирует, что если ссылка "протухнет" в БД, она не будет долго жить в кэше.

#### Расчёт объёма и конфигурации Redis

- **Нагрузка:** 400 RPS на чтение  
- **Размер одной записи:** ~170 байт 
- **Кэшируемые данные:** 30% «горячих» ссылок  

10 млн \* 100 \* 30% = 300 млн активных записей
300 млн * 170 байт ≈ 51 ГБ

#### Рекомендации

- Использовать **Redis Cluster** для шардирования.  
- 64–128 ГБ RAM.  
- Политика вытеснения: LRU
- TTL: оставшееся время жизни ссылки, но не более 24 часов

---

## 5. UML-диаграмма

![diagram](images/diagram.png)

```uml
@startuml
!define RECTANGLE class
!include <tupadr3/font-awesome/server>
!include <tupadr3/font-awesome/database>
!include <tupadr3/font-awesome/users>

skinparam componentStyle rectangle
skinparam backgroundColor #FEFEFE
skinparam arrowColor #333333
skinparam borderColor #555555
skinparam shadowing true
skinparam defaultFontSize 12
skinparam defaultFontName "Helvetica"
skinparam linetype ortho
skinparam roundcorner 10


skinparam packageBackgroundColor #F8F9FA
skinparam packageBorderColor #6C757D
skinparam packageBorderThickness 2

skinparam componentBackgroundColor #E9ECEF
skinparam componentBorderColor #495057

skinparam databaseBackgroundColor #D4EDDA
skinparam databaseBorderColor #28A745

skinparam queueBackgroundColor #FFF3CD
skinparam queueBorderColor #FFC107

skinparam actorBackgroundColor #E2E3E5
skinparam actorBorderColor #383D41

title <size:18><b>Архитектура сервиса сокращения URL</b></size>

actor "Пользователь" as User

package "Входящий трафик" #F8F9FA {
    component "<size:14><b>L7 Load Balancer</b></size>\n(Application LB)" as L7_LB
}

package "Серверы приложений" #F8F9FA {
    component "<color:blue><b>Write Servers</b></color>" as Write1
    component "<color:green><b>Read Servers</b></color>" as Read1
}

package "LB" #F8F9FA {
    component "<b>L4 Load Balancer</b>\n(Network LB)" as L4_LB
}

package "PostgreSQL Cluster" #F8F9FA {
    database "<b>PRIMARY</b>\n<size:10>(Write)</size>" as PG_Primary
    
    package "Replicas" {
        database "<color:blue><b>REPLICA 1</b></color>\n<size:10>(READ)</size>" as PG_Replica1
        database "<color:blue><b>REPLICA 2</b></color>\n<size:10>(READ)</size>" as PG_Replica2
        database "<color:blue><b>REPLICA 3</b></color>\n<size:10>(READ)</size>" as PG_Replica3
    }
}

package "Cache" #F8F9FA {
    database "<color:#DC3545><b>Redis</b></color>\n<size:10>(Main Cache)</size>" as Redis_Main
}

package "Hash Generator" #F8F9FA {
    component "<b>Hash Generator</b>" as HashGen
    database "Redis\n<size:10>(check)</size>" as Redis_Hash
    database "PostgreSQL\n<size:10>(backup)</size>" as PG_Hash
}

package "Analytics" #F8F9FA {
    queue "Message Queue" as MQ
    component "Workers" as Workers
    database "Analytics DB" as AnalyticsDB
}

' Стили для стрелок
skinparam arrow {
    Color #555555
    FontColor #555555
    FontSize 10
}

' Connections
User -[#333333]-> L7_LB : "<size:10><b><color:blue>POST</color> / <color:green>GET</color></b></size>"

L7_LB -[#0066CC]-> Write1 : "<color:blue><b>POST</b></color>"
L7_LB -[#28A745]-> Read1 : "<color:green><b>GET</b></color>"

' Write flow
Write1 -[#0066CC]-> L4_LB : "<color:blue><b>WRITE</b></color>"
Write1 -[#FFC107]-> MQ : "<size:10>События</size>"
Write1 -[#DC3545]-> Redis_Main : "<size:10>кэш</size>"
Write1 -[#6F42C1]-> HashGen : "<size:10>ключ</size>"

' Read flow
Read1 -[#28A745]-> Redis_Main : "<size:10>чтение</size>"
Read1 -[#28A745]-> L4_LB : "<color:green><b>READ</b></color>"
Read1 -[#FFC107]-> MQ : "<size:10>События</size>"

' L4 routing
L4_LB -[#0066CC]-> PG_Primary : "<color:blue><b>WRITE</b></color>"
L4_LB -[#28A745]-> PG_Replica1 : "<color:green><b>READ</b></color>"
L4_LB -[#28A745]-> PG_Replica2 : "<color:green><b>READ</b></color>"
L4_LB -[#28A745]-> PG_Replica3 : "<color:green><b>READ</b></color>"

' Replication
PG_Primary -[#999999]-> PG_Replica1 : "<size:8>Async</size>"
PG_Primary -[#999999]-> PG_Replica2 : "<size:8>Async</size>"
PG_Primary -[#999999]-> PG_Replica3 : "<size:8>Async</size>"

' Hash Generator internals
HashGen -[#6F42C1]-> Redis_Hash : "<size:8>проверка</size>"
HashGen -[#6F42C1]-> PG_Hash : "<size:8>резерв</size>"

' Analytics pipeline
MQ -[#FFC107]-> Workers : "<size:8>consume</size>"
Workers -[#FFC107]-> AnalyticsDB : "<size:8>store</size>"

' Легенда
legend right
  | <b>Тип</b> | <b>Цвет</b> |
  |---|---|
  | <color:blue>POST / Write</color> | <back:blue>    </back> |
  | <color:green>GET / Read</color> | <back:green>    </back> |
  | <color:#FFC107>Analytics</color> | <back:#FFC107>    </back> |
  | <color:#6F42C1>Key Gen</color> | <back:#6F42C1>    </back> |
endlegend

@enduml
```

---

## 6. Анализ узких мест

### Генерация уникальных ключей при пиковых нагрузках на запись 

Проблема: 
- Проверка в БД при каждой попытке записи
- Единичная точка отказа - автоинкремент в БД

Решение: 
- Предварительная генерация пулов ID
- Несколько бд с разными диапазонами ID

### Нагрузка на БД при редиректах

Решение: 

- Кэширование 
- Несколько реплик для распределения read нагрузки.

### Удаление истекших ссылок

Проблема: 
- Огромная нагрузка на БД при чистке запросом `DELETE FROM links WHERE expires_at < now()`

Решение: 
- Использование партиционирования таблиц по дате (например, по месяцам), так как удаление целой партиции (DROP TABLE) — очень быстрая операция
- Использование фонового cron процесса, который удаляет записи пачками (batch delete) с паузами, чтобы не создавать нагрузку

### Geographical latency

Проблема: 
- Обслуживание пользователей из разных стран

Решение: 
- Расположение БД в разных географических зонах, каждая зона будет иметь: балансировщик, API, Redis, и реплику PostgreSQL для чтения
- Определение с помощью GeoDNS местоположения пользователя и направление запроса к ближайшему ДЦ
- Глобальная БД будет производить асинхронную репликацию
- Все операции записи будет идти в основной регион, а редиректы будут обрабатываться локально