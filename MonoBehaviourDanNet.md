# MonoBehaviourDanNet

`MonoBehaviourDanNet` is a base class for all Dan.Net script components. It provides access to the `SyncObject` component and a foundation for networked behavior.

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `syncObject` | [SyncObject](SyncObject) | The SyncObject component attached to the game object |

> **Note:** The `syncObject` field is automatically assigned when the script component is added to a game object.

---

## Important Notes

> **Warning:** `Awake()` and `OnValidate()` Unity Events are in use in this class. If you override them, make sure to call the base method:

```csharp
public class MyNetworkedClass : MonoBehaviourDanNet
{
    protected override void Awake()
    {
        base.Awake(); // Important!
        // Your initialization code
    }
}
```

---

## Usage Example

```csharp
using Dan.Net;

public class PlayerController : MonoBehaviourDanNet
{
    void Update()
    {
        if (!syncObject.IsMine) return;
        
        // Handle local player input
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");
        
        if (horizontal != 0 || vertical != 0)
        {
            syncObject.CallEvent(nameof(OnMove), EventBehaviour.Normal, horizontal, vertical);
        }
    }
    
    [DanNetEvent]
    private void OnMove(float horizontal, float vertical)
    {
        transform.Translate(new Vector3(horizontal, 0, vertical) * Time.deltaTime);
    }
}
```

---

## Related

- [SyncObject](SyncObject) - The component accessed via `syncObject`
- [MonoBehaviourDanNetCallbacks](MonoBehaviourDanNetCallbacks) - Extended version with automatic event subscription
- [DanNetEvent](DanNetEvent) - Attribute for defining network events
