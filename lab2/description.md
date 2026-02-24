# Лабораторная работа №2: Проектирование рекомендательной ленты для социальной сети

## Постановка задачи

К вам обратился Product Owner популярной социальной сети, с целью обеспечить доступ пользователя к контенту даже на парковке. Ваша задача – спроектировать архитектуру сервиса ленты постов для социальной сети. Пользователь подписывается на авторов, видит их новые посты в своей персональной ленте, может открывать комментарии и получать уведомления о новых событиях почти в реальном времени.

---

## Функциональные требования

1. Регистрация/логин, управление профилем.
2. Подписка/отписка на авторов.
3. Публикация постов (текст + опциональные медиа-ссылки).
4. Просмотр персональной ленты с бесконечной прокруткой (пагинация по курсору, а не по offset).
5. Добавление и чтение комментариев к постам.
6. Уведомления в реальном времени о новых постах подписок и новых комментариях к моим постам.

---

## Нефункциональные требования

1. Низкая задержка чтения ленты: p95 < 150 мс для партии из 20 элементов.
2. Высокая пропускная способность записи комментариев (бурсты до 10k RPS без 5xx).
3. Горизонтальное масштабирование ключевых компонентов.
4. Устойчивость к сбоям брокера/воркеров: события не теряются
5. Идемпотентность обработчиков событий и безопасная повторная доставка.

--- 

## Ход работы

### 1. Оценочные расчёты

#### Суточные и пиковые RPS

---

__Публикация постов__

Суточный объем: 1 млн постов в день
RPS средний: 10 млн / 86400 ≈ 12 RPS
RPS пиковый: ~36 RPS

---

__Доставки постов в ленты__

В среднем 100 подписчиков на пользователя
Операций в день: 1 млн \* 100 = 100 млн операций
RPS средний: 100млн / 86400 = 1157 RPS
RPS пиковый: ~ 3471 RPS

---

__Чтение ленты__

Активные пользователи (10 млн): 20 открытий в день

Средне-активные пользователи (5 млн): 10 открытий в день

Пассивные пользователи (3 млн): 2 открытия в день

Всего открытий ленты в день = (10 млн \* 20) + (5 млн \* 10) + (3 млн \* 2) =
256 млн

В среднем у нас 3 запроса партий по 20 постов

Запросов партий в день: 256 млн \* 3 = 768 млн в день

RPS средний: 768 млн / 86400 ≈ 8889 RPS

RPS пиковый: ≈ 26667 RPS

---

__Запись комментариев__

В среднем только 20% постов получают комментарии, и в среднем пишется по 5 комментариев

Комментариев в день: 1 млн \* 20% \* 5 = 1 млн

RPS средний: 1 млн / 86400 ≈ 12 RPS

RPS пиковый: 10000 RPS

---

__Чтение комментариев__

Комментарии читают в 5 раз чаще, чем пишут

RPS средний: 1 млн * 5 / 86400 ≈ 58 RPS

RPS пиковый: ≈ 174 RPS

---

#### Объём хранилища

Расчет объема хранения на 1 и 3 года: посты (метаданные), индексы
ленты, комментарии, кэш

---

__Посты (метаданные)__

Средний размер метаданных поста: 512 Б

Ежедневно: 1 млн \* 512 Б ≈ 256 МБ

Итого за 1 год: 256 МБ \* 365 ≈ 94 ГБ

Итого за 3 года: 282 ГБ

---

__Индексы ленты__

Одна запись индекса (id поста, id автора, timestamp) имеет размер: 32 Б

Ежедневно: 100 млн * 32 Б ≈ 3,2 ГБ в день

Итого за 1 год: 3,2 ГБ * 365 ≈ 1,2 ТБ

Итого за 3 года ≈ 3,6 ТБ

---

__Комментарии__

Средний размер комментария: 512 Б

Ежедневно: 1 млн \* 512 Б ≈ 512 МБ в день

Итого за 1 год: 512 МБ \* 365 ≈ 187 ГБ

Итого за 3 года: 561 ГБ

---

__Кэш__

10 млн активных пользователей и в среднем 3 запроса партий по 20 постов

Количество записей в кэше: 600 млн

Итого: 600 млн * 4 КБ (размер одной записи в кэше) ≈ 2,4 ТБ

---

#### Итоговые значения

