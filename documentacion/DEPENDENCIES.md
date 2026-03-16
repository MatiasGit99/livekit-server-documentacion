# Dependencias entre Módulos Internos

> Extraído de los `import` de todos los archivos `.go` (excluye `_test.go` y `fakes`).
> Módulo raíz: `github.com/livekit/livekit-server`

---

## Diagrama 1 — Vista de alto nivel

Los sub-paquetes de `pkg/sfu` y `pkg/rtc` están colapsados; se detallan en los Diagramas 2 y 3.

```mermaid
graph TD
    CMD["cmd/server\n── entrada CLI ──"]

    subgraph SVC_GRP["  pkg/service  "]
        SERVICE["service\nLivekitServer · RoomManager\nRTCService · WHIPService\nEgress · Ingress · SIP · Agent"]
    end

    subgraph ROUTING_GRP["  pkg/routing  "]
        ROUTING["routing\nLocalRouter / RedisRouter"]
        SEL["routing/selector\nselección de nodo destino"]
        ROUTING --> SEL
    end

    subgraph RTC_GRP["  pkg/rtc  "]
        RTC["rtc\nRoom · Participant\ntracks de medios"]
        RTC_TYPES["rtc/types\ninterfaces del dominio RTC\n(hub de dependencias)"]
        RTC --> RTC_TYPES
    end

    SFU["pkg/sfu\nmotor de medios\n▶ ver Diagrama 3"]

    subgraph INFRA["  infraestructura transversal  "]
        CONFIG["config\nagrupa structs de config global"]
        TELEMETRY["telemetry + prometheus\nmétricas · eventos · webhooks"]
        METRIC["metric\ncolector interno"]
        AGENT["agent\ncliente de agentes IA"]
        CLICFG["clientconfiguration\nconfig entregada al SDK"]
        UTILS["utils"]
        VERSION["version"]
    end

    %% ── cmd/server ───────────────────────────────────────────
    CMD --> SERVICE
    CMD --> CONFIG
    CMD --> ROUTING
    CMD --> TELEMETRY
    CMD --> VERSION

    %% ── service ──────────────────────────────────────────────
    SERVICE --> CONFIG
    SERVICE --> ROUTING
    SERVICE --> RTC
    SERVICE --> RTC_TYPES
    SERVICE --> SFU
    SERVICE --> TELEMETRY
    SERVICE --> AGENT
    SERVICE --> CLICFG
    SERVICE --> UTILS
    SERVICE --> VERSION

    %% ── config (importa structs de sfu para agregarlos) ──────
    CONFIG --> AGENT
    CONFIG --> METRIC
    CONFIG -. "embeds sfu config structs" .-> SFU

    %% ── routing ──────────────────────────────────────────────
    ROUTING --> CONFIG
    ROUTING --> TELEMETRY
    ROUTING --> UTILS
    SEL --> CONFIG

    %% ── rtc ──────────────────────────────────────────────────
    RTC --> CONFIG
    RTC --> ROUTING
    RTC --> SFU
    RTC --> TELEMETRY
    RTC --> AGENT
    RTC --> METRIC
    RTC --> UTILS
    RTC_TYPES --> ROUTING
    RTC_TYPES --> SFU
    RTC_TYPES --> TELEMETRY

    %% ── sfu → telemetry (solo prometheus, no telemetry core) ─
    SFU -. "solo /prometheus" .-> TELEMETRY

    %% ── telemetry ────────────────────────────────────────────
    TELEMETRY --> CONFIG
    TELEMETRY --> ROUTING
    TELEMETRY --> UTILS

    %% ── hojas ────────────────────────────────────────────────
    AGENT --> UTILS
    CLICFG --> UTILS

    classDef entry   fill:#1a1a2e,stroke:#4a9eff,color:#fff,font-weight:bold
    classDef svc     fill:#16213e,stroke:#4a9eff,color:#fff
    classDef routing fill:#0f3460,stroke:#e94560,color:#fff
    classDef rtc     fill:#533483,stroke:#c77dff,color:#fff
    classDef sfu     fill:#1b4332,stroke:#52b788,color:#fff
    classDef infra   fill:#2a2a2a,stroke:#888,color:#ddd

    class CMD entry
    class SERVICE svc
    class ROUTING,SEL routing
    class RTC,RTC_TYPES rtc
    class SFU sfu
    class CONFIG,TELEMETRY,METRIC,AGENT,CLICFG,UTILS,VERSION infra
```

> **Hallazgo notable:** `pkg/config` importa sub-paquetes de `pkg/sfu` (`bwe`, `pacer`, `streamallocator`, etc.) únicamente para agregar sus structs de configuración. Esto rompe la intuición de que config es una hoja sin dependencias hacia arriba — es un patrón Go habitual donde cada sub-paquete define su propio `Config` y el paquete raíz los ensambla.

---

## Diagrama 2 — Internos de `pkg/rtc`

Muestra cómo los sub-paquetes de `rtc` se relacionan entre sí y con el resto del sistema.

