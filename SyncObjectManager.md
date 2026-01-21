# SyncObjectManager (Internal Class)

The `SyncObjectManager` class is responsible for managing all [SyncObject](SyncObject) instances in the scene.

> **Note:** This class is managed internally by DanNet. You typically don't need to interact with it directly.

---

## Overview

This internal class maintains a registry of all [SyncObject](SyncObject) components in the current scene and provides methods to query and filter these objects.

---

## Internal Methods

### GetSyncObjectByID

```csharp
internal static SyncObject GetSyncObjectByID(int id)
```

Retrieves a [SyncObject](SyncObject) by its unique ID.

**Returns:** The [SyncObject](SyncObject) with the specified ID, or `null` if not found.

---

### GetSyncObjectsOfCreator

```csharp
internal static IReadOnlyList<SyncObject> GetSyncObjectsOfCreator(string creatorID)
```

Retrieves all [SyncObject](SyncObject) instances created by a specific player.

**Returns:** A read-only list of [SyncObject](SyncObject) components belonging to the specified creator.

---

### GetForeignSyncObjects

```csharp
internal static IEnumerable<SyncObject> GetForeignSyncObjects()
```

Retrieves all [SyncObject](SyncObject) instances that do not belong to the local player.

**Returns:** An enumerable collection of foreign [SyncObject](SyncObject) components.

---

### GetMySyncObjects

```csharp
internal static IEnumerable<SyncObject> GetMySyncObjects()
```

Retrieves all [SyncObject](SyncObject) instances that belong to the local player.

**Returns:** An enumerable collection of local [SyncObject](SyncObject) components.

---

### Registry Management

| Method | Description |
|--------|-------------|
| `AddSyncObject(SyncObject)` | Adds a SyncObject to the registry (called on Start) |
| `RemoveSyncObject(SyncObject)` | Removes a SyncObject from the registry (called on Destroy) |
| `ClearSyncObjects()` | Clears all SyncObject references |
| `FetchAllSyncObjects()` | Scans the scene and rebuilds the registry |

---

## How It's Used Internally

```
┌─────────────────────────────────────────────────────────────┐
│                    SyncObjectManager                        │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   Registry                           │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │   │
│  │  │ SyncObj │  │ SyncObj │  │ SyncObj │  │ SyncObj │  │   │
│  │  │  ID: 1  │  │  ID: 2  │  │  ID: 3  │  │  ID: 4  │  │   │
│  │  │ (Mine)  │  │ (Mine)  │  │(Foreign)│  │(Foreign)│  │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  GetMySyncObjects()     → [ID: 1, ID: 2]                    │
│  GetForeignSyncObjects()→ [ID: 3, ID: 4]                    │
│  GetSyncObjectByID(3)   → SyncObject (ID: 3)                │
└─────────────────────────────────────────────────────────────┘
```

---

## Related

- [SyncObject](SyncObject) - The managed component type
- [StreamManager](StreamManager) - Uses this to find objects for streaming
- [DanNet](DanNet) - Main class orchestrating the system
