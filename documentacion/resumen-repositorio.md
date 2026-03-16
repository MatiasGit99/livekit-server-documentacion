# LiveKit Server - Resumen del Repositorio

> Version actual: **v1.9.12**
> Modulo Go: `github.com/livekit/livekit-server`

---

## Que es este proyecto

**LiveKit** es un servidor de medios WebRTC de codigo abierto escrito en Go. Implementa un **SFU (Selective Forwarding Unit)**: recibe streams de audio/video de participantes y los reenvía selectivamente a otros participantes, sin decodificar ni recodificar (a diferencia de un MCU). Es la base de una plataforma completa de comunicacion en tiempo real que incluye grabacion, ingesta, telefonia y soporte para agentes de IA.

---

## Estructura de carpetas principales

```
livekit/
├── cmd/server/          # Punto de entrada del binario
├── pkg/
│   ├── agent/           # Integracion con agentes de IA
│   ├── clientconfiguration/  # Configuracion entregada al cliente
│   ├── config/          # Parseo y validacion de configuracion del servidor
│   ├── metric/          # Recoleccion de metricas
│   ├── routing/         # Enrutamiento distribuido de mensajes
│   ├── rtc/             # Capa RTC: participantes, salas, tracks
│   ├── service/         # Logica de negocio: RoomService, Auth, Egress, SIP
│   ├── sfu/             # Motor de reenvio de medios (SFU)
│   ├── telemetry/       # Eventos, estadisticas, Prometheus
│   ├── testutils/       # Helpers de testing compartidos
│   └── utils/           # Utilidades generales
├── test/                # Tests de integracion (single y multi-nodo)
├── deploy/              # Configuraciones de despliegue (Grafana)
├── version/             # Constante de version
├── tools/               # Herramientas de build
└── documentacion/       # (esta carpeta) documentacion interna
```

### Detalle de cada carpeta

| Carpeta | Responsabilidad |
|---------|----------------|
| `cmd/server` | CLI, flags, inicializacion del servidor. Punto de entrada del proceso. |
| `pkg/service` | Servicios de alto nivel: gestion de salas, autenticacion JWT, egress (grabacion/streaming), ingress (RTMP/WHIP), SIP, agentes. 41 archivos. |
| `pkg/rtc` | Capa de sesion WebRTC: participantes locales/remotos, tracks de audio/video/datos, negociacion SDP, supervision de sesiones. 39 archivos. |
| `pkg/sfu` | Nucleo de reenvio de medios: buffer de paquetes RTP, estimacion de ancho de banda (BWE), pacing, seleccion de capas de video (simulcast/SVC), estadisticas RTP. 20+ archivos con ~15 subdirectorios. |
| `pkg/routing` | Enrutamiento de mensajes entre nodos: modo local y modo Redis para clusters distribuidos. Incluye estrategias de seleccion de nodo. |
| `pkg/config` | Parseo de `config.yaml` y flags de linea de comando. Define la estructura `Config` principal. |
| `pkg/telemetry` | Exportacion de metricas Prometheus, eventos de sala/participante, analytics. |
| `pkg/metric` | Recoleccion de metricas internas del servidor. |
| `pkg/agent` | Integracion con el framework de agentes de LiveKit (bots/IA). |
| `pkg/clientconfiguration` | Entrega de configuracion dinamica a los clientes SDK. |
| `test` | Tests de integracion end-to-end, escenarios de sala, helpers de cliente de prueba. |
| `deploy/grafana` | Dashboards de Grafana para monitoreo en produccion. |

### Subdirectorios clave del SFU (`pkg/sfu/`)

| Subdirectorio | Funcion |
|---------------|---------|
| `buffer/` | Buffer de paquetes RTP para NACK y reordenamiento |
| `bwe/` | Bandwidth Estimation (estimacion de ancho de banda) |
| `pacer/` | Packet pacing (regulacion de envio de paquetes) |
| `streamallocator/` | Asignacion de streams segun ancho de banda disponible |
| `videolayerselector/` | Seleccion de capa de video (simulcast / SVC) |
| `codecmunger/` | Manipulacion de headers de codecs (VP8, VP9, H.264, AV1) |
| `rtpstats/` | Estadisticas de RTP (perdida, jitter, RTT) |
| `connectionquality/` | Monitor de calidad de conexion |
| `audio/` | Procesamiento de audio |
| `datachannel/` | Manejo de data channels WebRTC |
| `interceptor/` | Interceptores RTP (NACK, TWCC, etc.) |
| `ccutils/` | Utilidades de control de congestion |