```mermaid
graph TD
    subgraph RTCCore["  pkg/rtc — núcleo  "]
        ROOM["rtc\n(Room · Participant\n· MediaTrack · DataTrack)"]
    end

    subgraph RTCSub["  sub-paquetes de pkg/rtc  "]
        TYPES["rtc/types\ninterfaces + tipos compartidos\n(Participant, Track, Room...)"]
        DATATRACK["rtc/datatrack\npaquetes de datos WebRTC"]
        DYNACAST["rtc/dynacast\ngestión dinámica de capas\npor demanda de suscriptores"]
        SIGNALLING["rtc/signalling\nmanejo de mensajes de señal\n(SDP, ICE, control)"]
        SUPERVISOR["rtc/supervisor\nsupervisión del estado\nde la sesión RTC"]
        TRANSPORT["rtc/transport\nPeerConnection WebRTC\n(pion/webrtc wrapper)"]
    end

    subgraph ExtRTC["  dependencias externas de pkg/rtc  "]
        EXT_ROUTING["pkg/routing\n(MessageSink / Router)"]
        EXT_SFU["pkg/sfu\n(Receiver · DownTrack\n· Forwarder · BWE)"]
        EXT_TELEMETRY["pkg/telemetry"]
        EXT_CONFIG["pkg/config"]
        EXT_AGENT["pkg/agent"]
        EXT_METRIC["pkg/metric"]
        EXT_UTILS["pkg/utils"]
        EXT_SFUALLOC["pkg/sfu/streamallocator"]
    end

    %% ── núcleo → sub-paquetes ────────────────────────────────
    ROOM --> TYPES
    ROOM --> DATATRACK
    ROOM --> DYNACAST
    ROOM --> SIGNALLING
    ROOM --> SUPERVISOR
    ROOM --> TRANSPORT

    %% ── relaciones entre sub-paquetes ────────────────────────
    TYPES --> DATATRACK
    DYNACAST --> TYPES
    SIGNALLING --> TYPES
    SUPERVISOR --> TYPES
    TRANSPORT --> TYPES

    %% ── sub-paquetes → exterior ──────────────────────────────
    ROOM --> EXT_CONFIG
    ROOM --> EXT_ROUTING
    ROOM --> EXT_SFU
    ROOM --> EXT_TELEMETRY
    ROOM --> EXT_AGENT
    ROOM --> EXT_METRIC
    ROOM --> EXT_UTILS

    TYPES --> EXT_ROUTING
    TYPES --> EXT_SFU
    TYPES --> EXT_TELEMETRY

    SIGNALLING --> EXT_ROUTING
    DYNACAST --> EXT_UTILS
    TRANSPORT --> EXT_SFUALLOC

    classDef core  fill:#533483,stroke:#c77dff,color:#fff,font-weight:bold
    classDef sub   fill:#3d1f6e,stroke:#c77dff,color:#eee
    classDef ext   fill:#2a2a2a,stroke:#777,color:#ccc

    class ROOM core
    class TYPES,DATATRACK,DYNACAST,SIGNALLING,SUPERVISOR,TRANSPORT sub
    class EXT_ROUTING,EXT_SFU,EXT_TELEMETRY,EXT_CONFIG,EXT_AGENT,EXT_METRIC,EXT_UTILS,EXT_SFUALLOC ext
```

---

## Diagrama 3 — Internos de `pkg/sfu`

El motor de medios tiene la mayor granularidad de sub-paquetes. Todos son hojas hacia el exterior (no importan `pkg/service` ni `pkg/rtc`).

