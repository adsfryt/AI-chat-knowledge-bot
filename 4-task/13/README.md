# Задание №13. LLD (C4) — диаграммы классов

**Автор:** Ваджипов Эмир · ветка `emir` · папка `4-task/13/`
**ТЗ:** LLD — одно или несколько представлений кода до написания. **Задание 13:** статическое представление системы — диаграммы классов одного контейнера, с применёнными принципами.
**Контейнер:** API-сервис (C2 №3). **Основа:** `backend/app/`.

## Диаграмма 1. Сущности и DTO

`models` — ORM, `schemas` — контракты API. Связи: Tenant 1—0..* User/Document/Conversation; Document 1—0..* Chunk/Job; Conversation 1—0..* Message.

![1. Домен и DTO](diagrams/api-domain.png)

Исходник: [`diagrams/api-domain.mmd`](diagrams/api-domain.mmd)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'fontSize': '14px', 'lineColor': '#64748b'}}}%%
classDiagram
    direction TB

    class Legend {
        <<legend>>
        + 🔵 сущность — models
        + 🟢 DTO — schemas
    }


    class Tenant {
        +id: UUID
        +slug: str
        +name: str
        +created_at: datetime
    }

    class User {
        +id: UUID
        +tenant_id: UUID
        +email: str?
        +hashed_password: str
        +role: str
        +is_active: bool
        +created_at: datetime
    }

    class Document {
        +id: UUID
        +tenant_id: UUID
        +filename: str
        +mime: str
        +size_bytes: int
        +storage_path: str
        +language: str
        +status: str
        +error: str?
        +created_by: UUID?
        +created_at: datetime
    }

    class Chunk {
        +id: UUID
        +tenant_id: UUID
        +document_id: UUID
        +idx: int
        +content: str
        +tokens: int
        +qdrant_point_id: UUID
        +created_at: datetime
    }

    class Job {
        +id: UUID
        +tenant_id: UUID
        +document_id: UUID
        +status: str
        +progress: int
        +error: str?
        +created_at: datetime
        +updated_at: datetime
    }

    class Conversation {
        +id: UUID
        +tenant_id: UUID
        +user_id: UUID?
        +title: str
        +created_at: datetime
    }

    class Message {
        +id: UUID
        +conversation_id: UUID
        +role: str
        +content: str
        +sources: list
        +created_at: datetime
    }

    class LoginIn {
        +email: str
        +password: str
    }

    class TokenOut {
        +access_token: str
        +token_type: str
    }

    class DocumentOut {
        +id: UUID
        +filename: str
        +mime: str
        +size_bytes: int
        +status: str
        +error: str?
        +created_at: datetime
    }

    class JobOut {
        +id: UUID
        +document_id: UUID
        +status: str
        +progress: int
        +error: str?
    }

    class ChatIn {
        +message: str
        +conversation_id: UUID?
        +lang: str
    }

    class SourceOut {
        +document_id: UUID
        +filename: str
        +chunk_idx: int
        +score: float
    }

    Tenant "1" -- "0..*" User : содержит
    Tenant "1" -- "0..*" Document : владеет
    Tenant "1" -- "0..*" Conversation : владеет
    User "1" -- "0..*" Document : загрузил
    User "1" -- "0..*" Conversation : создал
    Document "1" -- "0..*" Chunk : разбит на
    Document "1" -- "0..*" Job : обрабатывается
    Conversation "1" -- "0..*" Message : содержит

    LoginIn ..> TokenOut : результат login()
    Document ..> DocumentOut : сериализация
    Job ..> JobOut : сериализация
    ChatIn ..> SourceOut : источники ответа

    style Tenant fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style User fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Document fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Chunk fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Job fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Conversation fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Message fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style LoginIn fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style TokenOut fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style DocumentOut fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style JobOut fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style ChatIn fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style SourceOut fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style Legend fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

## Диаграмма 2. Ядро: конфигурация и протоколы

`Settings` — единая точка конфигурации. Провайдеры и хранилище зависят от протоколов, реализации — от фабрик по env.

![2. Ядро и протоколы](diagrams/api-core.png)

