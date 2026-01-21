# DanNetConfig

`DanNetConfig` is a `ScriptableObject` configuration class for Dan.Net. It stores connection and streaming settings.

---

## Accessing the Config

### Via Unity Editor Menu

- **View Config:** `Tools > DanNet > Show Config`
- **Create Config:** `Tools > DanNet > Create Config`

### Via Resources

The config is stored at `Assets/Resources/DanNetConfig.asset`

---

## Properties

### Connection Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `serverUrl` | `string` | `"localhost:3000"` | URL of the Dan.Net server |
| `isSecure` | `bool` | `false` | Use secure connection (wss/https) |

### Stream Settings

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `dataSendRate` | `float` | `20` | Data send rate per second |

---

## Server URL Examples

| Environment | URL | Secure |
|-------------|-----|--------|
| Local Development | `localhost:3000` | `false` |
| LAN Testing | `192.168.1.100:3000` | `false` |
| Production (HTTP) | `game.example.com:3000` | `false` |
| Production (HTTPS) | `game.example.com:3000` | `true` |

---

## Connection Protocol

Based on the `isSecure` setting:

| Secure | WebSocket | HTTP |
|--------|-----------|------|
| `false` | `ws://` | `http://` |
| `true` | `wss://` | `https://` |

---

## Data Send Rate

The `dataSendRate` controls how often [ISyncData](ISyncData) components send their data:

| Rate | Updates/Second | Use Case |
|------|----------------|----------|
| `10` | 10 | Turn-based, low bandwidth |
| `20` | 20 | Standard (default) |
| `30` | 30 | Fast-paced games |
| `60` | 60 | Competitive, high precision |

> **Warning:** Higher rates increase bandwidth usage. Choose based on your game's requirements.

---

## Creating a Config via Code

```csharp
#if UNITY_EDITOR
[MenuItem("Tools/DanNet/Create Config")]
private static void CreateConfig()
{
    var config = ScriptableObject.CreateInstance<DanNetConfig>();
    AssetDatabase.CreateAsset(config, "Assets/Resources/DanNetConfig.asset");
    AssetDatabase.SaveAssets();
}
#endif
```

---

## Related

- [DanNet](DanNet) - Main class using this configuration
- [StreamManager](StreamManager) - Uses `dataSendRate` for streaming
- [ISyncData](ISyncData) - Data synchronized at `dataSendRate` frequency
