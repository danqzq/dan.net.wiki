# SyncDataStream

The `SyncDataStream` class handles the currently streaming data. [SyncObject](SyncObject) components can send and receive data using this class by implementing the [ISyncData](ISyncData) interface.

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `ViewingId` | `int` | ID of the object currently receiving data (internal use) |
| `SendingId` | `int` | ID of the object currently sending data (internal use) |

---

## Public Methods

### Transform Synchronization

#### SendTransform

```csharp
void SendTransform(Vector3? position, Quaternion? rotation)
```

Sends transform data (position and/or rotation) for the current object.

**Parameters:**
- `position` (`Vector3?`): The position to send, or `null` to skip position sync
- `rotation` (`Quaternion?`): The rotation to send, or `null` to skip rotation sync

**Example:**
```csharp
// Send both position and rotation
stream.SendTransform(transform.position, transform.rotation);

// Send only position
stream.SendTransform(transform.position, null);

// Send only rotation
stream.SendTransform(null, transform.rotation);
```

#### ReceiveTransform

```csharp
TransformData ReceiveTransform()
```

Receives transform data for the viewing object.

**Returns:** `TransformData` structure containing position and rotation information.

---

### Custom Data Synchronization

#### Send

```csharp
void Send(byte[] customData)
```

Sends custom binary data for the current object.

**Parameters:**
- `customData` (`byte[]`): The custom data to send as a byte array

#### Receive

```csharp
byte[] Receive()
```

Receives custom data for the viewing object.

**Returns:** `byte[]` containing the custom data, or `null` if no data is available.

---

## Usage Examples

### Basic Transform Sync

```csharp
public class MovementSync : MonoBehaviourDanNet, ISyncData
{
    public void OnDataSend(in SyncDataStream stream)
    {
        stream.SendTransform(transform.position, transform.rotation);
    }
    
    public void OnDataRead(in SyncDataStream stream)
    {
        var data = stream.ReceiveTransform();
        transform.position = data.Position;
        transform.rotation = data.Rotation;
    }
}
```

### Custom Data Sync

```csharp
public class ScoreSync : MonoBehaviourDanNet, ISyncData
{
    private int score;
    
    public void OnDataSend(in SyncDataStream stream)
    {
        stream.Send(BitConverter.GetBytes(score));
    }
    
    public void OnDataRead(in SyncDataStream stream)
    {
        var data = stream.Receive();
        if (data != null && data.Length >= 4)
        {
            score = BitConverter.ToInt32(data, 0);
        }
    }
}
```

---

## Notes

- The streaming system automatically manages `SendingId` and `ViewingId` properties
- Data is sent at the frequency defined by `dataSendRate` in [DanNetConfig](DanNetConfig)
- Use the [TransformSync](TransformSync) component for ready-to-use transform synchronization

---

## Related

- [ISyncData](ISyncData) - Interface for implementing custom sync
- [TransformSync](TransformSync) - Built-in transform synchronization
- [StreamManager](StreamManager) - Internal stream management
