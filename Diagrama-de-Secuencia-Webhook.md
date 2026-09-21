# Diagrama de secuencia — Ingesta cero-fricción de transacciones (webhook)

Cubre el segundo flujo asíncrono del sistema: una transacción bancaria disparada manualmente desde un Atajo de iOS o una tarea de Tasker, sin abrir la app.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuaria
    participant SC as Atajo iOS / Tasker Android
    participant HTTPW as Backend: POST /bank-webhook
    participant DB as Supabase (Postgres + RLS)
    participant App as App (Finanzas)

    U->>SC: Ejecuta el atajo (confirma monto, tipo y categoria)
    SC->>HTTPW: POST /bank-webhook, Authorization Bearer WEBHOOK_SECRET (IP privada Tailscale)
    HTTPW->>HTTPW: valida el secreto compartido

    alt secreto invalido
        HTTPW-->>SC: 401 No autorizado
    else amount/type/category invalidos
        HTTPW-->>SC: 400 con el campo que fallo
    else datos validos
        HTTPW->>DB: insert transactions (service role, source: auto_ingest, raw_payload)
        DB-->>HTTPW: transaccion creada
        HTTPW-->>SC: 201 Created
    end

    U->>App: Abre Finanzas mas tarde
    App->>DB: select transactions (JWT de la usuaria, RLS)
    DB-->>App: incluye la transaccion, marcada "via atajo"
    App-->>U: balance y dashboard actualizados
```

*Figura 3. El webhook usa la service role key (no el JWT de la usuaria) porque Shortcuts/Tasker no pueden autenticarse contra Supabase Auth — por eso valida un secreto compartido en su lugar y fija el `user_id` por configuración (`TRANSACTION_USER_ID`).*

Ver también: [Arquitectura General](Arquitectura-General), [Seguridad](Seguridad).
