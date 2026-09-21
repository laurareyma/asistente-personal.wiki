# Esquema relacional implementado

Tablas reales de Supabase que la app usa hoy, con sus llaves foráneas — tomado directamente de `schema.sql`, no reconstruido de memoria.

```mermaid
erDiagram
    AUTH_USERS ||--o{ REMINDERS : user_id
    AUTH_USERS ||--o{ SPRINTS : user_id
    AUTH_USERS ||--o{ EVENTS : user_id
    AUTH_USERS ||--o{ TRANSACTIONS : user_id
    AUTH_USERS ||--o{ CREDIT_CARDS : user_id
    AUTH_USERS ||--o{ SAVINGS_GOALS : user_id
    AUTH_USERS ||--o{ CHAT_MESSAGES : user_id
    SPRINTS ||--o{ REMINDERS : sprint_id
    CREDIT_CARDS ||--o{ TRANSACTIONS : credit_card_id
    SAVINGS_GOALS ||--o{ SAVINGS_CONTRIBUTIONS : goal_id
    TRANSACTIONS ||--o{ SAVINGS_CONTRIBUTIONS : transaction_id

    AUTH_USERS {
        uuid id PK
    }

    REMINDERS {
        uuid id PK
        uuid user_id FK
        text title
        text description
        date due_date
        text priority
        text energy
        text status
        boolean completed
        boolean is_inbox
        int reminder_minutes_before
        text repeat
        integer_array repeat_days
        jsonb subtasks
        text task_type
        text subject
        text academic_kind
        uuid sprint_id FK
        int story_points
        text source
        timestamptz created_at
        timestamptz updated_at
    }

    SPRINTS {
        uuid id PK
        uuid user_id FK
        text name
        date start_date
        date end_date
        timestamptz created_at
    }

    EVENTS {
        uuid id PK
        uuid user_id FK
        text title
        timestamptz start_time
        timestamptz end_time
        text source
        text google_event_id
        timestamptz created_at
    }

    TRANSACTIONS {
        uuid id PK
        uuid user_id FK
        numeric amount
        text type
        text category
        text note
        date date
        text currency
        text merchant
        text account_type
        text source
        numeric ingest_confidence
        jsonb raw_payload
        uuid credit_card_id FK
        timestamptz created_at
    }

    CREDIT_CARDS {
        uuid id PK
        uuid user_id FK
        text name
        text bank
        text last4
        numeric credit_limit
        int closing_day
        int due_day
        timestamptz created_at
    }

    SAVINGS_GOALS {
        uuid id PK
        uuid user_id FK
        text name
        numeric target_amount
        numeric current_amount
        date target_date
        timestamptz created_at
    }

    SAVINGS_CONTRIBUTIONS {
        uuid id PK
        uuid goal_id FK
        uuid transaction_id FK
        numeric amount
        timestamptz occurred_at
        timestamptz created_at
    }

    CHAT_MESSAGES {
        uuid id PK
        uuid user_id FK
        text role
        text content
        jsonb metadata
        timestamptz created_at
    }
```

*Figura 4. `AUTH_USERS` es `auth.users`, administrada por Supabase Auth (no vive en `public`, se referencia desde cada tabla vía `user_id`).*

## Notas

- **RLS**: las 9 tablas de arriba tienen Row Level Security activo con policy `auth.uid() = user_id` — excepto `savings_contributions`, que no tiene `user_id` propio y se protege vía el `goal_id` de su `savings_goals` padre.
- **Vista**: `monthly_balance` no aparece arriba porque es una vista (`security_invoker = true`), no una tabla: agrupa `transactions` por usuario y mes.
- **Sin usar**: `tasks` (reemplazada por `reminders` a mitad de proyecto) y `email_priority_senders` (resto de un bot de Telegram anterior, sin módulo de email en esta app) existen en la base pero se excluyeron del diagrama por no tener relación activa con el sistema actual.

Ver también: [Arquitectura General](Arquitectura-General), [Seguridad](Seguridad).
