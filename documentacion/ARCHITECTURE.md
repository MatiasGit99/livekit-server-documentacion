# LiveKit Server - Diagrama de Arquitectura

> Generado desde lectura del codigo fuente. Version v1.9.12

---

## Diagrama de componentes principales

```mermaid
graph TB
    %% ─── ENTRY POINT ───────────────────────────────────────────
    subgraph EP["cmd/server  —  Entrada"]
        MAIN["main.go\nCLI flags, señales OS"]
        WIRE["InitializeServer()\nDI con Google Wire"]
        MAIN --> WIRE
    end

    %% ─── SERVIDOR PRINCIPAL ─────────────────────────────────────
    subgraph CORE["pkg/service  —  Servidor principal"]
        SERVER["LivekitServer\n• Orquesta todos los sub-servicios\n• Levanta HTTP + Prometheus\n• Ciclo de vida (Start / Stop)"]
    end

    WIRE --> SERVER

    %% ─── INFRAESTRUCTURA TRANSVERSAL ────────────────────────────
    subgraph INFRA["Infraestructura"]
        CFG["Config\n(config.yaml / flags)"]
        KEY["KeyProvider\n(auth JWT)"]
        TURN["TURN Server\n(integrado, pion/turn)"]
        PSRPC["PSRPC MessageBus\n(pub/sub inter-nodos)"]
    end

    CFG --> WIRE
    KEY --> SERVER
    TURN --> SERVER

    %% ─── ENRUTAMIENTO ───────────────────────────────────────────
    subgraph ROUTING["pkg/routing  —  Enrutamiento"]
        ROUTER["Router\n(interface)"]
        LR["LocalRouter\n(un solo nodo)"]
        RR["RedisRouter\n(cluster distribuido)"]
        SC["SignalClient\n(señalización entre nodos)"]
        RMC["RoomManagerClient\n(RPC entre nodos)"]
        ROUTER --> LR
        ROUTER --> RR
        ROUTER --> SC
        ROUTER --> RMC
    end

    SERVER --> ROUTER
    PSRPC --> ROUTER

    %% ─── SERVICIOS DE NEGOCIO ───────────────────────────────────
    subgraph SERVICES["pkg/service  —  Servicios"]
        RSVC["RoomService\n(API REST: crear/listar/borrar salas)"]
        RTCSVC["RTCService\n(handshake WebRTC HTTP)"]
        WHIP["WHIPService\n(WHIP ingest WebRTC)"]
        AGENT["AgentService\n(workers de IA / bots)"]
        EGRESS["EgressService\n(grabacion / streaming)"]
        INGRESS["IngressService\n(RTMP, WHIP, HLS ingest)"]
        SIP["SIPService\n(integracion telefonica)"]
    end

    SERVER --> RSVC
    SERVER --> RTCSVC
    SERVER --> WHIP
    SERVER --> AGENT
    SERVER --> EGRESS
    SERVER --> INGRESS
    SERVER --> SIP

    %% ─── GESTION DE SALAS ───────────────────────────────────────
    subgraph ROOMMGMT["pkg/service  —  RoomManager"]
        RMMGR["RoomManager\n• Crea / destruye salas\n• Inicia sesiones de participantes\n• Registra servidores RPC"]
        RALLOC["RoomAllocator\n(selecciona nodo destino)"]
        SIGNAL["SignalServer\n(WebSocket de señalización)"]
        RMMGR --> RALLOC
    end

    SERVER --> RMMGR
    SERVER --> SIGNAL
    ROUTER --> RMMGR
    SIGNAL --> RMMGR

    %% ─── CAPA RTC ───────────────────────────────────────────────
    subgraph RTC["pkg/rtc  —  Sesion WebRTC"]
        ROOM["Room\n• Mapa de participantes\n• Broadcast de datos\n• Eventos de ciclo de vida"]
        PART["Participant\n• PeerConnection WebRTC\n• Publica / suscribe tracks\n• Maneja mensajes de señal"]
        TRANS["Transport\n(pion/webrtc PeerConnection)"]
        ROOM --> PART
        PART --> TRANS
    end

    RMMGR --> ROOM

    %% ─── MOTOR DE MEDIOS (SFU) ───────────────────────────────────
    subgraph SFU["pkg/sfu  —  Motor de medios"]
        RECV["Receiver\n(track entrante del publisher)"]
        BUF["Buffer\n(NACK, reordenamiento RTP)"]
        DT["DownTrack\n(track saliente al subscriber)"]
        FWD["Forwarder\n(decide que paquetes reenviar)"]
        BWE["BWE\n(estimacion de ancho de banda)"]
        PACER["Pacer\n(pacing de paquetes)"]
        LSEL["LayerSelector\n(simulcast / SVC)"]
        CQ["ConnectionQuality\n(monitor de calidad)"]

        RECV --> BUF
        DT --> FWD
        DT --> BWE
        DT --> PACER
        FWD --> LSEL
        BUF --> FWD
        BWE --> LSEL
        CQ --> DT
    end

    TRANS --> RECV
    TRANS --> DT

    %% ─── ALMACENAMIENTO ─────────────────────────────────────────
    subgraph STORAGE["Almacenamiento"]
        STORE["ObjectStore\n(interface)"]
        LST["LocalStore\n(en memoria, un nodo)"]
        RST["RedisStore\n(distribuido)"]
        REDIS[("Redis")]
        STORE --> LST
        STORE --> RST
        RST --> REDIS
        RR --> REDIS
        PSRPC --> REDIS
    end

    RMMGR --> STORE
    RSVC --> STORE

    %% ─── TELEMETRIA ─────────────────────────────────────────────
    subgraph TELE["pkg/telemetry  —  Telemetria"]
        TSVC["TelemetryService\n(interface)"]
        PROM["Prometheus\n(metricas)"]
        HOOK["WebhookNotifier\n(eventos externos)"]
        ANLY["AnalyticsService\n(agrupacion de stats)"]
        TSVC --> PROM
        TSVC --> HOOK
        TSVC --> ANLY
    end

    RMMGR --> TSVC
    ROOM --> TSVC
    PART --> TSVC

    %% ─── ESTILOS ────────────────────────────────────────────────
    classDef entryStyle   fill:#1a1a2e,stroke:#4a9eff,color:#fff
    classDef coreStyle    fill:#16213e,stroke:#4a9eff,color:#fff
    classDef routingStyle fill:#0f3460,stroke:#e94560,color:#fff
    classDef rtcStyle     fill:#533483,stroke:#e94560,color:#fff
    classDef sfuStyle     fill:#2d6a4f,stroke:#52b788,color:#fff
    classDef storeStyle   fill:#3d1a00,stroke:#f4a261,color:#fff
    classDef teleStyle    fill:#1b2838,stroke:#66c0f4,color:#fff
    classDef infraStyle   fill:#2a2a2a,stroke:#aaa,color:#eee

    class MAIN,WIRE entryStyle
    class SERVER,RSVC,RTCSVC,WHIP,AGENT,EGRESS,INGRESS,SIP,RMMGR,RALLOC,SIGNAL coreStyle
    class ROUTER,LR,RR,SC,RMC routingStyle
    class ROOM,PART,TRANS rtcStyle
    class RECV,BUF,DT,FWD,BWE,PACER,LSEL,CQ sfuStyle
    class STORE,LST,RST,REDIS storeStyle
    class TSVC,PROM,HOOK,ANLY teleStyle
    class CFG,KEY,TURN,PSRPC infraStyle
```

