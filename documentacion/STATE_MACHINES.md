# Máquinas de Estado — Entidades Principales

> Extraído directamente del código fuente. Cada diagrama referencia el archivo y línea exacta
> donde se definen los estados y sus transiciones.

---

## Índice de entidades

| Entidad | Estados | Inicial | Terminal | Archivo |
|---------|---------|---------|----------|---------|
| [Participant](#1-participant) | 4 | JOINING | DISCONNECTED | `participant.go:394` |
| [MigrateState](#2-migratestate) | 3 | Init | Complete | `types/interfaces.go:62` |
| [Room](#3-room) | 2 + subestados | Active/Empty | Closed | `room.go:135` |
| [MediaTrackReceiver](#4-mediatrackreceiverstate) | 3 | Open | Closed | `mediatrackreceiver.go:56` |
| [Subscription](#5-subscription) | 5 | Unsubscribed | SubscribedAndBound | `subscriptionmanager.go:1183` |
| [DownTrack bindState](#6-downtrack-bindstate) | 3 | Unbound | — | `downtrack.go:271` |
| [NegotiationState](#7-negotiationstate) | 3 | None | — | `transport/negotiationstate.go:22` |
| [StreamState (SFU)](#8-streamstate) | 3 | Inactive | — | `streamallocator/streamstateupdate.go:28` |
| [StreamTracker](#9-streamtracker) | 2 | Stopped | — | `streamtracker/streamtracker.go:44` |
| [CongestionState (BWE)](#10-congestionstate) | 3 | None | — | `bwe/bwe.go:60` |
| [WebRTC Transport](#11-webrtc-transport) | 6 | New | Failed/Closed | `transport.go:827` |

---

## 1. Participant

La máquina de estado principal del sistema. Controla el ciclo de vida completo de un participante WebRTC.

**Definición:** `pkg/rtc/types/interfaces.go` · Uso: `pkg/rtc/participant.go:394`

```mermaid
stateDiagram-v2
    [*] --> JOINING : rtc.NewParticipant()\nparticipant.go:335

    JOINING --> JOINED : SendJoinResponse()\nparticipant_signal.go:64
    JOINING --> ACTIVE : [migration=true]\nJoinResponse omitido
    JOINING --> DISCONNECTED : error de auth\no timeout de join

    JOINED --> ACTIVE : onPrimaryTransportInitialConnected()\nparticipant.go:2565\n[DTLS handshake completo]
    JOINED --> DISCONNECTED : Close(reason)

    ACTIVE --> DISCONNECTED : Close(reason)\nparticipant.go:1434\n[peer connection falla o\nclient se desconecta]

    DISCONNECTED --> [*]

    note right of JOINING
        Participant creado.
        Negociación WebRTC
        en curso. No puede
        publicar ni suscribir.
    end note

    note right of JOINED
        JoinResponse enviado.
        SDP offer/answer
        pendiente. Listo
        para ICE.
    end note

    note right of ACTIVE
        SRTP establecido.
        Puede publicar y
        recibir media.
        Estado normal.
    end note

    note right of DISCONNECTED
        Estado terminal.
        Canal WebSocket
        cerrado. Telemetría
        ParticipantLeft() fired.
    end note
```

**Razones de cierre (`ParticipantCloseReason` — 29 valores):**

| Categoría | Razones |
|-----------|---------|
| Cliente | `ClientRequestLeave`, `UserUnavailable`, `UserRejected` |
| Servidor | `RoomManagerStop`, `ServiceRequestRemoveParticipant`, `ServiceRequestDeleteRoom` |
| Fallo de conexión | `PeerConnectionDisconnected`, `NegotiateFailed`, `VerifyFailed`, `JoinFailed`, `JoinTimeout` |
| Migración | `MigrationRequested`, `MigrationComplete`, `MigrateCodecMismatch` |
| Errores de sesión | `PublicationError`, `SubscriptionError`, `DataChannelError` |
| Identidad | `DuplicateIdentity`, `Stale` |

---

## 2. MigrateState

Controla el proceso de migración de sesión (cuando un participante se mueve entre nodos).

**Definición:** `pkg/rtc/types/interfaces.go:59` · Transiciones: `participant.go:1571`

```mermaid
stateDiagram-v2
    [*] --> Init : NewParticipant()\nparticipant.go:392

    Init --> Sync : SetMigrateState(Sync)\nProcessPendingPublisherOffer()\n[migration=true, offer llega]

    Sync --> Complete : SetMigrateState(Complete)\nTodos los tracks migrados.\nProcessPendingPublisherDataChannels()

    Complete --> [*]

    note right of Init
        types/interfaces.go:62
        Estado inicial de
        toda sesión, migrada
        o no.
    end note

    note right of Sync
        participant.go:1586
        Publisher offer en
        procesamiento.
        Tracks pendientes
        siendo transferidos.
    end note

    note right of Complete
        participant.go:1589
        Forwarder state
        cacheado. Data channels
        restaurados. Migración
        finalizada.
    end note
```

> **Guard:** la transición `Init → Complete` directa (sin pasar por Sync) es posible cuando no hay publisher offer pendiente. Una vez en `Complete`, el estado no puede cambiar (`participant.go:1573`).

---

## 3. Room

La sala tiene un estado de ciclo de vida externo y subestados internos sobre ocupación.

**Definición:** `pkg/rtc/room.go:93` · Cierre: `room.go:798`

```mermaid
stateDiagram-v2
    [*] --> Active : RoomManager.getOrCreateRoom()\nroommanager.go:638

    state Active {
        [*] --> Empty : room creada\njoinedAt no seteado

        Empty --> HasParticipants : primer Join()\nroom.go:469\njoinedAt = now

        HasParticipants --> Empty : último participante sale\nleftAt = now\nroom.go:1466

        HasParticipants --> HasParticipants : participantes entran/salen\nbroadcastParticipantState()
    }

    Active --> Closed : CloseIfEmpty()\n[holds==0 AND no participants]\nroom.go:762\nOR Close(reason) explícito

    Closed --> [*]

    note right of Active
        room.go:135
        holds (ref count) previene
        cierre prematuro.
        AddHold() / ReleaseHold()
        para operaciones largas.
    end note

    note right of Closed
        room.go:807
        Canal closed cerrado.
        Todos los participantes
        reciben Close().
        onClose() callback fired.
    end note
```

**Timeouts que disparan el cierre:**

| Condición | Timeout | Config |
|-----------|---------|--------|
| Nadie se unió nunca | `EmptyTimeout` | `room.EmptyTimeout` |
| Todos los participantes se fueron | `DepartureTimeout` | `room.DepartureTimeout` |

---

## 4. MediaTrackReceiverState

Estado interno del receptor de track de medios (lado publisher).

**Definición:** `pkg/rtc/mediatrackreceiver.go:53`

```mermaid
stateDiagram-v2
    [*] --> Open : NewMediaTrack()\nmediatrack.go

    Open --> Open : AddReceiver(rtpReceiver)\nAddSubscriber(participant)\nSetMuted(true/false)

    Open --> Closing : Close(isExpectedToResume)\nmediatrackreceiver.go:414\n[guard: solo si Open]

    Closing --> Closed : TryClose()\nmediatrackreceiver.go:456\n[guard: numActiveReceivers == 0]

    Closed --> [*]

    note right of Open
        mediatrackreceiver.go:56
        Leyendo paquetes RTP
        del publisher.
        Puede agregar receivers
        y subscribers.
    end note

    note right of Closing
        ClearAllReceivers() llamado.
        Esperando que todos
        los receivers terminen
        de procesar.
    end note

    note right of Closed
        onClose callbacks
        disparados con
        isExpectedToResume.
        Track removido del Room.
    end note
```

> **Guard de `SetupReceiver`** (`mediatrackreceiver.go:185`): no se puede agregar un receiver si el estado no es `Open`. Previene race conditions durante el cierre.

---

## 5. Subscription

Ciclo de vida de la suscripción de un subscriber a un track publicado. Tiene 5 estados lógicos determinados por combinaciones de campos.

**Definición:** `pkg/rtc/subscriptionmanager.go:1183` · Reconciliación: `subscriptionmanager.go:664`

```mermaid
stateDiagram-v2
    [*] --> Unsubscribed : trackSubscription creada\ndesired=false, track=nil

    Unsubscribed --> PendingSubscribe : setDesired(true)\nsubStartedAt=now\nnumAttempts=0

    PendingSubscribe --> PendingSubscribe : TrackResolver() falla\n[reintento en próximo ciclo\nde reconciliación]

    PendingSubscribe --> SubscribedNotBound : setSubscribedTrack(track)\nTrackResolver() resuelve\nbound=false

    PendingSubscribe --> Unsubscribed : setDesired(false)\nantes de resolver

    SubscribedNotBound --> SubscribedAndBound : setBound()\nclient respondió offer\nbound=true

    SubscribedAndBound --> Unsubscribing : setDesired(false)\ndesired=false, track!=nil

    SubscribedNotBound --> Unsubscribing : setDesired(false)\nantes del bind

    Unsubscribing --> Unsubscribed : setSubscribedTrack(nil)\ntrack completamente removido

    SubscribedAndBound --> SubscribedAndBound : RTP forwarding activo\nRTCP feedback loop

    note right of Unsubscribed
        subscriptionmanager.go:1501
        !desired AND track==nil
        Estado de reposo.
    end note

    note right of PendingSubscribe
        subscriptionmanager.go:1483
        desired AND track==nil
        Esperando resolución
        del MediaTrack.
    end note

    note right of SubscribedNotBound
        subscriptionmanager.go:1495
        desired AND track!=nil
        AND bound==false
        Offer enviado, esperando
        answer del cliente.
    end note

    note right of SubscribedAndBound
        desired AND track!=nil
        AND bound==true
        Estado activo:
        WriteRTP() habilitado.
    end note

    note right of Unsubscribing
        subscriptionmanager.go:1489
        !desired AND track!=nil
        Limpiando DownTrack
        y WrappedReceiver.
    end note
```

---

## 6. DownTrack bindState

Estado del DownTrack (track saliente hacia el subscriber). Controla cuándo puede reenviar paquetes RTP.

**Definición:** `pkg/sfu/downtrack.go:271` · Transiciones: `downtrack.go:640`

```mermaid
stateDiagram-v2
    [*] --> Unbound : sfu.NewDownTrack()\ndowntrack.go

    Unbound --> Bound : OnCodecNegotiated()\n[isReceiverReady=true]\ndoBind() ejecutado

    Unbound --> WaitForReceiverReady : OnCodecNegotiated()\n[isReceiverReady=false]\nbindOnReceiverReady almacenado

    WaitForReceiverReady --> Bound : handleReceiverReady()\nbindOnReceiverReady() ejecutado\ndowntrack.go:700

    Bound --> Unbound : Close()\ndowntrack.go:774\nOR SetReceiver() falla

    note right of Unbound
        downtrack.go:271
        WriteRTP() descartado.
        Esperando negociación
        de codec con pion.
    end note

    note right of WaitForReceiverReady
        downtrack.go:663
        Codec negociado pero
        receiver no listo aún.
        Callback en cola.
    end note

    note right of Bound
        downtrack.go:657
        WriteRTP() habilitado.
        Connection stats activos.
        OnBinding() callback
        disparado.
    end note
```

> **Condición de escritura** (`downtrack.go:2484`): `Bound AND connected=true`. Ambas condiciones deben cumplirse para que `WriteRTP()` reenvíe paquetes.

---

## 7. NegotiationState

Controla el handshake SDP offer/answer entre el servidor y el cliente.

**Definición:** `pkg/rtc/transport/negotiationstate.go:22`

```mermaid
stateDiagram-v2
    [*] --> None : transport creado

    None --> Remote : servidor genera SDP offer\nlo envía al subscriber

    Remote --> None : remote answer recibido\nnegociación completa

    Remote --> Retry : track o codec cambia\ndurante negociación pendiente

    None --> Retry : cambios rápidos de tracks\nque requieren re-negociar

    Retry --> None : nuevo ciclo offer/answer\ncompleta con éxito

    note right of None
        negotiationstate.go:22
        Idle. Listo para
        nueva negociación.
    end note

    note right of Remote
        Offer enviado.
        Esperando Answer
        del cliente.
    end note

    note right of Retry
        Cambio pendiente
        encolado. Se negociará
        en el próximo ciclo.
    end note
```

---

## 8. StreamState

Estado de asignación de un stream de video por el `StreamAllocator` (decide qué streams se envían según el ancho de banda disponible).

**Definición:** `pkg/sfu/streamallocator/streamstateupdate.go:28`

```mermaid
stateDiagram-v2
    [*] --> Inactive : track agregado\nsin asignación aún

    Inactive --> Active : StreamAllocator asigna\nancho de banda suficiente\nRTP forwarding inicia

    Active --> Paused : BWE detecta congestión\nStreamAllocator pausa\nel stream

    Paused --> Active : ancho de banda recuperado\nStreamAllocator reanuda

    Active --> Inactive : track muteado / unpublished\nOR subscriber se va

    Paused --> Inactive : track unpublished\nmientras pausado

    note right of Inactive
        streamstateupdate.go:28
        Sin forwarding.
        No consume ancho
        de banda.
    end note

    note right of Active
        RTP packets
        siendo reenviados
        al subscriber.
    end note

    note right of Paused
        BWE-controlled pause.
        StreamAllocator puede
        reactivar cuando mejore
        el canal.
    end note
```

---

## 9. StreamTracker

Detecta si una capa de video (simulcast/SVC) está activamente siendo publicada.

**Definición:** `pkg/sfu/streamtracker/streamtracker.go:44`

```mermaid
stateDiagram-v2
    [*] --> Stopped : StreamTracker creado

    Stopped --> Active : paquete RTP recibido\non capa monitoreada\nonStatusChanged(Active)

    Active --> Stopped : sin paquetes por timeout\n[configurable por tipo de tracker]\nonStatusChanged(Stopped)

    note right of Stopped
        streamtracker.go:44
        Capa no publicada
        activamente.
        StreamAllocator la
        ignora.
    end note

    note right of Active
        Capa detectada.
        Disponible para
        selección por
        LayerSelector.
    end note
```

> Hay tres implementaciones del tracker: `PacketTracker` (por paquetes), `FrameTracker` (por frames), y `DDTracker` (por Dependency Descriptor para SVC). Cada una tiene su propio umbral de timeout.

---

## 10. CongestionState

Estado de congestión de red estimado por el módulo BWE (Bandwidth Estimation). Controla la adaptación de calidad de video.

**Definición:** `pkg/sfu/bwe/bwe.go:60`

```mermaid
stateDiagram-v2
    [*] --> None : sesión establecida

    None --> EarlyWarning : bitrate estimado\ncae cerca del límite\n[tendencia: deteriorando]

    EarlyWarning --> Congested : deterioro sostenido\nbitrate sigue cayendo

    EarlyWarning --> None : bitrate se estabiliza\n[tendencia: mejorando]

    Congested --> EarlyWarning : mejora leve detectada

    Congested --> None : recuperación completa

    note right of None
        bwe/bwe.go:60
        Sin congestión.
        Máxima calidad
        disponible.
    end note

    note right of EarlyWarning
        Probing puede iniciar.
        LayerSelector puede
        degradar capa.
        BWEListener notificado.
    end note

    note right of Congested
        Degradación de capa
        forzada. Streams pueden
        pausarse. BWEListener
        notificado con capacidad
        estimada.
    end note
```

> **Callback:** `BWEListener.OnCongestionStateChange(fromState, toState, estimatedCapacityBps)` — el `StreamAllocator` escucha esto para reasignar bitrate entre tracks.

---

## 11. WebRTC Transport

Estado de la peer connection gestionada por pion/webrtc. LiveKit observa los eventos de pion y actúa sobre ellos.

**Manejo:** `pkg/rtc/transport.go:816` (ICE) y `:827` (PeerConnection)

```mermaid
stateDiagram-v2
    [*] --> New : transport.NewPCTransport()\nTransportManager crea\npeer connection

    New --> Connecting : ICE gathering\ncandidatos recolectados

    Connecting --> Checking : ICEConnectionStateChecking\n[ICE start timestamp guardado\ntransport.go:823]

    Checking --> Connected : ICEConnectionStateConnected\n[ICE connection timestamp guardado\ntransport.go:820]

    Connected --> Established : PeerConnectionStateConnected\n[onInitialConnected() llamado UNA VEZ\ntransport.go:834]

    Established --> Established : tráfico RTP normal\nRTCP feedback loop

    Established --> Disconnected : interrupción de red\n[ICE connectivity check falla]

    Disconnected --> Established : ICE restart exitoso\n[reconexión transparente]

    Disconnected --> Failed : timeout / ICE falla definitivamente

    Established --> Failed : PeerConnectionStateFailed\ntransport.go:840\nhandleConnectionFailed()

    Failed --> [*] : participant.Close()\nPeerConnectionDisconnected

    Established --> Closed : participant.Close()\ncierre limpio

    Closed --> [*]

    note right of Established
        transport.go:831
        Timer de conexión
        limpiado.
        onInitialConnected()
        solo se llama la
        primera vez.
    end note

    note right of Failed
        transport.go:840
        handleConnectionFailed()
        cierra el participant
        con razón
        PeerConnectionDisconnected.
    end note
```

---

## Relación entre máquinas de estado

```mermaid
graph TD
    P["Participant\nJOINING→JOINED→ACTIVE→DISCONNECTED"]
    M["MigrateState\nInit→Sync→Complete"]
    R["Room\nActive→Closed"]
    T["WebRTC Transport\nNew→...→Established→Failed"]
    TR["MediaTrackReceiver\nOpen→Closing→Closed"]
    S["Subscription\nUnsubscribed→...→Bound"]
    DT["DownTrack bindState\nUnbound→Bound"]
    N["NegotiationState\nNone→Remote→Retry"]
    SS["StreamState\nInactive→Active→Paused"]
    ST["StreamTracker\nStopped→Active"]
    CG["CongestionState\nNone→EarlyWarning→Congested"]

    R -->|"contiene N"| P
    P -->|"tiene uno"| M
    P -->|"gestiona"| T
    T -->|"fallo dispara"| P
    P -->|"publica"| TR
    P -->|"suscribe via"| S
    S -->|"crea"| DT
    T -->|"negocia con"| N
    DT -->|"usa"| SS
    SS -->|"controlado por"| CG
    TR -->|"tracked por"| ST
    ST -->|"informa a"| SS
    CG -->|"controla"| SS
```