| Компонент | Объём |
|-----------|-------|
| **Ежедневный прирост** | |
| Посты (метаданные) | 256 МБ/день |
| Индексы ленты | 3,2 ГБ/день |
| Комментарии | 512 МБ/день |
| **ИТОГО в день** | **~4 ГБ/день** |
| | |
| **За 1 год** | |
| Посты (метаданные) | ~94 ГБ |
| Индексы ленты (fanout) | ~1,2 ТБ |
| Комментарии | 187 ГБ |
| Кэш лент |  2,4 ТБ |
| **ИТОГО за 1 год** | **~3,9 ТБ** (без учета кэша) |
| | |
| **За 3 года** | |
| Посты (метаданные) | 282 ГБ |
| Индексы ленты (fanout) | 3,6 ТБ |
| Комментарии | 561 ГБ |
| Кэш лент | 2,4 ТБ |
| **ИТОГО за 3 года** | **6,8 ТБ** (без учета кэша) |

---

### 2. Модель данных

#### Реляционные таблицы

**Таблица users**

| Поле | Тип |
|------|-----|
| id | BIGINT PRIMARY KEY | 
| username | VARCHAR UNIQUE NOT NULL | 
| email | VARCHAR UNIQUE NOT NULL | 
| password_hash | VARCHAR NOT NULL | 
| display_name | VARCHAR | 
| avatar_url | TEXT | 
| created_at | TIMESTAMP NOT NULL | 
| updated_at | TIMESTAMP | 

Индексы:
- UNIQUE INDEX email 
- UNIQUE INDEX username 

**Таблица posts**

| Поле | Тип | Описание |
|------|-----|----------|
| id | BIGINT PRIMARY KEY | Snowflake ID |
| author_id | BIGINT NOT NULL | FK users.id |
| content | TEXT NOT NULL | Текст поста |
| media_urls | TEXT | Массив ссылок на статику |
| created_at | TIMESTAMP NOT NULL | |
| updated_at | TIMESTAMP | |

Индексы:
- INDEX (author_id, created_at DESC) (для профиля автора)
- INDEX created_at DESC (для ленты)


**Таблица subscriptions**

| Поле | Тип | Описание |
|------|-----|----------|
| id | BIGINT PRIMARY KEY | Snowflake ID |
| follower_id | BIGINT NOT NULL | Подписчики |
| followee_id | BIGINT NOT NULL | Подписки |
| created_at | TIMESTAMP NOT NULL | |

Индексы:
- UNIQUE INDEX (follower_id, followee_id) 
- INDEX follower_id 
- INDEX followee_id 

**Таблица comments**

| Поле | Тип | Описание |
|------|-----|----------|
| id | BIGINT PRIMARY KEY | Snowflake ID |
| post_id | BIGINT NOT NULL | FK posts.id |
| author_id | BIGINT NOT NULL | FK users.id |
| text | TEXT NOT NULL | |
| created_at | TIMESTAMP NOT NULL | |
| edited_at | TIMESTAMP | |

