# RDK App Managers - Rialto v1.x Interactions HLA

## References

| # | Title | Link |
|---|---|---|
| 1 | Rialto Session PoC | https://wiki.rdkcentral.com/spaces/WG/pages/540352869/Rialto+Session+PoC |

## Design Scope

This HLA defines the target interactions between RDK App Managers (`entservices-appmanagers`) and Rialto v1.x. The target uses RDK App Managers' application lifecycle states and component boundaries.

This is a target integration design, not a statement that all described behavior is already implemented in RDK App Managers. RuntimeManager currently integrates with Rialto through `RialtoConnector`.

**Migration status:** The lifecycle definitions below are updated to the verified RDK mapping. RDK sequence diagrams are pending agreement on the RDK state-to-Rialto mapping and ownership.

## Overview

This HLA describes the interactions between RDK App Managers and Rialto during application lifecycle operations. The document covers app launch, state transitions, and Rialto session management.

Key principles:

- **Rialto per-app session servers**: Each app that requires Rialto gets its own RialtoSessionServer instance

## Terminology

**Rialto**: RDK's media framework for audio/video playback, providing session server management for applications

**RialtoSessionServer**: Per-app Rialto instance that manages media playback for a specific application

### RDK App Managers Application Lifecycle States

LifecycleManager defines the following application lifecycle states (`Exchange::ILifecycleManager::LifecycleState`):

| LifecycleManager state |
| --- |
| `UNLOADED` |
| `LOADING` |
| `INITIALIZING` |
| `ACTIVE` |
| `PAUSED` |
| `SUSPENDED` |
| `HIBERNATED` |
| `TERMINATING` |

Source: `entservices-appmanagers/LifecycleManager/LifecycleManager.md`, `LifecycleState` enumeration.

The table above establishes state names only. In particular, RDK application `ACTIVE` and Rialto session `ACTIVE` belong to separate state machines.

### Rialto Session State by App Lifecycle State

The following table defines the agreed target mapping from RDK Target Lifecycle states to Rialto session states. This applies to applications requiring a Rialto session. The RDK Target Lifecycle State is the state the app needs to be when a state transition is requested.

| RDK Target Lifecycle State | Rialto Session State |
| --- | --- |
| **ACTIVE** | ACTIVE |
| **PAUSED** | INACTIVE |
| **SUSPENDED** | INACTIVE |
| **HIBERNATED** | INACTIVE |
| **TERMINATING** | INACTIVE |
| **UNKNOWN** | TBD |

**Rialto Session State**: Rialto session server states (separate from AppState):
- **UNINITIALIZED**: Session server not yet created
- **ACTIVE**: Session server active and processing media
- **INACTIVE**: Session server paused, not processing media
- **NOT_RUNNING**: Session server terminated

## Component Architecture

The interaction involves the following components:

```plantuml
@startuml rdk-appmanagers-rialto-component-architecture
'
' RDK App Managers - Rialto Component Architecture
'

skinparam component {
    BackgroundColor #F7F7F7
    BorderColor #333333
    FontSize 12
}

skinparam package {
    BackgroundColor #FFFFFF
    BorderColor #666666
    FontSize 13
    FontStyle bold
}

skinparam node {
    BackgroundColor #FFFFFF
    BorderColor #333333
    FontSize 12
}

skinparam note {
    BackgroundColor #FFFDE7
    BorderColor #B7A96B
    FontSize 11
}

skinparam arrow {
    Color #333333
    FontSize 11
}

title RDK App Managers - Rialto v1.x Target Component Architecture

package "RDK App Managers (Thunder services)" as AIInfra {
    component "AppManager" as AppMgr #E8F4FD
    component "LifecycleManager" as LifecycleMgr #E8F4FD
    component "RuntimeManager" as RuntimeMgr #BBDEFB
    component "RialtoConnector\n(within RuntimeManager)" as RialtoClient #FFF3E0
}

package "Rialto v1.x" as Rialto {
    component "IServerManagerService" as RialtoMgr #FFF3E0
    component "RialtoSessionServer" as RialtoSession #FFE0B2
}

node "Application Container\n(Dobby)" as Container #FFEBEE {
    component "Application" as App #FFCDD2
}

' --- Relationships ---

AppMgr --> LifecycleMgr : lifecycle requests / notifications
LifecycleMgr --> RuntimeMgr : runtime lifecycle operations
RuntimeMgr --> RialtoClient : createAppSession(), suspendSession(),\nresumeSession(), deactivateSession()
RialtoClient --> RialtoMgr : initiateApplication(),\nchangeSessionServerState(),\ngetAppConnectionInfo()
RialtoMgr --> RialtoClient : stateChanged() notifications
RialtoMgr --> RialtoSession : session lifecycle management

Container --> App : runs
App --> RialtoSession : media client IPC

note right of RialtoClient
  Existing connector path (ENABLE_RIALTO).
  Target lifecycle-to-Rialto mapping
  remains to be agreed.
end note

@enduml
```

