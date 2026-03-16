# Flujo Principal: Publicar y Recibir un Track de Video

> Flujo más importante del sistema: un cliente se conecta, publica un track de video,
> y otro participante ya presente en la sala lo recibe en tiempo real.
> Basado en lectura directa del código fuente — cada paso tiene referencia `archivo:línea`.

---

## Diagrama completo (punta a punta)

```mermaid
sequenceDiagram
    autonumber

    actor PUB as Publisher
    participant WS  as RTCService
    participant RM  as RoomManager
    participant Room as Room
    participant P   as Participant
    participant SM  as SubscriptionManager
    participant MT  as MediaTrack + Receiver
    participant DT  as DownTrack (SFU)
    actor SUB as Subscriber
    participant T   as Telemetry

    %% ═══════════════════════════════════════════════════════════
    rect rgb(15, 35, 75)
        Note over PUB,WS: FASE 1 — Conexión HTTP y autenticación
        PUB->>WS: GET /rtc/v1 + JWT en query param
        Note right of WS: rtcservice.go:285<br/>serve(w, r, needsJoinRequest)
        WS->>WS: validateInternal() — verifica JWT con KeyProvider
        WS->>WS: gorilla/websocket.Upgrade() — HTTP → WebSocket
        WS->>WS: go responseWriter() — goroutine de respuestas al cliente
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(10, 55, 85)
        Note over WS,P: FASE 2 — Creación de sala y participante
        WS->>RM: router.StartParticipantSignal(roomName, participantInfo)
        Note right of RM: rtcservice.go:627<br/>roommanager.go:282 StartSession()
        RM->>Room: getOrCreateRoom(ctx, createRoom)
        Note right of Room: roommanager.go:606<br/>roomAllocator.CreateRoom()<br/>rtc.NewRoom() si es nueva
        Room-->>RM: *Room (nueva o existente)

        RM->>P: rtc.NewParticipant(ParticipantParams{...})
        Note right of P: participant.go:335<br/>setupSignalling()<br/>setupTransportManager()<br/>setupSubscriptionManager()
        P->>SM: NewSubscriptionManager(params)
        SM->>SM: go reconcileWorker()
        Note right of SM: subscriptionmanager.go:100<br/>loop de reconciliación en background
        P-->>RM: *ParticipantImpl
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(15, 70, 40)
        Note over RM,T: FASE 3 — Join a la sala y respuesta inicial
        RM->>Room: Join(participant, requestSource, opts, iceServers)
        Note right of Room: room.go:440
        Room->>Room: registra participant en r.participants[identity]
        Room->>Room: createJoinResponseLocked(participant, iceServers)
        Room->>P: SendJoinResponse(joinResponse)
        P-->>PUB: ◀ SignalResponse.JoinResponse<br/>(participantes, tracks activos, ICE servers)
        Room->>SM: SubscribeToTrack(trackID) × tracks ya publicados en sala
        SM->>SM: setDesired(true), queueReconcile(trackID)
        Room->>P: Negotiate(true) — inicia primera negociación WebRTC
        Room->>T: ParticipantJoined() + ParticipantActive()
        RM->>RM: go rtcSessionWorker(room, participant, requestSource)
        Note right of RM: roommanager.go:713<br/>loop que despacha SignalMessages entrantes
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(65, 30, 85)
        Note over PUB,P: FASE 4 — Negociación WebRTC (peer connection subscriber)
        P-->>PUB: ◀ SignalResponse.Offer (SDP offer — PC subscriber)
        PUB-->>P: ▶ SignalRequest.Answer
        PUB->>P: ▶ SignalRequest.Trickle (ICE candidates)
        P->>P: TransportManager.AddICECandidate()
        Note over PUB,P: ICE gathering + DTLS handshake<br/>→ peer connection subscriber ESTABLECIDA (SRTP listo)
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(85, 40, 15)
        Note over PUB,MT: FASE 5 — El publisher pide publicar un track
        PUB->>P: ▶ SignalRequest.AddTrack { cid, kind: VIDEO, layers... }
        Note right of P: participant.go:1281 AddTrack()
        P->>P: addPendingTrackLocked(req) — guarda trackInfo con cid como clave
        P-->>PUB: ◀ SignalResponse.TrackPublished { trackInfo }
        PUB->>P: ▶ SignalRequest.Offer (SDP con nueva m= track de video)
        Note right of P: participant.go:1129 HandleOffer()<br/>TransportManager.HandleOffer(offer)
        P->>P: pion/webrtc procesa SDP — programa slots de SSRC
        P-->>PUB: ◀ SignalResponse.Answer
        PUB->>P: ▶ ICE candidates (publisher peer connection)
        Note over PUB,P: ICE + DTLS → peer connection publisher ESTABLECIDA
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(80, 65, 10)
        Note over P,T: FASE 6 — pion dispara OnTrack → MediaTrack creado
        P->>P: [evento pion] OnTrack(rtcTrack, rtpReceiver)
        Note right of P: participant.go:2184 onMediaTrack()
        P->>P: mediaTrackReceived(track, rtpReceiver)
        Note right of P: participant.go:3099<br/>busca pendingTrack por cid
        P->>MT: addMediaTrack() → NewMediaTrack(trackInfo)
        Note right of MT: mediatrack.go<br/>crea Receiver + Subscriptions
        P->>MT: mt.AddReceiver(rtpReceiver, rtcTrack, mid)
        MT->>MT: inicia loop de lectura de paquetes RTP del publisher
        P->>Room: handleTrackPublished(mt)
        Room-->>SUB: ◀ SignalResponse.TrackPublished (broadcast a todos)
        Room->>T: TrackPublished()
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(20, 60, 85)
        Note over SM,DT: FASE 7 — SubscriptionManager: reconciliación → DownTrack
        Room->>SM: SubscribeToTrack(mt.ID()) para el subscriber
        SM->>SM: queueReconcile(trackID) → reconcileCh ← trackID
        SM->>SM: reconcileWorker() despierta
        Note right of SM: subscriptionmanager.go:664<br/>reconcileSubscription() → subscribe()
        SM->>SM: TrackResolver(participant, trackID) → resuelve *MediaTrack
        SM->>MT: track.AddSubscriber(subscriberParticipant)
        Note right of MT: mediatrackreceiver.go:532
        MT->>MT: NewWrappedReceiver(receivers, trackID, codec)
        MT->>MT: MediaTrackSubscriptions.AddSubscriber(sub, wrappedReceiver)
        Note right of MT: mediatracksubscriptions.go:94
        MT->>DT: sfu.NewDownTrack(TrackSenderParams{ subscriberID, ... })
        MT->>MT: wrappedReceiver.AddDownTrack(downTrack)
        MT->>P: subscriberParticipant.AddTrackLocal(downTrack)
        P->>P: Negotiate(false) — renegociación para agregar track
        P-->>SUB: ◀ SignalResponse.Offer (SDP con nuevo track de video)
        SUB-->>P: ▶ SignalResponse.Answer
        Note over SUB,P: track de video activo en peer connection del subscriber
        SM->>T: TrackSubscribed()
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(15, 85, 50)
        Note over PUB,SUB: FASE 8 — Reenvío de medios en tiempo real (hot path)
        loop cada frame de video (~30 fps)
            PUB->>MT: paquetes RTP (SRTP sobre DTLS)
            MT->>MT: buffer.ExtPacket: jitter buffer, reordering, NACK tracking
            Note right of MT: sfu/buffer — detecta gaps de secuencia
            MT->>DT: WriteRTP(extPkt, layer)
            Note right of DT: downtrack.go:1032<br/>hot path — sin allocations
            DT->>DT: forwarder.GetTranslationParams(pkt, layer)<br/>elige capa simulcast/SVC activa
            DT->>DT: munger reescribe seq/timestamp RTP para el subscriber
            DT->>DT: pacer.Enqueue(packet) — regula timing de envío
            DT-->>SUB: paquetes RTP (SRTP sobre DTLS)
        end
    end

    %% ═══════════════════════════════════════════════════════════
    rect rgb(50, 20, 70)
        Note over SUB,PUB: FASE 9 — Feedback RTCP: control de calidad adaptativo
        SUB-->>DT: RTCP ReceiverReport (fraction lost, jitter, RTT)
        DT->>DT: BWE.UpdateEstimate() — actualiza ancho de banda disponible
        DT->>DT: LayerSelector recalcula capa óptima (remotebwe / sendsidebwe)
        SUB-->>DT: RTCP NACK (seq perdido)
        DT-->>MT: reenvía NACK al Receiver (buffer retransmite)
        MT-->>PUB: RTCP NACK → retransmisión del paquete faltante
        SUB-->>DT: RTCP PLI / FIR (solicita keyframe)
        DT-->>PUB: RTCP PLI → publisher fuerza nuevo keyframe IDR
    end
```

