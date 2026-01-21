# DanNet (Main Class)

The `DanNet` class is the main entry point for the Dan.Net package. It provides methods to connect to the server, manage rooms, and synchronize objects across the network.

---

## Events

### Connection Events

| Event | Description |
|-------|-------------|
| `OnConnected` | Invoked when a connection to the server is established |
| `OnDisconnected` | Invoked when disconnected from the server |

### Room Events

| Event | Description |
|-------|-------------|
| `OnRoomCreated` | Invoked when a [Room](Room) is successfully created |
| `OnJoinedRoom` | Invoked when a player successfully joins a [Room](Room) |

---

## Properties

### Connection Properties

| Property | Type | Description |
|----------|------|-------------|
| `IsConnected` | `bool` | Returns `true` if connected to the DanNet server |

### Room Properties

| Property | Type | Description |
|----------|------|-------------|
| `CurrentRoom` | [Room](Room) | The current room info, `null` when not in a room |
| `IsMasterClient` | `bool` | Returns `true` if the player is the room creator |

### Configuration Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `IsStreamEnabled` | `bool` | `true` | Toggles streaming |
| `IsLoggingEnabled` | `bool` | `true` | Enables server message logging |
| `Ping` | `long` | - | Current network ping in milliseconds |
| `RandomPlayerNamePrefix` | `string` | `"Player_"` | Prefix for random player names |

---

## Public Methods

### Connection

```csharp
public static void Connect(string username = null)
```

Attempts to connect to the DanNet server. If no username is provided, a random one is generated.

**Example:**
```csharp
DanNet.Connect("PlayerOne");
// or
DanNet.Connect(); // Uses random name with prefix
```

---

### Object Synchronization

#### Instantiate

```csharp
public static void Instantiate(string prefabName, Vector3 position, Quaternion rotation)
```

Spawns a networked prefab at the specified position and rotation.

> **Note:** The prefab must have a `SyncObject` component attached.

**Example:**
```csharp
DanNet.Instantiate("PlayerPrefab", Vector3.zero, Quaternion.identity);
```

#### Destroy

```csharp
public static void Destroy(GameObject gameObject)
```

Destroys a networked prefab instance.

**Example:**
```csharp
DanNet.Destroy(playerObject);
```

---

### Room Management

#### CreateRoom

```csharp
public static void CreateRoom(string roomName, int maxPlayers = 2)
```

Creates a new room on the server.

#### JoinRoom

```csharp
public static void JoinRoom(string roomName)
```

Joins an existing room by name.

#### CreateOrJoinRoom

```csharp
public static void CreateOrJoinRoom(string roomName, int maxPlayers = 2)
```

Creates a room if none exists with the given name; otherwise, joins the existing one.

#### GetRoomList

```csharp
public static void GetRoomList(System.Action<List<Room>> roomsCallback)
```

Retrieves the list of available rooms and invokes a callback with the results.

**Example:**
```csharp
DanNet.GetRoomList(rooms => {
    foreach (var room in rooms)
        Debug.Log($"Room: {room.name} ({room.currentPlayers}/{room.maxPlayers})");
});
```

#### LeaveRoom

```csharp
public static void LeaveRoom()
```

Leaves the current room.

#### Disconnect

```csharp
public static void Disconnect()
```

Disconnects from the server and leaves any active room.

---

## Logging

Enable logging to track errors and events:

```csharp
DanNet.IsLoggingEnabled = true;
```

---

## Internal Methods

These methods are used internally by the Dan.Net system:

| Method | Description |
|--------|-------------|
| `Send(DanNetEvent, EventBehaviour)` | Sends an event with specified behavior |
| `SendStream(SyncDataStream)` | Sends synchronized stream data |
| `OnWebSocketMessage(byte[])` | Processes incoming WebSocket messages |

---

## Internal Event Handlers

| Handler | Description |
|---------|-------------|
| `OnSceneLoaded` | Synchronizes objects when a new scene is loaded |
| `OnInstantiateMessage` | Handles networked object instantiation |
| `OnDestroyMessage` | Processes object destruction |
| `OnUpdateRoomMessage` | Updates room information |
| `OnStreamMessage` | Handles streaming synchronization |