### Component Roles

| Component | Category | Role |
|-----------|----------|------|
| **AppManager** | RDK App Managers | Main app lifecycle manager |
| **LifecycleManager** | RDK App Managers | Manages application lifecycle state transitions |
| **RuntimeManager** | RDK App Managers | Manages application runtime, including Rialto session creation and teardown |
| **RialtoConnector** | RDK App Managers | Client interface to Rialto IServerManagerService; creates and controls Rialto sessions |
| **IServerManagerService** | Rialto | Creates RialtoSessionServer instances; manages Rialto service lifecycle |
| **RialtoSessionServer** | Rialto | Per-app Rialto instance that manages media playback for a specific application |
| **Application Container** | RDK App Managers | Dobby container where the application runs |

## Rialto Session State Transitions

This section describes what happens internally in Rialto when the session transitions between ACTIVE and INACTIVE states, independent of RDK App Managers' orchestration.

### ACTIVE → INACTIVE Transition

When Rialto transitions from ACTIVE to INACTIVE:

1. **Playback Service switches to inactive**
   - Calls `switchToInactive()` on PlaybackService
   - Calls `switchToInactive()` on CDMService
   - Sets `m_isActive = false`

2. **Media pipelines are destroyed**
   - `clearMediaPipelines()` is called - destroys all active media pipelines
   - `clearWebAudioPlayers()` is called - destroys all web audio players
   - This is destructive - any app with an active pipeline will lose it

3. **Shared memory is released**
   - `m_shmBuffer.reset()` is called
   - Drops PlaybackService's shared ownership; only the last shared_ptr release invokes the buffer destructor
   - The destructor unmaps the server mapping (`munmap`) and closes its fd (`close`)
   - Other process mappings/fds can retain the backing object independently

4. **Memory is returned to OS**
   - `malloc_trim(0)` is called to free heap pages
   - Reduces memory footprint while session is inactive

**Key point**: The transition is destructive to pipelines and Rialto's shared memory access. Apps must be prepared to recreate pipelines when resuming.

#### Consequences of Rialto INACTIVE Transition Before App Pipeline Destruction

If Rialto transitions from ACTIVE to INACTIVE before the application destroys its media pipeline objects:

- Server-side pipelines are removed, but application-side pipeline objects can remain alive. They are IPC proxies, not direct pointers to server-side objects.
- Retaining a client object does not by itself cause invalid pointers, use-after-free, or a crash.
- After server-side cleanup, the control IPC sends `ApplicationStateChangeEvent(INACTIVE)`. The client controller notifies registered clients before releasing its shared-memory handle.
- `MediaPipeline::notifyApplicationState()` records INACTIVE and clears outstanding need-data requests under `m_needDataRequestMapMutex`. Further need-data notifications are ignored unless the application state is RUNNING.
- This handler does not call pause/stop, destroy the client object, or emit an application playback-state callback. A pipeline previously reported as PLAYING is not automatically reported as PAUSED by this handler.
- Calls referring to removed server sessions can fail. This is not evidence of a dangling pointer across IPC or an automatic pipeline restore on reactivation.

#### Proper Sequence

The implemented successful transition sequence is:

1. PlaybackService marks itself inactive, clears server-side pipelines and WebAudio players, and resets its shared-memory reference; CDMService also switches inactive.
2. SessionServerManager sends the INACTIVE state event to ServerManager. If that send succeeds, ControlService sends `ApplicationState::INACTIVE` to registered controls through control IPC.
3. ClientController notifies registered client objects. Each MediaPipeline records INACTIVE and clears pending need-data requests under its mutex.
4. ClientController then resets its shared-memory handle and notifies shared-memory observers.

The client notification follows server cleanup; it is not a pre-cleanup request or an acknowledgement that the application destroyed its pipeline. Coordinating application cleanup first remains a separate target-design decision, not a proven crash-prevention requirement.

#### ACTIVE → INACTIVE Sequence

