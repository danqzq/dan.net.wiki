# ISyncData

`ISyncData` is an interface that provides methods for reading and sending synchronized data. This interface is used by the streaming system to synchronize data across all clients at a high frequency.

> **Note:** This component requires the [SyncObject](SyncObject) component to be attached to the same GameObject.

---

## Methods

### OnDataRead

```csharp
void OnDataRead(in SyncDataStream stream)
```

Called when synchronized data is received from the network. The `stream` parameter contains the data sent from other clients.

**Parameters:**
- `stream` ([SyncDataStream](SyncDataStream)): The stream containing received data. Passed by reference (`in`) for performance.

### OnDataSend

```csharp
void OnDataSend(in SyncDataStream stream)
```

Called when it's time to send synchronized data to the network. Use the `stream` parameter to send your data.

**Parameters:**
- `stream` ([SyncDataStream](SyncDataStream)): The stream to send data through. Passed by reference (`in`) for performance.

---

## Usage Example

```csharp
using Dan.Net;
using UnityEngine;

[RequireComponent(typeof(SyncObject))]
public class HealthSyncComponent : MonoBehaviourDanNet, ISyncData
{
    [SerializeField] private int _health = 100;
    
    // Called when synchronized data is received
    public void OnDataRead(in SyncDataStream stream)
    {
        var data = this.Receive(in stream, syncObject);
        if (data != null && data.Length >= 4) // int requires 4 bytes
        {
            _health = System.BitConverter.ToInt32(data, 0);
        }
    }
    
    // Called when synchronized data is to be sent
    public void OnDataSend(in SyncDataStream stream)
    {
        var data = System.BitConverter.GetBytes(_health);
        this.Send(in stream, data, syncObject);
    }
}
```

---

## Advanced Example: Multiple Values

```csharp
public class PlayerStats : MonoBehaviourDanNet, ISyncData
{
    [SerializeField] private int health;
    [SerializeField] private int mana;
    [SerializeField] private float stamina;
    
    public void OnDataRead(in SyncDataStream stream)
    {
        var data = this.Receive(in stream, syncObject);
        if (data == null || data.Length < 12) return; // 4 + 4 + 4 bytes
        
        int offset = 0;
        health = BitConverter.ToInt32(data, offset); offset += 4;
        mana = BitConverter.ToInt32(data, offset); offset += 4;
        stamina = BitConverter.ToSingle(data, offset);
    }
    
    public void OnDataSend(in SyncDataStream stream)
    {
        byte[] data = new byte[12];
        int offset = 0;
        
        Buffer.BlockCopy(BitConverter.GetBytes(health), 0, data, offset, 4); offset += 4;
        Buffer.BlockCopy(BitConverter.GetBytes(mana), 0, data, offset, 4); offset += 4;
        Buffer.BlockCopy(BitConverter.GetBytes(stamina), 0, data, offset, 4);
        
        this.Send(in stream, data, syncObject);
    }
}
```

---

## When to Use ISyncData vs DanNetEvent

| Use Case | Recommended Approach |
|----------|---------------------|
| Continuous position/rotation sync | `ISyncData` (stream) |
| Player health that changes frequently | `ISyncData` (stream) |
| Discrete actions (attack, jump) | [DanNetEvent](DanNetEvent) |
| One-time state changes | [DanNetEvent](DanNetEvent) |
| Turn-based game moves | [DanNetEvent](DanNetEvent) |

---

## Related

- [SyncDataStream](SyncDataStream) - The stream class for sending/receiving data
- [TransformSync](TransformSync) - Complete implementation example
- [StreamManager](StreamManager) - Internal class managing stream synchronization
- [DanNetConfig](DanNetConfig) - Configure `dataSendRate`