---

## Flujos principales

### Arranque del servidor

```mermaid
sequenceDiagram
    participant OS as Sistema Operativo
    participant M as main.go
    participant W as Wire DI
    participant S as LivekitServer
    participant R as Router
    participant Sig as SignalServer

    OS->>M: ejecuta livekit-server --config ...
    M->>W: InitializeServer(config, node)
    W-->>S: instancia con todas las dependencias
    S->>R: RegisterNode() — anuncia nodo
    S->>R: Start() — arranca enrutamiento
    S->>Sig: Start() — abre WebSocket
    S-->>OS: escucha señales (SIGINT/SIGTERM)
```

### Union de un participante a una sala

```mermaid
sequenceDiagram
    participant C as Cliente SDK
    participant Sig as SignalServer
    participant RM as RoomManager
    participant Room as Room (rtc)
    participant P as Participant (rtc)
    participant SFU as SFU DownTrack
    participant T as TelemetryService

    C->>Sig: WebSocket connect + JoinRequest
    Sig->>RM: StartSession(roomName, identity)
    RM->>Room: getOrCreateRoom()
    RM->>P: NewParticipant(params)
    RM->>Room: Join(participant)
    Room->>T: ParticipantJoined()
    P-->>C: JoinResponse (SDP offer)
    C-->>P: SDP answer
    P->>SFU: crea DownTrack por cada track suscrito
    T->>T: ParticipantActive()
```

### Reenvio de medios (publisher → subscribers)

```mermaid
sequenceDiagram
    participant PUB as Publisher
    participant RECV as Receiver (SFU)
    participant BUF as Buffer
    participant FWD as Forwarder
    participant BWE as BWE
    participant DT as DownTrack
    participant SUB as Subscriber

    PUB->>RECV: paquetes RTP
    RECV->>BUF: almacena, detecta perdidas (NACK)
    BUF->>FWD: paquete listo para reenvio
    BWE-->>FWD: ancho de banda disponible
    FWD->>FWD: LayerSelector elige capa (simulcast/SVC)
    FWD->>DT: WriteRTP()
    DT->>DT: Pacer regula timing
    DT->>SUB: paquetes RTP
    SUB-->>DT: RTCP (NACK, PLI, ReceiverReport)
    DT-->>RECV: reenvio de feedback RTCP
```

---

## Modos de despliegue

```mermaid
graph LR
    subgraph SingleNode["Nodo unico"]
        S1[LivekitServer]
        LR1[LocalRouter]
        LS1[LocalStore]
        S1 --> LR1
        S1 --> LS1
    end

    subgraph Cluster["Cluster multi-nodo"]
        S2[LivekitServer A]
        S3[LivekitServer B]
        RR1[RedisRouter]
        RR2[RedisRouter]
        R2[(Redis)]
        S2 --> RR1
        S3 --> RR2
        RR1 --> R2
        RR2 --> R2
    end
```

---

## Capas de la arquitectura

| Capa | Paquetes | Responsabilidad |
|------|----------|----------------|
| **Entrada** | `cmd/server` | CLI, configuracion, arranque |
| **Servicios** | `pkg/service` | Logica de negocio, API, gestion de salas |
| **Enrutamiento** | `pkg/routing` | Mensajeria entre nodos (local o Redis) |
| **RTC** | `pkg/rtc` | Sesiones WebRTC, participantes, salas |
| **SFU** | `pkg/sfu` | Reenvio de medios, BWE, pacing, simulcast |
| **Almacenamiento** | `pkg/service` (stores) | Estado persistido (local o Redis) |
| **Telemetria** | `pkg/telemetry`, `pkg/metric` | Metricas, eventos, webhooks |
| **Config** | `pkg/config` | Configuracion global del servidor |