```plantuml
@startuml rialto-active-inactive-transition
'
' Rialto ACTIVE → INACTIVE Transition Sequence
'

title Rialto Session State: ACTIVE → INACTIVE Transition

autonumber
hide footbox

skinparam sequence {
    ArrowColor #333333
    ArrowFontColor #333333
    ArrowFontSize 11
    LifeLineBorderColor #666666
    LifeLineBackgroundColor #F7F7F7
    ParticipantBorderColor #333333
    ParticipantFontSize 12
    BoxBorderColor #999999
    GroupBorderColor #777777
    GroupBackgroundColor #FAFAFA
    GroupHeaderFontColor #333333
}

skinparam participant {
    BackgroundColor<<rialto>> #FFF3E0
    BackgroundColor<<service>> #E8F4FD
    BackgroundColor<<client>> #E0F2F1
}

participant "SessionServerManager" as Manager <<service>>
participant "PlaybackService" as Playback <<rialto>>
participant "CDMService" as CDM <<rialto>>
participant "SharedMemoryBuffer" as Shm <<rialto>>
participant "ServerManager" as SM <<service>>
participant "ControlService / Control IPC" as Control <<rialto>>
participant "ClientController" as Client
participant "Client MediaPipeline" as Pipeline
participant "Client SharedMemoryHandle" as ClientShm <<client>>
participant "Application" as Application

Manager -> Manager : setState(INACTIVE)
activate Manager

Manager -> Playback : switchToInactive()
activate Playback

Playback -> Playback : m_isActive = false
Playback -> Playback : clearMediaPipelines()
note over Playback
  Destroys all media pipelines
  (destructive to active streams)
end note
Playback -> Playback : clearWebAudioPlayers()
Playback -> Playback : m_shmBuffer.reset()
opt Last shared_ptr owner released
    Shm -> Shm : destructor: munmap(buffer, length)\nand close(server fd)
end
Playback -> Playback : malloc_trim(0)

Playback --> Manager : success
deactivate Playback

Manager -> CDM : switchToInactive()
activate CDM
CDM --> Manager : success
deactivate CDM

Manager -> SM : sendStateChangedEvent(INACTIVE)
opt State event sent successfully
    Manager -> Control : setApplicationState(INACTIVE)
    Control ->> Client : ApplicationStateChangeEvent(INACTIVE)
    Client -> Pipeline : notifyApplicationState(INACTIVE)
    Pipeline -> Pipeline : record INACTIVE; clear need-data requests\nunder mutex; ignore further requests
    Client -> Client : termSharedMemory()
    activate Client
    Client -> Client : m_shmHandle.reset()
    activate ClientShm
    ClientShm -> ClientShm : destructor: munmap(buffer, length)\nand close(client fd)
    deactivate ClientShm
    Client -> Client : notifySharedMemoryHandleObservers()
    deactivate Client
end
deactivate Manager

note over Client, Pipeline
  Client pipeline may remain alive.
  No automatic pause/stop callback here.
  Client object is not a server pointer.
end note

opt haveData() after INACTIVE notification processing completed; playback state still PLAYING
    Application -> Pipeline : haveData(status, needDataRequestId)
    activate Pipeline
    Pipeline -> Pipeline : dispatch to handleHaveData()\nbecause internal playback state is PLAYING
    Pipeline -> Pipeline : lock m_needDataRequestMapMutex\nfind request ID in cleared map
    note over Pipeline
      if (needDataRequestIt == m_needDataRequestMap.end())
      {
          log warning: Could not find need data request;
          return true;
      }
    end note
    Pipeline --> Application : true (stale request ignored; no IPC sent)
    deactivate Pipeline
    note over Application, Pipeline
      Success does not mean data was delivered or played.
      An overlapping haveData() that extracted the request before
      INACTIVE cleanup can still reach IPC; that case is not shown.
    end note
end

opt Application calls stop() or destroys pipeline after server INACTIVE
    Application -> Pipeline : stop()
    activate Pipeline
    Pipeline -> Pipeline : set local state to IDLE
    Pipeline ->> Control : StopRequest(sessionId)
    Control --> Pipeline : StopResponse\n(server session already removed)
    Pipeline --> Application : false
    deactivate Pipeline
    note over Application, Pipeline
      stop() is allowed. Local state becomes IDLE.
      IPC fails because server pipeline was removed by INACTIVE cleanup.
    end note

    Application -> Pipeline : destroy pipeline
    activate Pipeline
    Pipeline -> Pipeline : destructor: unsubscribe shared-memory,\ndestroy IPC
    Pipeline ->> Control : DestroySessionRequest(sessionId)
    Control --> Pipeline : DestroySessionResponse\n(session already removed; failure logged)
    Pipeline --> Application : destructor completes\nlocal cleanup succeeds despite server failure
    deactivate Pipeline
    note over Application, Pipeline
      Client destruction performs local cleanup.
      Attempts server destroySession; failure is logged.
      Local destruction continues regardless of server state.
    end note
end

@enduml
```

### INACTIVE → ACTIVE Transition

When Rialto transitions from INACTIVE to ACTIVE:

1. **New shared memory buffer is created**
   - `createSharedMemoryBuffer()` is called
   - Creates a NEW `memfd` (memory file descriptor)
   - Allocates new shared memory regions (audio: 1MB, video: 7MB, subtitle: 256KB per playback)

2. **Memory is mapped**
   - New memory is mapped into Rialto's address space via `mmap()`
   - File descriptor is sealed with `F_SEAL_SEAL | F_SEAL_GROW | F_SEAL_SHRINK`