Исходник: [`diagrams/api-core.mmd`](diagrams/api-core.mmd)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'fontSize': '14px', 'lineColor': '#64748b'}}}%%
classDiagram
    direction TB

    class Settings {
        +DATABASE_URL: str
        +REDIS_URL: str
        +QDRANT_URL: str
        +QDRANT_COLLECTION: str
        +STORAGE_BACKEND: str
        +STORAGE_DIR: str
        +S3_ENDPOINT: str?
        +S3_BUCKET: str
        +LLM_MODEL: str
        +EMBED_MODEL: str
        +JWT_SECRET: str
        +RATE_LIMIT_CHAT: str
        +MAX_UPLOAD_MB: int
        +get_settings()$ Settings
    }

    class AuthCtx {
        +user_id: str
        +tenant_id: str
        +role: str
    }

    class Base {
        <<SQLAlchemy>>
    }

    class Tenant
    class User
    class Document
    class Chunk
    class Job
    class Conversation
    class Message

    class LLMProvider {
        <<protocol>>
        +name: str
        +stream_chat(system: str, user: str, model: str) AsyncIterator~str~
    }

    class EmbeddingProvider {
        <<protocol>>
        +name: str
        +dim: int
        +embed(text: str) list~float~
        +embed_batch(texts) list~list~float~~
    }

    class OpenAIEmbeddings {
        +embed(text: str) list~float~
        +embed_batch(texts) list~list~float~~
    }

    class OpenAILLM {
        +stream_chat(system: str, user: str, model: str) AsyncIterator~str~
    }

    class StorageProvider {
        <<protocol>>
        +name: str
        +save(data: bytes, tenant_id: str, filename: str, doc_id: str) str
        +read_to_temp(storage_path: str) Path
    }

    class LocalStorage {
        +base: Path
        +save(data, tenant_id, filename, doc_id) str
        +read_to_temp(storage_path) Path
    }

    class S3Storage {
        +bucket: str
        +save(data, tenant_id, filename, doc_id) str
        +read_to_temp(storage_path) Path
    }

    Settings ..> Base : DATABASE_URL
    Base <|-- Tenant
    Base <|-- User
    Base <|-- Document
    Base <|-- Chunk
    Base <|-- Job
    Base <|-- Conversation
    Base <|-- Message

    LLMProvider <|.. OpenAILLM : реализует
    EmbeddingProvider <|.. OpenAIEmbeddings : реализует
    StorageProvider <|.. LocalStorage : реализует
    StorageProvider <|.. S3Storage : реализует

    AuthCtx "1" -- "0..*" Tenant : принадлежит

    Settings ..> LocalStorage : STORAGE_DIR
    Settings ..> S3Storage : S3_*
    Settings ..> OpenAILLM : LLM_MODEL
    Settings ..> OpenAIEmbeddings : EMBED_MODEL

    style Settings fill:#FFE4E6,stroke:#E11D48,stroke-width:2px,color:#0F172A
    style AuthCtx fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    style Base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    style Tenant fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style User fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Document fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Chunk fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Job fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Conversation fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Message fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style LLMProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style EmbeddingProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style StorageProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style OpenAIEmbeddings fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    style OpenAILLM fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    style LocalStorage fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    style S3Storage fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    style Legend fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

## Диаграмма 3. Обработка и RAG

`ChunkItem` (нарезка) → `Chunk` (БД + вектор); поиск возвращает `Hit` → контекст для `LLMProvider`.

![3. Обработка и RAG](diagrams/api-ingest-rag.png)

Исходник: [`diagrams/api-ingest-rag.mmd`](diagrams/api-ingest-rag.mmd)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'fontSize': '14px', 'lineColor': '#64748b'}}}%%
classDiagram
    direction TB

    class Legend {
        <<legend>>
        + 🔵 сущность — models
        + 🟣 протокол — интерфейс
        + 🟠 обработка — ChunkItem, Hit
    }


    class ChunkItem {
        +idx: int
        +content: str
        +tokens: int
        +chunk_text(text: str) list~ChunkItem~
    }

    class Hit {
        +document_id: str
        +filename: str
        +chunk_idx: int
        +score: float
        +content: str
    }

    class LLMProvider {
        <<protocol>>
        +stream_chat(system: str, user: str, model: str) AsyncIterator~str~
    }

    class EmbeddingProvider {
        <<protocol>>
        +embed(text: str) list~float~
        +embed_batch(texts) list~list~float~~
    }

    class StorageProvider {
        <<protocol>>
        +save(data, tenant_id, filename, doc_id) str
        +read_to_temp(storage_path) Path
    }

    class Document {
        +id: UUID
        +storage_path: str
        +status: str
        +mime: str
    }

    class Chunk {
        +id: UUID
        +document_id: UUID
        +content: str
        +qdrant_point_id: UUID
    }

    ChunkItem "1" -- "0..*" Chunk : материализуется
    ChunkItem "1" -- "0..*" Hit : источник попадания

    Document ..> StorageProvider : читает файл
    Document ..> ChunkItem : результат обработки

    LLMProvider ..> Hit : контекст ответа
    EmbeddingProvider ..> Hit : вектор запроса

    style ChunkItem fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    style Hit fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    style LLMProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style EmbeddingProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style StorageProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style Document fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Chunk fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Legend fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

## Диаграмма 4. Роутеры и зависимости

