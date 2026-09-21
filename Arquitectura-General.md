# Arquitectura general

## Componentes y quién habla con quién

```mermaid
graph LR
    UI["App movil<br/>mobile/"]
    WS["WebSocket /chat"]
    HTTPW["POST /bank-webhook"]
    ORQ["orchestrator.ts"]
    SEC["secretaryAgent"]
    FIN["financialAgent"]
    OLL[("Ollama<br/>llama3.2, localhost")]
    DB[("Supabase<br/>Postgres + Auth + RLS")]
    SHORT["Atajo iOS / Tasker Android"]

    UI -->|Tailscale IP privada| WS
    SHORT -->|Tailscale IP privada| HTTPW
    WS --> ORQ
    ORQ --> SEC
    ORQ --> FIN
    ORQ --> OLL
    SEC --> DB
    FIN --> DB
    HTTPW --> DB
    UI -->|Supabase JS: Auth + tablas| DB
```

*Figura 1. `backend/` es el único componente que llama a Ollama; la app nunca lo hace directo. Nada de esto cruza a internet público — la única frontera de red es la malla de Tailscale entre los dos dispositivos de la usuaria.*

## Estructura del repositorio

```
asistente-personal/
├── mobile/     # App Expo (React Native + react-native-web): web + iOS + Android
├── backend/    # Orquestador local (Node/TypeScript + Express + ws): agentes Secretary/Financial + webhook
├── supabase/   # Edge Functions históricas (obsoletas) + config del CLI de Supabase
└── schema.sql  # Esquema Postgres, compartido por mobile/ y backend/ vía Supabase
```

## Por qué un backend local (y no Supabase Edge Functions)

La versión anterior corría el chat como una Edge Function de Supabase (en la nube) y exponía Ollama a internet con Tailscale Funnel (un túnel público) para que esa nube pudiera llamarlo. Eso no calzaba con dos requisitos: un servidor propio corriendo en la laptop, y conectividad por la IP privada de Tailscale sin túneles expuestos.

`backend/` resuelve ambos: es un servidor Express/WebSocket que corre en la misma laptop que Ollama (se llaman por `localhost`, sin red pública de por medio), y el celular lo alcanza por la IP privada del tailnet (`100.x.x.x`). Tailscale Funnel quedó apagado.

Ver también: [Diagrama de Secuencia · Chat](Diagrama-de-Secuencia-Chat), [Diagrama de Secuencia · Webhook](Diagrama-de-Secuencia-Webhook), [Modelo Relacional](Modelo-Relacional), [Seguridad](Seguridad).