3. **Playback service switches to active**
   - Sets `m_isActive = true`
   - Shared memory is now available for media operations

4. **Client receives RUNNING and refreshes shared memory**
   - After playback and CDM activation, SessionServerManager sends ACTIVE to ServerManager; on success, ControlService sends `ApplicationStateChangeEvent(RUNNING)` to registered clients.
   - ClientController calls `initSharedMemory()`: obtains the new fd and size through control IPC, creates a SharedMemoryHandle, and notifies shared-memory observers.
   - Only after successful shared-memory initialization does it notify registered clients of RUNNING. If initialization fails, it returns without that notification.

**Critical implication**: Reactivation creates a new shared-memory backing object; the client library handles obtaining and mapping it. It does not automatically recreate removed server-side media pipelines. Old client-side fds/mappings are not invalidated merely by the server closing its references; shared ownership and OS references govern their lifetime. Applications must establish usable media sessions before resuming playback.

#### INACTIVE → ACTIVE Sequence

```plantuml
@startuml rialto-inactive-active-transition
'
' Rialto INACTIVE → ACTIVE Transition Sequence
'

title Rialto Session State: INACTIVE → ACTIVE Transition

autonumber
hide footbox

skinparam sequence {
    ArrowColor #333333
    ArrowFontColor #333333
    ArrowFontSize 11
    LifeLineBorderColor #666666
    LifeLineBackgroundColor #F7F7F7
    ParticipantBorderColor #333333
    ParticipantFontSize 12
    BoxBorderColor #999999
    GroupBorderColor #777777
    GroupBackgroundColor #FAFAFA
    GroupHeaderFontColor #333333
}

skinparam participant {
    BackgroundColor<<rialto>> #FFF3E0
    BackgroundColor<<service>> #E8F4FD
    BackgroundColor<<client>> #E0F2F1
}

participant "SessionServerManager" as Manager <<service>>
participant "PlaybackService" as Playback <<rialto>>
participant "CDMService" as CDM <<rialto>>
participant "SharedMemoryBuffer" as Shm <<rialto>>
participant "ServerManager" as SM <<service>>
participant "ControlService / Control IPC" as Control <<rialto>>
participant "ClientController" as Client
participant "Client MediaPipeline" as Pipeline
participant "Client SharedMemoryHandle" as ClientShm <<client>>

Manager -> Manager : setState(ACTIVE)
activate Manager

Manager -> Playback : switchToActive()
activate Playback

Playback -> Shm : createSharedMemoryBuffer()
activate Shm
Shm -> Shm : memfd_create()
Shm -> Shm : ftruncate(size)
Shm -> Shm : fcntl(F_ADD_SEALS)
Shm -> Shm : mmap(PROT_READ | PROT_WRITE)
deactivate Shm
Playback -> Playback : m_isActive = true

Playback --> Manager : success
deactivate Playback

Manager -> CDM : switchToActive()
activate CDM
CDM --> Manager : success
deactivate CDM

Manager -> SM : sendStateChangedEvent(ACTIVE)
opt State event sent successfully
    Manager -> Control : setApplicationState(RUNNING)
    Control ->> Client : ApplicationStateChangeEvent(RUNNING)
    Client -> Control : getSharedMemory(fd, size)
    Control --> Client : new buffer fd and size
    Client -> ClientShm : create SharedMemoryHandle(fd, size)
    activate ClientShm
    ClientShm -> ClientShm : constructor: mmap(PROT_READ | PROT_WRITE)
    opt mmap fails
        ClientShm -> ClientShm : close(fd); throw exception
    end
    deactivate ClientShm
    Client -> Client : notifySharedMemoryHandleObservers()
    opt Shared-memory initialization succeeds
        Client -> Pipeline : notifyApplicationState(RUNNING)
        Pipeline -> Pipeline : record RUNNING
    end
end
deactivate Manager

note over Client, Pipeline
  Library refreshes shared memory before RUNNING.
  Removed server pipelines are not restored.
end note

@enduml
```

## References to Code

| Component | File | Key Functions |
|---|---|---|
| AppManager | `entservices-appmanagers/AppManager/` | Lifecycle state management |
| LifecycleManager | `entservices-appmanagers/LifecycleManager/` | Lifecycle state transitions |
| RuntimeManager | `entservices-appmanagers/RuntimeManager/` | Runtime operations, RialtoConnector integration |
| RialtoConnector | `entservices-appmanagers/RuntimeManager/RialtoConnector.cpp` | `createAppSession()`, `suspendSession()`, `resumeSession()`, `deactivateSession()` |
| IServerManagerService | Rialto server service | Session lifecycle management |
| DobbySpecGenerator | `entservices-appmanagers/RuntimeManager/DobbySpecGenerator.cpp` | Rialto socket bind mount and `RIALTO_SOCKET_PATH` environment variable |
