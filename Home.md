# Asistente Personal — Documento técnico de arquitectura

Diagramas de secuencia del orquestador multi-agente y esquema relacional de la base de datos, tal como están **implementados hoy** en el repositorio (`mobile/` + `backend/`) — no un diseño aspiracional.

| | |
|---|---|
| Repo | [laurareyma/asistente-personal](https://github.com/laurareyma/asistente-personal) |
| Commit de referencia | `e6fd268` |
| Fecha | 2026-09-21 |

## Páginas

1. **[Arquitectura General](Arquitectura-General)** — resumen del sistema y vista de componentes.
2. **[Diagrama de Secuencia · Chat](Diagrama-de-Secuencia-Chat)** — comando de voz → orquestador multi-agente.
3. **[Diagrama de Secuencia · Webhook](Diagrama-de-Secuencia-Webhook)** — ingesta cero-fricción de transacciones.
4. **[Modelo Relacional](Modelo-Relacional)** — esquema de base de datos (Supabase/Postgres) implementado.
5. **[Seguridad](Seguridad)** — credenciales por componente y conectividad Tailscale.

## Resumen rápido

La app (`mobile/`) habla con un servidor propio (`backend/`) que corre en la laptop de la usuaria, no en la nube. Ese servidor reparte el trabajo entre dos agentes especializados — **Secretary** (tareas, recordatorios, calendario) y **Financial** (transacciones, balance) — coordinados por un orquestador que decide, turno a turno, a cuál invocar según lo que pida el modelo de lenguaje (Ollama, local). El celular y la laptop se conectan por la IP privada de una red de Tailscale, sin túneles públicos ni puertos expuestos a internet.

Todo el acceso a datos pasa por Supabase (Postgres + Auth). Los agentes usan el JWT de la usuaria — Row Level Security sigue aplicando igual que si el cliente llamara a Supabase directo — y solo el webhook de ingesta bancaria usa una service role key, porque el disparador (un Atajo de iOS o una tarea de Tasker) no puede autenticarse contra Supabase Auth.