Функции-обработчики FastAPI показаны зависимостями: `AuthCtx` → сущности; `ChatIn` → `EmbeddingProvider`/`LLMProvider`; загрузка → `StorageProvider` + `Document`/`Job`.

![4. Роутеры](diagrams/api-routers.png)

Исходник: [`diagrams/api-routers.mmd`](diagrams/api-routers.mmd)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Segoe UI, Arial, sans-serif', 'fontSize': '14px', 'lineColor': '#64748b'}}}%%
classDiagram
    direction TB

    class Legend {
        <<legend>>
        + 🔵 сущность — models
        + 🟢 DTO — schemas
        + 🟣 протокол — интерфейс
        + ⚪ вспомогательные
    }


    class AuthCtx {
        +user_id: str
        +tenant_id: str
        +role: str
    }

    class Document {
        +id: UUID
        +status: str
        +storage_path: str
    }

    class Job {
        +id: UUID
        +document_id: UUID
        +status: str
        +progress: int
    }

    class Conversation {
        +id: UUID
        +title: str
    }

    class Message {
        +id: UUID
        +conversation_id: UUID
        +role: str
        +sources: list
    }

    class ChatIn {
        +message: str
        +conversation_id: UUID?
    }

    class StorageProvider {
        <<protocol>>
        +save(data, tenant_id, filename, doc_id) str
    }

    class EmbeddingProvider {
        <<protocol>>
        +embed(text: str) list~float~
    }

    class LLMProvider {
        <<protocol>>
        +stream_chat(system, user, model) AsyncIterator~str~
    }

    AuthCtx "1" -- "0..*" Document : авторизует загрузку
    AuthCtx "1" -- "0..*" Conversation : владеет диалогом
    Document "1" -- "0..*" Job : создаёт при загрузке
    Conversation "1" -- "0..*" Message : содержит

    ChatIn ..> EmbeddingProvider : эмбеддинг вопроса
    ChatIn ..> LLMProvider : генерация ответа
    Document ..> StorageProvider : сохраняет файл

    style AuthCtx fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    style Document fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Job fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Conversation fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style Message fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#0F172A
    style ChatIn fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#0F172A
    style StorageProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style EmbeddingProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style LLMProvider fill:#F3E8FF,stroke:#9333EA,stroke-width:2px,color:#0F172A
    style Legend fill:#F8FAFC,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

## Классы по пакетам

| Пакет | Классы |
|---|---|
| `app.models` | Tenant, User, Document, Chunk, Job, Conversation, Message |
| `app.schemas` | LoginIn, TokenOut, DocumentOut, JobOut, ChatIn, SourceOut |
| `app.core` | Settings, AuthCtx |
| `app.rag.providers` | LLMProvider, EmbeddingProvider (протоколы); OpenAILLM, OpenAIEmbeddings |
| `app.services.storage` | StorageProvider (протокол); LocalStorage, S3Storage |
| `app.ingest` | ChunkItem |
| `app.rag` | Hit |

## Принципы и свойства

| Принцип / свойство | Применение |
|---|---|
| DIP | Зависимости от протоколов; вендор меняется env-переменной |
| SRP | `Settings` — конфигурация; `chunk_text` — нарезка; `search` — поиск; роутеры — HTTP |
| OCP | Новый провайдер = новая реализация протокола, потребители не меняются |
| DTO | `schemas` отделены от ORM: наружу не уходят `storage_path`, `tenant_id`, `hashed_password` |
| Слабое сцепление | Роутеры знают только протоколы и DTO, а не реализации OpenAI/S3 |
| Высокая связность | Внутри пакета — одна зона ответственности (нарезка, поиск, хранилище) |
| Изоляция тенантов | `tenant_id` обязателен во всех сущностях |

## Трассируемость

| Диаграмма | Пакеты кода |
|---|---|
| 1 | `models`, `schemas` |
| 2 | `core.config`, `rag.providers`, `services.storage`, `models.Base` |
| 3 | `ingest.chunker`, `rag.retriever`, протоколы |
| 4 | `api.v1`, `core.deps` |

## Нотация и цвета

| Цвет | Тип | Цвет | Тип |
|---|---|---|---|
| 🔵 синий | сущности (`models`) | 🟣 фиолет | протоколы (интерфейсы) |
| 🟢 зелёный | DTO (`schemas`) | 🟠 янтарь | реализации, обработка |
| 🔴 розовый | конфигурация (`Settings`) | ⚪ серый | вспомогательные |

Та же легенда — блоком `Legend` в левом верхнем углу диаграмм 1, 3, 4; на диаграмме 2 (самая широкая) легенда только здесь, чтобы не ломать компоновку.

`<<protocol>>` — интерфейс; `<|..` — реализация; `--` с кратностями — ассоциация; `..>` — зависимость; `~T~` — тип-параметр. Отрисовки — `diagrams/*.png`.