```mermaid
graph TD
    subgraph SFUCore["  pkg/sfu — núcleo  "]
        SFU["sfu\nDownTrack · Receiver · Forwarder\nForwardStats · MediaTrackSender"]
    end

    subgraph SFUAlloc["  asignación de streams  "]
        ALLOC["streamallocator\ndecide qué streams\nentregan a cada subscriber"]
        TRACKER["streamtracker\ndetecta capas activas\ndel publisher"]
    end

    subgraph SFUVideo["  selección de video  "]
        VLS["videolayerselector\nelige capa simulcast/SVC"]
        TLSEL["videolayerselector\n/temporallayerselector\nelige capa temporal"]
        VLS --> TLSEL
    end

    subgraph SFUCodec["  procesamiento de codec  "]
        CODEC["codecmunger\nmanipula headers RTP\n(VP8/VP9/H264/AV1)"]
        RTPEXT["rtpextension/*\n(abscapturetime\ndependencydescriptor\nplayoutdelay)"]
    end

    subgraph SFUBWE["  control de congestion  "]
        BWE["bwe\ninterface BandwidthEstimator"]
        RBWE["bwe/remotebwe\nTWCC receiver-side BWE"]
        SBWE["bwe/sendsidebwe\nTWCC sender-side BWE"]
        CCUTILS["ccutils\nutilidades de congestion\n(Parabolic, trend, etc.)"]
        RBWE --> BWE
        SBWE --> BWE
        RBWE --> CCUTILS
        SBWE --> CCUTILS
        BWE --> CCUTILS
    end

    subgraph SFUTransport["  transporte RTP  "]
        PACER["pacer\nregula timing de envío\nde paquetes RTP"]
        INTERCEPT["interceptor\nNACK · TWCC · RTP hooks"]
        BUFFER["buffer\nbuffer de paquetes RTP\nNACK · reordenamiento"]
        DCHANNEL["datachannel\ndata channels WebRTC"]
    end

    subgraph SFUStats["  estadísticas y calidad  "]
        RTPSTATS["rtpstats\nNACK · jitter · RTT\npacket loss stats"]
        CQ["connectionquality\nmonitor de calidad\nde conexión"]
        AUDIO["audio\nprocesamiento de audio\n(nivel, VAD)"]
    end

    subgraph SFUUtils["  utilidades internas  "]
        SFUUTILS["sfu/utils\nutilidades internas SFU"]
    end

    subgraph ExtSFU["  dependencias externas  "]
        EXT_PROM["pkg/telemetry/prometheus\n(único punto de contacto\ncon telemetría)"]
        EXT_UTILS["pkg/utils"]
    end

    %% ── núcleo SFU ────────────────────────────────────────────
    SFU --> BUFFER
    SFU --> BWE
    SFU --> CCUTILS
    SFU --> CODEC
    SFU --> CQ
    SFU --> PACER
    SFU --> RTPSTATS
    SFU --> TRACKER
    SFU --> SFUUTILS
    SFU --> VLS
    SFU --> AUDIO
    SFU --> RTPEXT
    SFU --> EXT_PROM

    %% ── streamallocator ───────────────────────────────────────
    ALLOC --> SFU
    ALLOC --> BUFFER
    ALLOC --> BWE
    ALLOC --> CCUTILS
    ALLOC --> PACER
    ALLOC --> EXT_UTILS

    %% ── streamtracker ─────────────────────────────────────────
    TRACKER --> BUFFER
    TRACKER --> RTPEXT

    %% ── videolayerselector ────────────────────────────────────
    VLS --> BUFFER
    VLS --> RTPEXT

    %% ── codec ─────────────────────────────────────────────────
    CODEC --> BUFFER

    %% ── BWE / pacer ───────────────────────────────────────────
    PACER --> BWE
    PACER --> CCUTILS

    %% ── buffer ────────────────────────────────────────────────
    BUFFER --> AUDIO
    BUFFER --> RTPSTATS
    BUFFER --> SFUUTILS
    BUFFER --> RTPEXT
    BUFFER --> EXT_UTILS

    %% ── stats ────────────────────────────────────────────────
    CQ --> BUFFER
    CQ --> RTPSTATS

    %% ── interceptor ──────────────────────────────────────────
    INTERCEPT --> SFUUTILS

    classDef core    fill:#1b4332,stroke:#52b788,color:#fff,font-weight:bold
    classDef alloc   fill:#1e3a5f,stroke:#74b3ce,color:#fff
    classDef video   fill:#2d4739,stroke:#52b788,color:#eee
    classDef codec   fill:#3b2f2f,stroke:#b07d62,color:#eee
    classDef bwe     fill:#2c2c54,stroke:#a29bfe,color:#eee
    classDef trans   fill:#1a3c2c,stroke:#52b788,color:#eee
    classDef stats   fill:#2a2a40,stroke:#74b9ff,color:#eee
    classDef utils   fill:#1f1f1f,stroke:#888,color:#ccc
    classDef ext     fill:#2a2a2a,stroke:#666,color:#bbb

    class SFU core
    class ALLOC,TRACKER alloc
    class VLS,TLSEL video
    class CODEC,RTPEXT codec
    class BWE,RBWE,SBWE,CCUTILS bwe
    class PACER,INTERCEPT,BUFFER,DCHANNEL trans
    class RTPSTATS,CQ,AUDIO stats
    class SFUUTILS utils
    class EXT_PROM,EXT_UTILS ext
```

---

## Resumen de capas y reglas de dependencia

| Capa | Paquetes | Puede importar |
|------|----------|---------------|
| **Entrada** | `cmd/server` | todo |
| **Servicios** | `pkg/service` | config · routing · rtc · sfu · telemetry · agent · utils |
| **Dominio RTC** | `pkg/rtc`, `pkg/rtc/types` | routing · sfu · telemetry · config · agent |
| **Enrutamiento** | `pkg/routing` | config · telemetry/prometheus · utils |
| **Motor de medios** | `pkg/sfu` y sub-paquetes | solo `telemetry/prometheus` (no service, no rtc, no routing) |
| **Config** | `pkg/config` | agent · metric · sfu (structs) |
| **Telemetría** | `pkg/telemetry` | config · routing · utils |
| **Hojas** | `pkg/utils`, `version`, `pkg/metric` | stdlib / deps externas únicamente |

**Invariante clave del SFU:** `pkg/sfu` y sus sub-paquetes no importan `pkg/service`, `pkg/rtc` ni `pkg/routing`. El flujo de dependencia es siempre descendente: `service → rtc → sfu`. Esto permite compilar y testear el motor de medios en total aislamiento.
