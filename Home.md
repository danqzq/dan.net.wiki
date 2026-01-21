# Dan.Net Wiki

Welcome to the **Dan.Net** documentation! Dan.Net is a simple online multiplayer networking solution running on WebSockets, designed for Unity games. Its structure is inspired by the popular Photon Unity Networking (PUN) package.

**Latest Version:** v1.2

| Features | Description |
|:--------|:------------|
| Client-Server Architecture | Single server hosting multiple rooms with multiple clients |
| Event-based Networking | Easy communication between clients via events |
| Stream-based Networking | Real-time data transfer using binary streams |
| Cross-Platform | Built on WebSockets for universal compatibility |
| Open Source | MIT licensed for easy modification and integration |


---

## Try It Out

Check out the live demo at [danqzq.games](https://www.danqzq.games)

---

## Installation

### Via Unity Package Manager (Recommended)

Add the following git URL via Package Manager:

```
https://github.com/danqzq/dan.net.git?path=Assets/DanNet
```

### Manual Download

Download the latest release from the [Releases page](https://github.com/danqzq/dan.net/releases).

### Dependencies

- **Newtonsoft Json**: Add via git URL in Package Manager: `com.unity.nuget.newtonsoft-json`
- **Hybrid WebSocket**: Included - [Unity WebSocket WebGL](https://github.com/jirihybek/unity-websocket-webgl)
- **Main Thread Manager**: Modified version from Forge Networking (included)

---

## Quick Start

### 1. Server Setup

Download the Dan.Net server from the [Releases page](https://github.com/danqzq/dan.net/releases). The server listens on port `3000`.

### 2. Configure Connection

Enter your server IP/domain in `DanNetConfig`:
- Via Inspector: `Resources/DanNetConfig`
- Via Menu: `Tools > DanNet > Config`

### 3. Basic Implementation

```csharp
using Dan.Net;
using Dan.Net.Models;

public class NetworkManager : MonoBehaviour
{
    private void Awake()
    {
        DanNet.OnConnected += OnConnected;
        DanNet.OnDisconnected += OnDisconnected;
        DanNet.OnJoinedRoom += OnJoinedRoom;
        DanNet.OnRoomCreated += OnRoomCreated;
    }

    private void OnDestroy()
    {
        DanNet.OnConnected -= OnConnected;
        DanNet.OnDisconnected -= OnDisconnected;
        DanNet.OnJoinedRoom -= OnJoinedRoom;
        DanNet.OnRoomCreated -= OnRoomCreated;
    }

    private void OnConnected() => Debug.Log("Connected!");
    private void OnRoomCreated(Room room) => Debug.Log($"Room created: {room.name}");
    private void OnJoinedRoom(Room room) => Debug.Log($"Joined room: {room.name}");
    private void OnDisconnected() => Debug.Log("Disconnected");
}
```

### 4. Core Methods

```csharp
// Connect to server
DanNet.Connect();

// Create or join a room
DanNet.CreateOrJoinRoom("MyRoom", maxPlayers: 4);

// Join existing room
DanNet.JoinRoom("MyRoom");

// Leave room
DanNet.LeaveRoom();

// Spawn networked object
DanNet.Instantiate("PlayerPrefab", position, rotation);
```

---

## 📖 Documentation

### Core Components

| Component | Description |
|-----------|-------------|
| [DanNet](DanNet) | Main class for server connection, room management, and object synchronization |
| [Room](Room) | Represents a room with name, player count, and creator info |
| [SyncObject](SyncObject) | Component for networked GameObjects |
| [MonoBehaviourDanNet](MonoBehaviourDanNet) | Base class for networked scripts |
| [MonoBehaviourDanNetCallbacks](MonoBehaviourDanNetCallbacks) | Base class with automatic event subscription |
| [DanNetEvent](DanNetEvent) | Attribute for defining network event handlers |

### Stream-based Networking

| Component | Description |
|-----------|-------------|
| [ISyncData](ISyncData) | Interface for custom data synchronization |
| [SyncDataStream](SyncDataStream) | Handles streaming data transmission |
| [TransformSync](TransformSync) | Ready-to-use transform synchronization |

### Configuration & Internals

| Component | Description |
|-----------|-------------|
| [DanNetConfig](DanNetConfig) | Server URL, security, and stream settings |
| [StreamManager](StreamManager) | Internal class managing stream synchronization |
| [SyncObjectManager](SyncObjectManager) | Internal class managing SyncObject registry |

---

## Networking Approaches

### Event-based Networking

Best for **turn-based games** where message delays are acceptable.

```csharp
public class PlayerEvents : MonoBehaviourDanNet
{
    [DanNetEvent]
    private void OnPlayerMove(int x, int y)
    {
        // Handle movement
    }
    
    public void Move(int x, int y)
    {
        syncObject.CallEvent(nameof(OnPlayerMove), EventBehaviour.Normal, x, y);
    }
}
```

### Stream-based Networking

Best for **real-time games** requiring continuous synchronization.

```csharp
public class HealthSync : MonoBehaviourDanNet, ISyncData
{
    [SerializeField] private int _health;
    
    public void OnDataRead(in SyncDataStream stream)
    {
        var data = this.Receive(in stream, syncObject);
        if (data != null && data.Length >= 4)
            _health = System.BitConverter.ToInt32(data, 0);
    }
    
    public void OnDataSend(in SyncDataStream stream)
    {
        var data = System.BitConverter.GetBytes(_health);
        this.Send(in stream, data, syncObject);
    }
}
```

### Hybrid Networking

Combine both approaches for maximum flexibility!

---

## License

Dan.Net is licensed under the [MIT License](https://github.com/danqzq/dan.net/blob/main/LICENSE).

---

## Support

For feedback, questions, or bug reports:
- [Open an Issue](https://github.com/danqzq/dan.net/issues)
- [Email](mailto:dan@danqzq.games)

