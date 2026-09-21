# Diagrama de secuencia — Comando de voz → orquestador multi-agente

Cubre el caso de uso completo: la usuaria habla, la app transcribe en el dispositivo, el orquestador decide qué agente(s) invocar (hasta 5 pasos de function calling por turno, ver `backend/src/orchestrator.ts`), y la respuesta vuelve como texto en streaming + tarjeta estructurada + voz.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuaria
    participant App as App (ChatScreen)
    participant STT as STT en el dispositivo
    participant WS as Backend: WebSocket /chat
    participant Orq as orchestrator.ts
    participant LLM as Ollama (llama3.2, stream)
    participant Sec as secretaryAgent
    participant Fin as financialAgent
    participant DB as Supabase (Postgres + RLS)
    participant TTS as TTS en el dispositivo

    U->>App: Toca el microfono y habla
    App->>STT: Captura audio (nunca sale del dispositivo)
    STT-->>App: Texto transcrito
    App->>WS: connect ?token=JWT + send {message}
    WS->>WS: client.auth.getUser(token)
    WS->>Orq: runOrchestrator(mensaje, client, userId)
    Orq->>LLM: POST /api/chat (stream:true, tools = Secretary + Financial)

    loop hasta 5 pasos de function calling
        LLM-->>Orq: tokens de texto
        Orq-->>App: evento {type: "delta", text}
        opt el modelo pide una herramienta
            alt herramienta de Secretary: create_task, list_tasks, create_event, list_events
                Orq->>Sec: execute(tool, args, client, userId)
                Sec->>DB: INSERT / SELECT reminders o events
                DB-->>Sec: filas (solo de la usuaria, RLS)
                Sec-->>Orq: resultado (agentId: secretary)
            else herramienta de Financial: create_transaction, get_monthly_balance
                Orq->>Fin: execute(tool, args, client, userId)
                Fin->>DB: INSERT / SELECT transactions o monthly_balance
                DB-->>Fin: filas (solo de la usuaria, RLS)
                Fin-->>Orq: resultado (agentId: financial)
            end
            Orq->>LLM: resultado de la herramienta (role: tool)
        end
    end

    Orq-->>WS: evento {type: "done", metadata: {agentsInvoked, toolCalls}}
    WS-->>App: evento done
    App->>DB: insert chat_messages (mensaje usuaria + respuesta asistente)
    App->>TTS: speak(texto) si autoSpeak esta activo o se toca el icono
    App-->>U: texto final + tarjeta estructurada + badge de agente(s) + voz
```

*Figura 2. `agentsInvoked` puede traer `secretary`, `financial` o ambos en la misma respuesta — es la evidencia que la UI usa para mostrar el badge de enrutamiento. Con un modelo local chico, una pregunta compuesta a veces solo dispara un agente en vez de los dos; es una limitación del modelo, no del orquestador (cada agente probado por separado responde bien).*

Ver también: [Arquitectura General](Arquitectura-General), [Modelo Relacional](Modelo-Relacional), [Seguridad](Seguridad).
