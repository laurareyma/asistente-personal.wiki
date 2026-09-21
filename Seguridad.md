# Seguridad — quién puede leer/escribir qué

Tres clientes de Supabase distintos, cada uno con el mínimo privilegio que su flujo necesita (`backend/src/lib/supabase.ts`):

| Componente | Credencial | Alcance |
|---|---|---|
| App móvil | anon key + JWT de la usuaria | Respeta RLS — solo sus propias filas |
| `secretaryAgent` / `financialAgent` | anon key + el mismo JWT, reenviado por la app | Respeta RLS — el orquestador no puede leer datos de otra persona aunque corra fuera de Supabase |
| Webhook `/bank-webhook` | service role key | Bypasa RLS por diseño — no hay JWT porque Shortcuts/Tasker no se autentican contra Supabase Auth; el `user_id` queda fijo por config (`TRANSACTION_USER_ID`) y el acceso se controla con un secreto compartido en su lugar |

## Conectividad

- Celular y laptop se conectan por la **IP privada de un tailnet de Tailscale** (`100.x.x.x`), no por Tailscale Funnel ni ningún otro túnel público — no hay ningún puerto de `backend/` ni de Ollama expuesto a internet.
- Ollama solo escucha en `localhost`: el orquestador lo llama sin salir de la laptop, así que no necesita ninguna capa de autenticación adicional delante.

## Manejo de errores

Los errores de Postgres/Supabase se extraen con una función *duck-typed* (`getErrorMessage`) en vez de `instanceof Error`, para no perder el mensaje real por cruces de módulo entre `@supabase/supabase-js` y el runtime (mismo patrón en `orchestrator.ts` y `routes/webhook.ts`).

Ver también: [Arquitectura General](Arquitectura-General), [Diagrama de Secuencia · Chat](Diagrama-de-Secuencia-Chat), [Diagrama de Secuencia · Webhook](Diagrama-de-Secuencia-Webhook), [Modelo Relacional](Modelo-Relacional).