---

## Archivos de entrada (entry points)

| Archivo | Proposito |
|---------|-----------|
| `cmd/server/main.go` | **Entry point principal.** Define el binario `livekit-server`, flags CLI (config, keys, puertos, region), inicializa y arranca el servidor. |
| `cmd/server/commands.go` | Implementacion de los comandos CLI (`start`, etc.) |
| `cmd/server/main_test.go` | Tests del entry point |

**Arranque tipico:**
```bash
livekit-server --config config.yaml
# o en modo desarrollo:
livekit-server --dev
```

---

## Tecnologias y dependencias clave

### Lenguaje y runtime
- **Go 1.24** (toolchain 1.24.6)
- Binarios estaticos, sin CGO

### Stack WebRTC (Pion)
| Libreria | Version | Uso |
|----------|---------|-----|
| `pion/webrtc/v4` | 4.2.7 | Implementacion WebRTC completa |
| `pion/ice/v4` | 4.2.0 | Protocolo ICE (NAT traversal) |
| `pion/dtls/v3` | 3.1.2 | Seguridad DTLS |
| `pion/rtp` | 1.10.1 | Protocolo RTP |
| `pion/rtcp` | 1.2.16 | Protocolo RTCP |
| `pion/sdp/v3` | 3.0.18 | Parseo SDP |
| `pion/turn/v4` | 4.1.4 | Servidor TURN integrado |
| `pion/interceptor` | 0.1.44 | Interceptores RTC (NACK, TWCC) |
| `pion/sctp` | 1.9.2 | SCTP para data channels |

### Ecosistema LiveKit
| Libreria | Uso |
|----------|-----|
| `livekit/protocol` | Protocol Buffers y definiciones compartidas |
| `livekit/psrpc` | Pub/Sub RPC para comunicacion entre servicios |
| `livekit/mediatransportutil` | Utilidades de transporte de medios |

### Infraestructura
| Libreria | Uso |
|----------|-----|
| `redis/go-redis/v9` | Cliente Redis para estado distribuido en clusters |
| `gorilla/websocket` | Conexiones WebSocket para signaling |
| `twitchtv/twirp` | Framework RPC HTTP/Protobuf |
| `google/wire` | Inyeccion de dependencias en compile-time |

### Observabilidad
| Libreria | Uso |
|----------|-----|
| `prometheus/client_golang` | Exportacion de metricas Prometheus |
| `go.uber.org/zap` | Logging estructurado de alto rendimiento |
| OpenTelemetry stack | Trazado distribuido |

### Build y CLI
| Herramienta | Uso |
|-------------|-----|
| `urfave/cli/v3` | Framework para la CLI del servidor |
| `magefile.go` | Automatizacion de build (Mage) |
| `.goreleaser.yaml` | Release multi-plataforma (linux/windows, amd64/arm64/arm) |
| `Dockerfile` | Build multi-stage: `golang:1.25-alpine` → `alpine` |

### Testing
| Libreria | Uso |
|----------|-----|
| `stretchr/testify` | Assertions y mocks |
| `ory/dockertest/v3` | Tests de integracion con contenedores Docker |

---

## Configuracion

El archivo principal de configuracion es YAML. Ver `config-sample.yaml` para referencia completa (~500 lineas). Cubre:
- Puertos RTC (UDP/TCP), rango de puertos para ICE
- Redis (para modo cluster)
- Codecs de audio/video habilitados
- TURN server integrado
- Reglas de salas y limites
- Ingress (RTMP, WHIP, HLS)
- SIP (integracion telefonica)
- Webhooks
- Logging y nivel de trazado
- Metricas y tracing (OpenTelemetry)

---

## Despliegue

- **Binario unico**: `bin/livekit-server` (estatico, sin dependencias externas)
- **Docker**: imagen basada en Alpine, multi-arquitectura
- **Modo desarrollo**: `livekit-server --dev` (usa `devkey`/`secret` automaticamente)
- **Cluster**: requiere Redis para enrutamiento distribuido
- **Multi-region**: soporte nativo mediante configuracion de region y selector de nodos
