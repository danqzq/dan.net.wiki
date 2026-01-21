# MonoBehaviourDanNetCallbacks

`MonoBehaviourDanNetCallbacks` is an abstract base class that extends [MonoBehaviourDanNet](MonoBehaviourDanNet) and automatically subscribes to DanNet connection and room events.

---

## Overview

This class simplifies handling DanNet events by automatically subscribing to events in `Awake()` and unsubscribing in `OnDestroy()`. Instead of manually managing event subscriptions, you can simply override the callback methods.

---

## Virtual Methods

Override these methods to handle network events:

| Method | Description |
|--------|-------------|
| `OnConnected()` | Called when connected to the DanNet server |
| `OnDisconnected()` | Called when disconnected from the DanNet server |
| `OnRoomCreated(Room room)` | Called when a room is successfully created |
| `OnJoinedRoom(Room room)` | Called when the player joins a room |

---

## Important Notes

> **Warning:** This class uses `Awake()` and `OnDestroy()` Unity events. If you override them, make sure to call the base methods:

```csharp
protected override void Awake()
{
    base.Awake(); // Important!
    // Your code
}

protected override void OnDestroy()
{
    base.OnDestroy(); // Important!
    // Your code
}
```

---

## Usage Example

```csharp
using Dan.Net;
using Dan.Net.Models;

public class NetworkManager : MonoBehaviourDanNetCallbacks
{
    protected override void OnConnected()
    {
        Debug.Log("Connected to DanNet server!");
        DanNet.CreateOrJoinRoom("Lobby", 10);
    }
    
    protected override void OnJoinedRoom(Room room)
    {
        Debug.Log($"Joined room: {room.name}");
        Debug.Log($"Players: {room.currentPlayers}/{room.maxPlayers}");
    }
    
    protected override void OnRoomCreated(Room room)
    {
        Debug.Log($"Created room: {room.name}");
    }
    
    protected override void OnDisconnected()
    {
        Debug.Log("Disconnected from server");
        // Handle disconnection (e.g., return to main menu)
    }
}
```

---

## Comparison with Manual Subscription

### Using MonoBehaviourDanNetCallbacks (Recommended)

```csharp
public class NetworkManager : MonoBehaviourDanNetCallbacks
{
    protected override void OnConnected() => Debug.Log("Connected!");
    protected override void OnDisconnected() => Debug.Log("Disconnected!");
}
```

### Manual Event Subscription

```csharp
public class NetworkManager : MonoBehaviour
{
    void Awake()
    {
        DanNet.OnConnected += OnConnected;
        DanNet.OnDisconnected += OnDisconnected;
    }
    
    void OnDestroy()
    {
        DanNet.OnConnected -= OnConnected;
        DanNet.OnDisconnected -= OnDisconnected;
    }
    
    void OnConnected() => Debug.Log("Connected!");
    void OnDisconnected() => Debug.Log("Disconnected!");
}
```

---

## Related

- [MonoBehaviourDanNet](MonoBehaviourDanNet) - Parent class
- [DanNet](DanNet) - Main class with connection events
- [Room](Room) - Room information passed to callbacks