Индексы:
- INDEX (post_id, created_at DESC) (важен для запроса определенного количества последних комментариев к посту")

**Таблица outbox_events**

Это паттерн Outbox для Kafka

| Поле | Тип | Описание |
|------|-----|----------|
| id | BIGINT PRIMARY KEY | Snowflake ID |
| aggregate_type | VARCHAR NOT NULL | 'post', 'comment', 'subscription' |
| aggregate_id | BIGINT NOT NULL | ID сущности |
| event_type | VARCHAR NOT NULL | 'post.created', 'comment.added' |
| payload | JSONB NOT NULL | Данные события |
| status | VARCHAR NOT NULL | 'pending', 'processed', 'failed' |
| created_at | TIMESTAMP NOT NULL | |
| processed_at | TIMESTAMP | |

Когда создаётся пост, в одной транзакции производится INSERT в таблицы posts и outbox_events. Затем события читаются и и отправляются в Kafka. Если Kafka аварийно завершится, то события не будут потеряны, они останутся в БД.

---

#### Хранилище ленты 

Для обычных пользователей (у которых подписчиков меньше 10 тысяч):

- используется подход fanout-on-write
- cтруктура данных Redis Sorted Set с ключом user_id, где score = timestamp поста, value = post_id
- при публикации Worker добавляет post_id в ленты всех подписчиков автора
- размер ленты ограничивается 1000 последними постами

Для популярных блогеров/знаменитостей (>10000 подписчиков):

- используется подход fanout-on-read
- посты хранятся в отдельных Sorted Sets
- при чтении ленты система параллельно подгружает посты от знаменитостей, на которых подписан пользователь, и объединяет их с предварительно собранной лентой от обычных авторов
- это предотвращает необходимость делать fanout в миллионы лент при каждой публикации популярного автора

---

#### Кэширование 

Будет использоваться кэш постов (по ключу post_id c TTL 1 час) и кэш профилей (по ключу user_id с TTL 30 минут)

---

### 3. Технические решения 

#### Outbox/Transactional messaging

**Проблема:** Когда пользователь публикует пост, отправляется событие в Kafka. Если Kafka упадет - событие потеряется. 

**Решение:**
- В одной транзакции с сохранением поста в БД сохраняем событие в таблицу outbox_events;
- Отдельный процесс раз в секунду смотрит в эту таблицу и отправляет события в Kafka;
- Если Kafka упадет, событие останется в БД;
- После успешной отправки события помечаем его как обработанное.

#### Пагинация для infinite scroll

Когда пользователь скроллит ленту, запоминается последний увиденный пост (курсор). При следующей загрузке запрашиваются 20 постов после этого курсора.

#### Стратегия формирования ленты

Используется два подхода:

- **Для обычных авторов (меньше 10к подписчиков):** Когда автор публикует пост, пост добавляется в ленты всех его подписчиков.
- **Для знаменитостей (больше 10к подписчиков):** Посты хранятся отдельно. Когда пользователь открывает ленту, подгружаются посты знаменитостей отдельно и смешиваются с основной лентой. В противном случае, при публикации пришлось бы обновлять ленты миллионов подписчиков.

#### Идемпотентность и повторная доставка

**Проблема:** отдельный процесс отправил событие в Kafka -> Kafka не подтвердила -> отправляем ещё раз -> получаем два одинаковых события.

**Решение:**
- Каждому событию даём уникальный id;
- Сохраняем какие события уже обработали;
- Если пришло событие с уже обработанным ID - игнорируем.

#### Гидратация

**Проблема:** Из ленты можно получить только ID постов, Но пользователь должен видеть все данные о посте: текст, медиа, имя автора, количество лайков и комментариев.

- Батч 20 постов
- Таймаут Redis 50 мс
- Таймаут PostgreSQL 200 мс (если больше, возвращаем частичный результат)

#### Бэкапы и репликация

PostgreSQL
- Каждую ночь делается полную копию всей базы
- Каждые 6 часов – копируется только то, что изменилось с последнего раза
- Бэкап хранится 30 дней 
- Если бд сломается, то время восстановления 2-4 часа
- 2 точные копии работают параллельно с primary базой (если primary бд упадет – одна из копий становится primary за 1-2 минуты)
- Отставание меньше 1 секунды 

Redis
- Каждый час снимок всей памяти
- Все команды записываются в лог файл
- Бэкапы хранятся 7 дней
- Если Redis сломается, загружается снимок и восстанавливается из лога файла
- 2 копии для каждого Redis сервера (автоматическое переключение если primary сервер упадет)
- Копирование с небольшой задержкой (асинхронно)

Kafka
- Каждое сообщение записывается на 3 разных сервера
- Работа продолжается даже если часть серверов упадет
- Срок хранения 7 дней
- Восстановление обычно не нужно

### 4. UML

#### Component / Container (уровень микросервисов, хранилища, кэш)

![components](images/components.png)

```uml
@startuml
!define RECTANGLE class

skinparam rectangle {
    BackgroundColor LightBlue
    BorderColor Black
    FontStyle Bold
}

skinparam database {
    BackgroundColor LightGray
    BorderColor Black
}

skinparam node {
    BackgroundColor LightYellow
    BorderColor Black
}

skinparam arrow {
    Color Black
    FontSize 10
}

title Архитектура сервиса ленты постов

rectangle "Пользователь" as User

rectangle "L7 Load Balancer" as L7_LB

rectangle "API Services\n(Posts, Comments, Subscriptions)" as API

rectangle "ID Generator\n(Snowflake)" as IDGen

rectangle "L4 Load Balancer" as L4_LB

rectangle "WebSocket Gateway" as Gateway

database "PostgreSQL\nPRIMARY\n(Write)" as PG_Primary
database "PostgreSQL\nREPLICA\n(READ)" as PG_Replica1
database "PostgreSQL\nREPLICA\n(READ)" as PG_Replica2

rectangle "S3 Backups" as S3
rectangle "Geo Replica" as GeoReplica

node "Kafka" as Kafka

rectangle "Analytics Worker" as AnalyticsWorker
rectangle "Notification Worker" as NotifWorker
rectangle "Feed Worker" as FeedWorker

database "Redis\n(Почта, профили, события)" as Redis

database "Analytics DB" as AnalyticsDB
database "Notification DB" as NotifDB

' Connections
User --> L7_LB

L7_LB --> API

API --> IDGen : "generate ID"

API --> L4_LB

L4_LB --> PG_Primary : "WRITE"
PG_Primary --> S3 
PG_Primary --> GeoReplica 

PG_Primary --> PG_Replica1 : "async"
PG_Primary --> PG_Replica2 : "async"

L4_LB --> PG_Replica1 : "READ"
L4_LB --> PG_Replica2 : "READ"

PG_Primary --> Kafka : "events"

Kafka --> AnalyticsWorker
Kafka --> NotifWorker
Kafka --> FeedWorker

AnalyticsWorker --> AnalyticsDB
NotifWorker --> NotifDB
NotifWorker --> Redis

FeedWorker --> Redis

Redis --> Gateway

API --> Redis

L7_LB --> Gateway

@enduml
```

#### Sequence (три сценария)
**Публикация поста с Outbox и доставкой события**

![sequence1](images/sequence1.png)

```uml
@startuml
title Публикация поста с Outbox и доставкой события

actor "Пользователь" as User
participant "API Gateway" as Gateway
participant "Post Service" as PostService
participant "PostgreSQL" as PostgreSQL
participant "Kafka" as Kafka
participant "Feed Worker" as FeedWorker
participant "Redis" as Redis

== Синхронная часть ==

User -> Gateway: POST /posts\n"сообщение!"
Gateway -> PostService: Создание поста
PostService -> PostgreSQL: Сохранение поста

group Транзакция
    PostService -> PostgreSQL: BEGIN
    PostService -> PostgreSQL: INSERT INTO posts\n(author_id=36, content)
    PostgreSQL --> PostService: post_id = 100 : 
    PostService -> PostgreSQL: INSERT INTO outbox_events\n(post.created, post_id=100)
    PostService -> PostgreSQL: COMMIT
end

PostService --> Gateway: 201 Created
Gateway --> User: Пост опубликован

== Асинхронная часть ==

loop Каждые 100ms
    FeedWorker -> PostgreSQL: Есть новые события?
    PostgreSQL --> FeedWorker: event: post.created,\npost_id=100
end

FeedWorker -> Kafka: Публикация события
FeedWorker -> PostgreSQL: UPDATE outbox\nstatus='completed'

FeedWorker -> Kafka: Чтение события
PostgreSQL --> FeedWorker: SELECT последние\nWHERE follower_id=36

PostgreSQL --> FeedWorker: [user_10, user_20, user_30]

loop Для каждого подписчика
    FeedWorker -> Redis: ZADD feed:10 timestamp 100
    FeedWorker -> Redis: ZADD feed:20 timestamp 100
    FeedWorker -> Redis: ZADD feed:30 timestamp 100
end

@enduml
```

**Чтение ленты с курсором и гидратацией**

![sequence2](images/sequence2.png)

```uml
@startuml
title Чтение ленты с курсором и гидратацией

actor "Пользователь" as User
participant "API Gateway" as Gateway
participant "Feed Service" as FeedService
participant "Redis" as Redis
participant "Post Service" as PostService
participant "PostgreSQL" as PostgreSQL

== 1. Получение ID постов из ленты ==

User -> Gateway: GET /feed?limit=20
Gateway -> FeedService: Запрос ленты пользователя
FeedService -> Redis: ZREVRANGEBYSCORE feed:10\n+inf -inf LIMIT 20
Redis --> FeedService: [145, 144, 143, ..., 126]\n(20 post_id)

== 2. Получение данные постов (гидратация) ==

FeedService -> Redis: MGET post:145, post:144, post:143, ...
Redis --> FeedService: Не все посты найдены в кэше

FeedService -> PostService: GET /posts/batch?ids=138,130,129,...
PostService -> PostgreSQL: SELECT * FROM posts\nWHERE id IN (138,130,...)
PostgreSQL --> PostService: Данные постов
PostService --> FeedService: JSON с постами

FeedService -> Redis: MSET post:138={...}, post:130={...}\n(TTL на 1 час)

== 3. Получение профилей авторов ==

FeedService -> Redis: MGET user:36, user:54, user:72, ...
Redis --> FeedService: Профили авторов

== 4. Сбор и отправка ==

FeedService -> FeedService: Объединение постов и авторов
FeedService --> Gateway: JSON: {posts: [...], next_cursor: "timestamp_126"}
Gateway --> User: Лента готова

User -> User: Пользователь смотрит ленту...

User -> Gateway: Нужна следующая партия\nGET /feed?cursor=timestamp_126&limit=20
Gateway -> FeedService: Запрос следующих 20 постов
FeedService -> Redis: ZREVRANGEBYSCORE feed:10\ntimestamp_126 -inf LIMIT 20
Redis --> FeedService: [125, 124, 121, ..., 106]

@enduml
```

**Комментарий → событие → WebSocket-уведомление**

![sequence3](images/sequence3.png)

```uml
@startuml
title Комментарий → событие → WebSocket-уведомление

actor "Пользователь" as User
participant "API Gateway" as Gateway
participant "Comment Service" as CommentService
participant "PostgreSQL" as PostgreSQL
participant "Kafka" as Kafka
participant "Post Service" as PostService
participant "WebSocket Service" as WSService
participant "WebSocket Client" as WSClient

== 1. Пользователь оставил комментарий ==

User -> Gateway: POST /posts/100/comments\n{text: "Super"}
Gateway -> CommentService: Добавить комментарий к посту 100

CommentService -> PostgreSQL: INSERT INTO comments\n(post_id, author_id, text)\nVALUES (100, 800, "Super")
PostgreSQL --> CommentService: ID нового комментария: 1000

== 2. Генерация события через Outbox ==

CommentService -> PostgreSQL: INSERT INTO outbox_events\n(type, payload, created_at)\nVALUES ("CommentCreated",\n{"comment_id": 1000, "post_id": 100, "author_id": 800})

CommentService --> Gateway: 201 Created
Gateway --> User: Комментарий опубликован

== 3. Асинхронная отправка события в Kafka ==

CommentService -> Kafka: Poll outbox table и отправка событий
Kafka -> Kafka: CommentCreatedEvent \n{comment_id: 1000,\npost_id: 100,\nauthor_id: 800}

== 4. Обработка события Post Service ==

Kafka -> PostService: CommentCreatedEvent

PostService -> PostService: Определение получателей уведомления

PostService -> PostgreSQL: SELECT author_id FROM posts \nWHERE id = 100
PostgreSQL --> PostService: author_id = 800 (автор поста)
PostService -> PostgreSQL: SELECT DISTINCT author_id FROM comments \nWHERE post_id = 100 AND author_id != 800
PostgreSQL --> PostService: [131, 589, 33] (участники обсуждения)

== 5. Отправка Websocket уведомлений ==

PostService -> WSService: WebSocket broadcast:\n{type: "new_comment",\npost_id: 100,\ncomment_id: 1000,\nauthor_id: 800,\nrecipients: [800, 131, 589, 33],\nmessage: "New comment"}

== 6. Получение уведомлений ==

WSService -> WSClient: WebSocket message:\n{type: "new_comment",\npost_id: 100,\ncomment_id: 1000,\nauthor_name: "John Smith",\ntext: "Super",\ntimestamp: "2025-12-28T10:00:02Z"}

WSClient -> WSClient: Пользователь видит всплывающее\nуведомление о новом комментарии

@enduml
```

#### Class/Data (логическая модель для реляционной части + примечания для нереляционной)

```mermaid
erDiagram
    users {
        bigint id PK
        varchar username
        varchar email
        varchar password_hash
        varchar display_name
        text avatar_url
        timestamp created_at
        timestamp updated_at
    }
    
    posts {
        bigint id PK
        bigint author_id FK
        text content
        text media_urls
        timestamp created_at
        timestamp updated_at
    }
    
    comments {
        bigint id PK
        bigint post_id FK
        bigint author_id FK
        text text
        timestamp created_at
        timestamp edited_at
    }
    
    subscriptions {
        bigint id PK
        bigint follower_id FK
        bigint followee_id FK
        timestamp created_at
    }
    
    outbox_events {
        bigint id PK
        varchar aggregate_type
        bigint aggregate_id
        varchar event_type
        jsonb payload
        varchar status
        timestamp created_at
        timestamp processed_at
    }
    
    posts ||--o{ users : "author_id"
    subscriptions ||--o{ users : "follower_id" 
    subscriptions ||--o{ users : "followee_id"
    comments ||--o{ users : "author_id"
    comments ||--o{ posts : "post_id"
```
