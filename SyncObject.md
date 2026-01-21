# SyncObject

The `SyncObject` class is a component that can be attached to a prefab to synchronize its properties across all clients.

> **Required:** This component is required for any GameObject that needs to be networked. It must be attached to prefabs that will be instantiated using `DanNet.Instantiate()`.

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `ID` | `int` | The unique identifier of the object (auto-assigned) |
| `IsMine` | `bool` | Returns `true` if the object belongs to the local player |

---

## Public Methods

### CallEvent

```csharp
public void CallEvent(string eventName, EventBehaviour eventBehaviour, params object[] args)
```

Calls a [DanNetEvent](DanNetEvent) on the object.

**Parameters:**
- `eventName` - The name of the event to call
- `eventBehaviour` - How the event should be handled
- `args` - Arguments to pass to the event handler

---

## EventBehaviour Enum

| Value | Description |
|-------|-------------|
| `Normal` | Event is executed locally first, then sent to other clients |
| `ServerSync` | Event is sent to server, which broadcasts to all clients |
| `Buffered` | Same as Normal, but buffered for new clients joining later |

---

## Usage Example

```csharp
public class PlayerController : MonoBehaviourDanNet
{
    public void TakeDamage(int amount)
    {
        // Call event on all clients
        syncObject.CallEvent(nameof(OnDamaged), EventBehaviour.Normal, amount);
    }
    
    [DanNetEvent]
    private void OnDamaged(int amount)
    {
        health -= amount;
    }
}
```

---

## Best Practices

1. **Use `nameof()`** for event names to avoid typos:
   ```csharp
   syncObject.CallEvent(nameof(OnPlayerMove), EventBehaviour.Normal, x, y);
   ```

2. **Check `IsMine`** before processing local input:
   ```csharp
   void Update()
   {
       if (!syncObject.IsMine) return;
       // Process local input
   }
   ```

---

## Related

- [MonoBehaviourDanNet](MonoBehaviourDanNet) - Base class providing `syncObject` access
- [DanNetEvent](DanNetEvent) - Attribute for event handlers
- [DanNet](DanNet) - `Instantiate()` and `Destroy()` methods