---

## Diagrama simplificado — sólo el camino crítico

Para tener una vista rápida sin los detalles de negociación:

```mermaid
sequenceDiagram
    actor PUB as Publisher
    participant SRV as LiveKit Server
    actor SUB as Subscriber

    PUB->>SRV: 1. WebSocket connect + JWT
    SRV->>SRV: 2. Crea Room + Participant
    SRV-->>PUB: 3. JoinResponse + SDP Offer
    PUB-->>SRV: 4. SDP Answer + ICE → DTLS handshake
    PUB->>SRV: 5. AddTrack + SDP Offer (con video)
    SRV->>SRV: 6. OnTrack → crea MediaTrack + Receiver
    SRV->>SRV: 7. SubscriptionManager → crea DownTrack para SUB
    SRV-->>SUB: 8. SDP Offer (nuevo track disponible)
    SUB-->>SRV: 9. SDP Answer → track activo
    loop cada frame
        PUB->>SRV: RTP (video frames)
        SRV->>SRV: buffer → forwarder → pacer
        SRV-->>SUB: RTP (video frames)
    end
    SUB-->>SRV: RTCP feedback (NACK / PLI / BWE)
    SRV-->>PUB: RTCP PLI → keyframe
```

---

## Goroutines activas durante el flujo

```mermaid
graph LR
    subgraph "Por cada participant"
        A["rtcSessionWorker()\nroommanager.go:713\ndespacha SignalMessages"]
        B["reconcileWorker()\nsubscriptionmanager.go:664\nreconcilia suscripciones"]
        C["responseWriter()\nrtcservice.go\nescribe al WebSocket"]
    end

    subgraph "Por cada Room"
        D["changeUpdateWorker()\nroom.go\nagrupa actualizaciones de sala"]
        E["audioUpdateWorker()\nroom.go\ndetecta speaker activo"]
    end

    subgraph "Por cada MediaTrack"
        F["RTP read loop\nmediatrackreceiver.go\nlee paquetes del publisher"]
        G["pacer loop\nsfu/pacer\nenvía paquetes al subscriber"]
    end

    A -->|"HandleSignalMessage()"| P["Participant"]
    B -->|"subscribe() / unsubscribe()"| P
    F -->|"WriteRTP()"| G
```

