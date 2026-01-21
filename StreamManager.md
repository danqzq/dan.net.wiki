# StreamManager (Internal Class)

The `StreamManager` is an internal class that manages the synchronization of data across all clients using the stream-based networking system.

> ℹ️ **Note:** This class is managed internally by DanNet. You don't need to interact with it directly - implement [ISyncData](ISyncData) on your components instead.

---

## Overview

The `StreamManager` automatically handles sending and receiving stream data for all [SyncObject](SyncObject) components that implement the [ISyncData](ISyncData) interface. It operates at a frequency defined by the `dataSendRate` setting in [DanNetConfig](DanNetConfig).

---

## How It Works

### Data Flow Diagram

```
┌─────────────────┐      ┌───────────────┐      ┌─────────────────┐
│  Local Objects  │ ───▶ │ StreamManager │ ───▶ │     Server      │
│   (ISyncData)   │      │   (sending)   │      │                 │
└─────────────────┘      └───────────────┘      └────────┬────────┘
                                                         │
                                                         ▼
┌─────────────────┐      ┌───────────────┐      ┌─────────────────┐
│ Remote Objects  │ ◀─── │ StreamManager │ ◀─── │  Other Clients  │
│   (ISyncData)   │      │  (receiving)  │      │                 │
└─────────────────┘      └───────────────┘      └─────────────────┘
```

---

## Internal Functionality

### Data Sending

1. The manager periodically invokes `OnDataSend()` on all [ISyncData](ISyncData) components belonging to the local player's objects
2. The collected data is packaged into a single stream packet
3. The packet is sent to the server

### Data Receiving

1. When stream data is received from the server, the manager parses the packet
2. Data is distributed to foreign (non-local) [SyncObject](SyncObject) components
3. Each component's `OnDataRead()` method is invoked with the relevant data

---

## Configuration

The send rate is controlled by `dataSendRate` in [DanNetConfig](DanNetConfig):

| Setting | Default | Description |
|---------|---------|-------------|
| `dataSendRate` | `20` | Times per second data is sent |

---

## Related

- [ISyncData](ISyncData) - Interface to implement for custom streaming
- [SyncDataStream](SyncDataStream) - Stream class for reading/writing data
- [DanNetConfig](DanNetConfig) - Configuration including send rate
- [SyncObjectManager](SyncObjectManager) - Manages SyncObject registry
