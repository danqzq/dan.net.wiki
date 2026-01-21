# TransformSync

The `TransformSync` class is a ready-to-use component that synchronizes the position and rotation of a `Transform` across all clients using the streaming system.

> **Note:** This component requires the [SyncObject](SyncObject) component to be attached to the same GameObject. It implements the [ISyncData](ISyncData) interface.

---

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `TargetPosition` | `Vector3` | Target position for interpolation (remote objects) |
| `TargetRotation` | `Quaternion` | Target rotation for interpolation (remote objects) |

---

## Inspector Settings

### Update Mode

Determines when the position and rotation are updated:

| Mode | Description |
|------|-------------|
| `Normal` | Updates in `Update()` (default) |
| `Fixed` | Updates in `FixedUpdate()` |
| `Late` | Updates in `LateUpdate()` |

> 💡 **Tip:** Use `Fixed` for physics-based objects and `Late` for camera-following objects.

### Sync Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Sync Position` | `bool` | `true` | Whether to sync position |
| `Sync Rotation` | `bool` | `true` | Whether to sync rotation |

### Smoothing Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `Smoothing` | `bool` | `true` | Enable smooth interpolation |
| `Lag Compensation Factor` | `float` | `10.0` | Interpolation aggressiveness |

> 💡 **Tip:** Smoothing reduces jittery movement by interpolating between received positions/rotations.

---

## Optimization

The component only sends data when changes exceed certain thresholds:

| Type | Threshold |
|------|-----------|
| Position | 0.01 units |
| Rotation | 1 degree |

This reduces network traffic by avoiding unnecessary updates for tiny movements.

---

## Behavior

### Local Objects (`IsMine = true`)
- Does not apply received data
- Allows local control of the transform
- Sends position/rotation data to other clients

### Remote Objects (`IsMine = false`)
- Receives position/rotation from network
- Smoothly interpolates to target values
- Does not send data

---

## Usage

Simply attach the `TransformSync` component to any networked GameObject:

1. Add a `SyncObject` component to your prefab
2. Add a `TransformSync` component
3. Configure sync and smoothing settings in the Inspector
4. Instantiate using `DanNet.Instantiate()`

```csharp
// In your spawn code
DanNet.Instantiate("PlayerPrefab", spawnPosition, Quaternion.identity);
```

---

## Custom Implementation

If you need more control, you can create your own transform sync by implementing [ISyncData](ISyncData):

```csharp
public class CustomTransformSync : MonoBehaviourDanNet, ISyncData
{
    public void OnDataSend(in SyncDataStream stream)
    {
        if (!syncObject.IsMine) return;
        stream.SendTransform(transform.position, transform.rotation);
    }
    
    public void OnDataRead(in SyncDataStream stream)
    {
        if (syncObject.IsMine) return;
        var data = stream.ReceiveTransform();
        transform.position = Vector3.Lerp(transform.position, data.Position, Time.deltaTime * 10f);
        transform.rotation = Quaternion.Slerp(transform.rotation, data.Rotation, Time.deltaTime * 10f);
    }
}
```

---

## Related

- [SyncObject](SyncObject) - Required component
- [ISyncData](ISyncData) - Interface implemented by TransformSync
- [SyncDataStream](SyncDataStream) - Stream class for data transfer
- [DanNetConfig](DanNetConfig) - Configure `dataSendRate`