---

## Índice de funciones clave

| Fase | Función | Archivo | Línea |
|------|---------|---------|-------|
| HTTP handler | `RTCService.serve()` | `pkg/service/rtcservice.go` | 285 |
| Auth | `RTCService.validateInternal()` | `pkg/service/rtcservice.go` | 336 |
| Señal | `RTCService.startConnection()` | `pkg/service/rtcservice.go` | 613 |
| Sesión RTC | `RoomManager.StartSession()` | `pkg/service/roommanager.go` | 282 |
| Sala | `RoomManager.getOrCreateRoom()` | `pkg/service/roommanager.go` | 606 |
| Participante | `rtc.NewParticipant()` | `pkg/rtc/participant.go` | 335 |
| Join | `Room.Join()` | `pkg/rtc/room.go` | 440 |
| Suscripción | `Room.subscribeToExistingTracks()` | `pkg/rtc/room.go` | 1476 |
| Reconciliación | `SubscriptionManager.reconcileWorker()` | `pkg/rtc/subscriptionmanager.go` | 664 |
| Loop de señal | `RoomManager.rtcSessionWorker()` | `pkg/service/roommanager.go` | 713 |
| Offer SDP | `ParticipantImpl.HandleOffer()` | `pkg/rtc/participant.go` | 1129 |
| Pedir track | `ParticipantImpl.AddTrack()` | `pkg/rtc/participant.go` | 1281 |
| Track recibido | `ParticipantImpl.onMediaTrack()` | `pkg/rtc/participant.go` | 2184 |
| Track procesado | `ParticipantImpl.mediaTrackReceived()` | `pkg/rtc/participant.go` | 3099 |
| Agregar subscriber | `MediaTrackReceiver.AddSubscriber()` | `pkg/rtc/mediatrackreceiver.go` | 532 |
| Crear DownTrack | `MediaTrackSubscriptions.AddSubscriber()` | `pkg/rtc/mediatracksubscriptions.go` | 94 |
| **Hot path RTP** | **`DownTrack.WriteRTP()`** | **`pkg/sfu/downtrack.go`** | **1032** |
