# LiveKit Server — Guía del Codebase

> **Versión:** v1.9.12 · **Módulo Go:** `github.com/livekit/livekit-server` · **Licencia:** Apache 2.0

---

## Tabla de contenidos

1. [Resumen del sistema](#1-resumen-del-sistema)
2. [Diagrama de arquitectura](#2-diagrama-de-arquitectura)
3. [Flujo principal](#3-flujo-principal)
4. [Descripción de cada módulo](#4-descripción-de-cada-módulo)
5. [Cómo correr el proyecto localmente](#5-cómo-correr-el-proyecto-localmente)

---

## 1. Resumen del sistema

LiveKit es un **servidor de medios WebRTC de código abierto** escrito en Go. Implementa un **SFU (Selective Forwarding Unit)**: recibe streams de audio y video de los participantes y los reenvía selectivamente a los demás, sin decodificar ni recodificar el contenido. Eso lo hace escalable y eficiente en CPU comparado con otras arquitecturas (MCU).

### Qué resuelve

| Problema | Solución de LiveKit |
|----------|-------------------|
| Video conferencia en tiempo real | SFU WebRTC con soporte simulcast y SVC (VP9, AV1) |
| Escalabilidad horizontal | Modo cluster vía Redis: múltiples nodos comparten estado |
| Integración con IA | Framework de Agents: bots con acceso a audio/video de la sala |
| Grabación y streaming | Servicio Egress separado (graba salas o exporta a RTMP/HLS) |
| Ingestión externa | Servicio Ingress (acepta RTMP, WHIP, HLS desde OBS, etc.) |
| Telefonía | Integración SIP para conectar llamadas tradicionales |

### Stack tecnológico clave

| Área | Tecnología |
|------|-----------|
| Lenguaje | Go 1.24, binarios estáticos sin CGO |
| WebRTC | `pion/webrtc` v4 (ICE, DTLS, RTP, RTCP, SCTP, TURN) |
| Transporte interno | `livekit/psrpc` — pub/sub RPC sobre Redis o en memoria |
| Estado distribuido | Redis (`go-redis/v9`) |
| Señalización | WebSocket (`gorilla/websocket`) + Protocol Buffers |
| Inyección de dependencias | Google Wire (generado en `wire_gen.go`) |
| Build | Mage (`magefile.go`) + GoReleaser |
| Observabilidad | Prometheus + OpenTelemetry + `uber/zap` |

---

## 2. Diagrama de arquitectura

```mermaid
graph TD
    CMD["cmd/server\n── entrada CLI ──"]

    subgraph SVC_GRP["  pkg/service  "]
        SERVICE["service\nLivekitServer · RoomManager\nRTCService · WHIPService\nEgress · Ingress · SIP · Agent"]
    end

    subgraph ROUTING_GRP["  pkg/routing  "]
        ROUTING["routing\nLocalRouter / RedisRouter"]
        SEL["routing/selector\nselección de nodo"]
        ROUTING --> SEL
    end

    subgraph RTC_GRP["  pkg/rtc  "]
        RTC["rtc\nRoom · Participant · Tracks"]
        RTC_TYPES["rtc/types\ninterfaces del dominio RTC"]
        RTC --> RTC_TYPES
    end

    SFU["pkg/sfu\nMotor de medios:\nDownTrack · Receiver · Forwarder\nBWE · Pacer · Simulcast"]

    subgraph INFRA["  infraestructura transversal  "]
        CONFIG["config\nconfig global del servidor"]
        TELEMETRY["telemetry + prometheus\nmétricas · eventos · webhooks"]
        AGENT["agent\ncliente de agentes IA"]
        CLICFG["clientconfiguration"]
        UTILS["utils · version · metric"]
    end

    CMD --> SERVICE
    CMD --> CONFIG
    CMD --> ROUTING
    CMD --> TELEMETRY

    SERVICE --> CONFIG
    SERVICE --> ROUTING
    SERVICE --> RTC
    SERVICE --> RTC_TYPES
    SERVICE --> SFU
    SERVICE --> TELEMETRY
    SERVICE --> AGENT
    SERVICE --> CLICFG

    CONFIG -. "embeds config structs" .-> SFU

    ROUTING --> CONFIG
    ROUTING --> TELEMETRY
    ROUTING --> UTILS
    SEL --> CONFIG

    RTC --> CONFIG
    RTC --> ROUTING
    RTC --> SFU
    RTC --> TELEMETRY
    RTC --> AGENT
    RTC_TYPES --> ROUTING
    RTC_TYPES --> SFU
    RTC_TYPES --> TELEMETRY

    SFU -. "solo /prometheus" .-> TELEMETRY

    TELEMETRY --> CONFIG
    TELEMETRY --> ROUTING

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
    class CONFIG,TELEMETRY,AGENT,CLICFG,UTILS infra
```

### Reglas de dependencia

- `pkg/sfu` **nunca** importa `pkg/service`, `pkg/rtc`, ni `pkg/routing` — el motor de medios es un módulo aislado.
- El flujo de dependencia es siempre descendente: `service → rtc → sfu`.
- `pkg/config` importa sub-paquetes de `pkg/sfu` solo para agregar sus structs de configuración (patrón Go estándar).

---

## 3. Flujo principal

El flujo más importante del sistema: un cliente publica video y un suscriptor lo recibe en tiempo real.

```mermaid
sequenceDiagram
    autonumber
    actor PUB as Publisher
    participant WS  as RTCService
    participant RM  as RoomManager
    participant Room as Room
    participant P   as Participant
    participant SM  as SubscriptionManager
    participant MT  as MediaTrack
    participant DT  as DownTrack (SFU)
    actor SUB as Subscriber

    rect rgb(15, 35, 75)
        Note over PUB,WS: 1 — Conexión
        PUB->>WS: GET /rtc/v1 + JWT token
        WS->>WS: validateInternal() — verifica JWT
        WS->>WS: WebSocket upgrade
    end

    rect rgb(10, 55, 85)
        Note over WS,P: 2 — Creación de sala y participante
        WS->>RM: StartParticipantSignal(roomName, info)
        RM->>Room: getOrCreateRoom()
        RM->>P: rtc.NewParticipant()
        P->>SM: NewSubscriptionManager() + go reconcileWorker()
        RM->>RM: go rtcSessionWorker()
    end

    rect rgb(15, 70, 40)
        Note over RM,P: 3 — Join y respuesta inicial
        RM->>Room: Join(participant, iceServers)
        Room->>P: SendJoinResponse()
        P-->>PUB: ◀ JoinResponse (tracks activos, participantes, ICE servers)
        Room->>P: Negotiate(true)
        P-->>PUB: ◀ SDP Offer (peer connection subscriber)
        PUB-->>P: ▶ SDP Answer + ICE candidates
        Note over PUB,P: DTLS handshake → SRTP establecido (subscriber PC)
    end

    rect rgb(85, 40, 15)
        Note over PUB,MT: 4 — El publisher publica un track
        PUB->>P: ▶ AddTrack { kind: VIDEO }
        P-->>PUB: ◀ TrackPublished
        PUB->>P: ▶ SDP Offer (con track de video)
        P-->>PUB: ◀ SDP Answer
        Note over PUB,P: DTLS handshake → SRTP establecido (publisher PC)
        P->>P: [pion] OnTrack() → onMediaTrack() → NewMediaTrack()
        P->>Room: handleTrackPublished(track)
        Room-->>SUB: ◀ SignalResponse.TrackPublished (broadcast)
    end

    rect rgb(20, 60, 85)
        Note over SM,DT: 5 — SubscriptionManager crea el DownTrack
        Room->>SM: SubscribeToTrack(trackID)
        SM->>SM: reconcileWorker() despierta → subscribe()
        SM->>MT: AddSubscriber(subscriberParticipant)
        MT->>DT: NewDownTrack()
        MT->>P: AddTrackLocal(downTrack)
        P->>P: Negotiate(false) — renegociación
        P-->>SUB: ◀ SDP Offer (nuevo track disponible)
        SUB-->>P: ▶ SDP Answer → track activo
    end

    rect rgb(15, 85, 50)
        Note over PUB,SUB: 6 — Reenvío de medios en tiempo real
        loop cada frame (~30 fps)
            PUB->>MT: paquetes RTP (SRTP)
            MT->>MT: buffer: jitter, reordering, NACK
            MT->>DT: WriteRTP(pkt, layer)
            DT->>DT: forwarder elige capa simulcast/SVC
            DT->>DT: pacer regula timing
            DT-->>SUB: paquetes RTP (SRTP)
        end
        SUB-->>DT: RTCP (NACK / PLI / ReceiverReport)
        DT->>DT: BWE ajusta ancho de banda
        DT-->>PUB: RTCP PLI → keyframe
    end
```

---

## 4. Descripción de cada módulo

### `cmd/server` — Entrada

| Archivo | Rol |
|---------|-----|
| `main.go` | Entry point: define la CLI (`urfave/cli`), carga config, arranca el servidor |
| `commands.go` | Implementa el comando `start` y los flags (`--config`, `--dev`, `--key-file`, etc.) |

El arranque llama a `service.InitializeServer(conf, currentNode)` — función generada por Wire que construye todo el grafo de dependencias.

---

### `pkg/service` — Capa de servicios

El paquete más grande (~41 archivos). Contiene toda la lógica de negocio.

| Struct | Responsabilidad |
|--------|----------------|
| `LivekitServer` | Orquestador top-level. Levanta HTTP, Prometheus, señalización, TURN. Maneja ciclo de vida |
| `RoomManager` | Crea/destruye salas, inicia sesiones de participantes, maneja RPC inter-nodo |
| `RoomService` | API pública REST/RPC: `CreateRoom`, `DeleteRoom`, `ListParticipants`, `SendData`, etc. |
| `RTCService` | Handler WebSocket para la señalización cliente-servidor (`/rtc/v1`) |
| `WHIPService` | Soporte WHIP (WebRTC HTTP Ingest Protocol) |
| `EgressService` | Delega grabación y multi-streaming al servicio Egress externo |
| `IngressService` | Delega ingestión RTMP/WHIP/HLS al servicio Ingress externo |
| `SIPService` | Integración con telefonía SIP |
| `AgentService` | Gestión de workers de agentes de IA |
| `SignalServer` | Servidor de señalización basado en WebSocket |

**Flujo de arranque interno:**
```
main → Wire → LivekitServer.Start()
  ├── router.RegisterNode()   // anuncia el nodo en Redis
  ├── router.Start()          // arranca enrutamiento
  ├── signalServer.Start()    // abre WebSocket
  └── http.Server.Serve()     // expone APIs REST
```

---

### `pkg/routing` — Enrutamiento

Abstrae la diferencia entre un nodo único y un cluster distribuido.

| Componente | Descripción |
|-----------|-------------|
| `Router` (interface) | Contrato común: `StartParticipantSignal`, `CreateRoom`, `GetNodeForRoom`, etc. |
| `LocalRouter` | Implementación en memoria para un único nodo. Sin Redis. |
| `RedisRouter` | Implementación distribuida. Usa Redis pub/sub para enrutar mensajes entre nodos. |
| `routing/selector` | Estrategias de selección de nodo: `any`, `cpuload`, `sysload`, `regionaware` |

La elección entre `LocalRouter` y `RedisRouter` ocurre en `wire.go` según si `config.Redis` está configurado.

---

### `pkg/rtc` — Capa RTC

Gestiona las sesiones WebRTC, los participantes y los tracks de medios. Es el "puente" entre los servicios de negocio y el motor de medios.

| Componente | Descripción |
|-----------|-------------|
| `Room` | Mapa de participantes. Gestiona join/leave, broadcast de estado, timeouts |
| `ParticipantImpl` | Una sesión WebRTC completa. Maneja SDP, ICE, tracks publicados y suscritos |
| `MediaTrack` | Track publicado por un publisher. Contiene el Receiver (SFU) y las suscripciones |
| `SubscriptionManager` | Reconcilia el estado deseado de suscripciones con el estado real. Corre en background |
| `rtc/types` | Interfaces del dominio (`Participant`, `MediaTrack`, `Room`). Hub de dependencias. |
| `rtc/transport` | Wrapper sobre `pion/webrtc.PeerConnection`. Maneja ICE, DTLS, SDP |
| `rtc/signalling` | Despacha mensajes de señal entrantes del cliente (offer, answer, trickle, etc.) |
| `rtc/dynacast` | Ajusta dinámicamente las capas de video publicadas según la demanda de suscriptores |
| `rtc/supervisor` | Monitorea el estado de la sesión y detecta condiciones de error |

**Estados de un participante:**
```
JOINING → JOINED → ACTIVE → DISCONNECTED
           (SDP ok) (DTLS ok)  (terminal)
```

---

### `pkg/sfu` — Motor de medios

El módulo de mayor complejidad técnica. **No importa ningún paquete de servicio o RTC** — es completamente aislado.

```
pkg/sfu/
├── downtrack.go          ← track saliente al subscriber (hot path de WriteRTP)
├── receiver*.go          ← recepción de RTP del publisher
├── forwarder.go          ← decide qué paquetes reenviar y en qué capa
├── buffer/               ← jitter buffer, NACK tracking, reordenamiento
├── bwe/                  ← estimación de ancho de banda (remotebwe / sendsidebwe)
├── pacer/                ← pacing de paquetes para evitar bursts
├── streamallocator/      ← asigna ancho de banda entre tracks competidores
├── streamtracker/        ← detecta si una capa está activamente publicada
├── videolayerselector/   ← elige la capa simulcast/SVC óptima
├── codecmunger/          ← reescribe headers RTP por codec (VP8/VP9/H264/AV1)
├── connectionquality/    ← monitorea calidad de conexión (jitter, loss, RTT)
├── rtpstats/             ← estadísticas RTP detalladas
└── audio/                ← detección de nivel de audio (VAD)
```

**Hot path de reenvío** (`downtrack.go:1032`):
```
Receiver recibe RTP → buffer → Forwarder.GetTranslationParams()
  → codecmunger reescribe seq/ts → Pacer.Enqueue() → WebRTC WriteStream → Subscriber
```

---

### `pkg/telemetry` — Telemetría

| Componente | Descripción |
|-----------|-------------|
| `TelemetryService` | Interface central. Recibe eventos: `RoomStarted`, `ParticipantJoined`, `TrackPublished`, etc. |
| `telemetry/prometheus` | Exporta métricas al formato Prometheus (scrapeables en `:6789/metrics`) |
| `WebhookNotifier` | Envía eventos a URLs externas configuradas en `config.WebHook` |
| `AnalyticsService` | Agrega estadísticas por sala y participante |

---

### `pkg/config` — Configuración

Define la struct `Config` que agrega todas las configuraciones del sistema. Lee `config.yaml` y flags de CLI. Embede structs de configuración de `pkg/sfu`, `pkg/agent`, `pkg/metric`, etc.

Archivo de referencia: `config-sample.yaml` (~330 líneas documentadas).

---

## 5. Cómo correr el proyecto localmente

### Prerequisitos

| Herramienta | Versión | Instalación |
|------------|---------|-------------|
| Go | ≥ 1.23 | https://go.dev/dl/ |
| Mage | cualquiera | ver paso 1 |
| Redis | ≥ 6 (opcional) | solo para modo cluster |
| `lk` CLI | cualquiera | https://github.com/livekit/livekit-cli |

---

### Paso 1 — Clonar y preparar

```bash
git clone https://github.com/livekit/livekit
cd livekit

# Instala Mage (build tool) y descarga dependencias Go
./bootstrap.sh
```

> Asegurate de que `$(go env GOPATH)/bin` esté en tu `$PATH`.

---

### Paso 2 — Compilar

```bash
# Compila en bin/livekit-server (detección incremental de cambios)
mage

# Forzar recompilación limpia
mage clean && mage

# Cross-compile para Linux (útil desde macOS/Windows)
mage buildLinux
```

---

### Paso 3 — Correr en modo desarrollo

El modo `--dev` usa credenciales fijas y no requiere archivo de config:

```bash
./bin/livekit-server --dev
```

```
API Key:    devkey
API Secret: secret
Puerto:     7880 (HTTP/WebSocket)
Puerto RTC: 7881 (TCP fallback ICE)
Rango UDP:  50000-60000
```

---

### Paso 4 — Correr con config personalizada

```bash
# Copiar y editar la config de ejemplo
cp config-sample.yaml config.yaml
# editar config.yaml según necesidades

./bin/livekit-server --config config.yaml
```

**Opciones de config más comunes:**

```yaml
port: 7880               # puerto HTTP principal

keys:
  mi-api-key: mi-secret  # credenciales JWT

rtc:
  port_range_start: 50000
  port_range_end: 60000
  tcp_port: 7881
  use_external_ip: true  # necesario en cloud (AWS, GCP, etc.)

# Solo si querés cluster multi-nodo:
redis:
  address: localhost:6379

# Métricas Prometheus:
# prometheus_port: 6789
```

---

### Paso 5 — Generar un token de acceso

```bash
lk token create \
  --api-key devkey \
  --api-secret secret \
  --join \
  --room mi-sala \
  --identity usuario1 \
  --valid-for 24h
```

---

### Paso 6 — Probar con un publisher simulado

```bash
lk room join \
  --url ws://localhost:7880 \
  --api-key devkey \
  --api-secret secret \
  --identity bot-publisher \
  --publish-demo \
  mi-sala
```

Esto publica un video de demo en loop. Podés conectarte desde el browser en https://example.livekit.io usando el token generado.

---

### Correr los tests

```bash
# Tests unitarios (rápidos, sin integraciones externas)
mage test

# Todos los tests incluyendo integración (requiere Docker)
mage testAll

# Tests de un paquete específico
go test ./pkg/sfu/... -v -count=1

# Tests de un archivo específico
go test ./pkg/rtc/... -run TestRoomJoin -v
```

---

### Correr con Docker

```bash
# Imagen oficial
docker run --rm \
  -p 7880:7880 \
  -p 7881:7881 \
  -p 50000-60000:50000-60000/udp \
  livekit/livekit-server \
  --dev

# Con config personalizada
docker run --rm \
  -p 7880:7880 \
  -v $(pwd)/config.yaml:/config.yaml \
  livekit/livekit-server \
  --config /config.yaml
```

> Los puertos UDP `50000-60000` son los canales de medios WebRTC. Son obligatorios para que funcione en producción.

---

### Verificar que está corriendo

```bash
# Health check
curl http://localhost:7880

# Métricas Prometheus (si prometheus_port está configurado)
curl http://localhost:6789/metrics | grep livekit

# Ver salas activas via CLI
lk room list --url ws://localhost:7880 --api-key devkey --api-secret secret
```

---

### Modo cluster (multi-nodo con Redis)

```bash
# Terminal 1 — Nodo A
./bin/livekit-server --config config.yaml --node-id node-a

# Terminal 2 — Nodo B (mismo Redis, distinto nodeID)
./bin/livekit-server --config config.yaml --node-id node-b
```

Ambos nodos deben apuntar al mismo Redis en `config.yaml`. Los participantes pueden conectarse a cualquier nodo y serán enrutados al nodo que hostea su sala.

---

## Referencias cruzadas

| Quiero entender... | Leer... |
|-------------------|---------|
| Qué hace cada carpeta | `documentacion/resumen-repositorio.md` |
| Cómo se conectan los módulos | `documentacion/DEPENDENCIES.md` |
| El flujo completo paso a paso | `documentacion/SEQUENCE.md` |
| Los estados de cada entidad | `documentacion/STATE_MACHINES.md` |
| La arquitectura con más detalle | `documentacion/ARCHITECTURE.md` |
| La configuración disponible | `config-sample.yaml` |
