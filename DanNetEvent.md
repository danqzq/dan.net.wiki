# DanNetEvent

`DanNetEvent` is an attribute class used to define network event handlers. When applied to a method, that method will be invoked when the corresponding event is received from the network.

---

## Usage

The `[DanNetEvent]` attribute marks a method as a network event handler. The method name becomes the event identifier.

```csharp
using Dan.Net;

public class MyNetworkEvents : MonoBehaviourDanNet
{
    [DanNetEvent]
    private void OnPlayerMove(int xDirection, int yDirection)
    {
        // Handle player movement
        transform.Translate(xDirection, 0, yDirection);
    }
}
```

---

## Calling Events

To trigger an event, use the `CallEvent` method from [SyncObject](SyncObject):

```csharp
// Basic call
syncObject.CallEvent("OnPlayerMove", EventBehaviour.Normal, xDirection, yDirection);

// Recommended: Use nameof() to avoid typos
syncObject.CallEvent(nameof(OnPlayerMove), EventBehaviour.Normal, xDirection, yDirection);
```

---

## Event Behaviors

| Behavior | Description |
|----------|-------------|
| `Normal` | Execute locally first, then send to other clients |
| `ServerSync` | Send to server, which broadcasts to all clients |
| `Buffered` | Same as Normal, but replayed for new clients joining the room |

---

## Parameter Requirements

- Methods can have **any number of parameters**
- All parameter types must be **default-constructible** (serializable)
- Common supported types: `int`, `float`, `string`, `bool`, `Vector3`, `Quaternion`, etc.

---

## Complete Example

```csharp
using Dan.Net;
using UnityEngine;

public class PlayerCombat : MonoBehaviourDanNet
{
    [SerializeField] private int health = 100;
    
    public void Attack(Vector3 target)
    {
        // Only the local player can initiate attacks
        if (!syncObject.IsMine) return;
        
        // Send attack event to all clients
        syncObject.CallEvent(nameof(OnAttack), EventBehaviour.Normal, target);
    }
    
    [DanNetEvent]
    private void OnAttack(Vector3 target)
    {
        // This runs on all clients
        Debug.Log($"Player attacked at {target}");
        // Play attack animation, spawn effects, etc.
    }
    
    public void TakeDamage(int amount)
    {
        // Use ServerSync for authoritative damage
        syncObject.CallEvent(nameof(OnDamaged), EventBehaviour.ServerSync, amount);
    }
    
    [DanNetEvent]
    private void OnDamaged(int amount)
    {
        health -= amount;
        Debug.Log($"Took {amount} damage. Health: {health}");
    }
}
```

---

## Best Practices

1. **Use `nameof()`** for event names to enable refactoring and catch typos at compile time

2. **Validate on receiver** - Don't trust incoming data blindly:
   ```csharp
   [DanNetEvent]
   private void OnSetHealth(int value)
   {
       health = Mathf.Clamp(value, 0, maxHealth);
   }
   ```

3. **Use `ServerSync` for authoritative actions** like scoring, damage, or game state changes

4. **Use `Buffered` for persistent state** that new players need to see (e.g., placed objects)

---

## Related

- [SyncObject](SyncObject) - Component with `CallEvent` method
- [MonoBehaviourDanNet](MonoBehaviourDanNet) - Base class providing `syncObject` access
