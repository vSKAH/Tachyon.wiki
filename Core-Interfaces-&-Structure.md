# Core Interfaces & Structure

Tachyon provides a clean, decoupled API architecture where every major functionality is separated into specific services. 

All services are accessible via the main gateway: the `TachyonAPI` interface.

---

## 🚪 The Main Gateway

### `TachyonAPI<V>`
The central hub for the Tachyon ecosystem. You retrieve an instance of this interface using the Bukkit Services Manager.
* `getComponentRegistry()`: Retrieves the component registry.
* `getTachyonProfileRegistry()`: Retrieves the live player profiles.

* `getAuditService()`: Accesses the telemetry/auditing service.
* `getSnapshotService()`: Accesses the backup management service.
* `getPlayerDataService()`: Accesses the player data management service (pull or push profile).

* `tachyonCoreDisabling()`: A boolean indicating if the server is shutting down (useful to abort async tasks).

---

## 📦 Data Management

### `TachyonProfile`
Represents the live state of a player's data in the server's memory. It acts as a safety wrapper around raw Protobuf components.
* `getComponent(Class)`: Retrieve a specific Protobuf component (returns `null` if not found).
* `getComponent(Class, DefaultValue)`: Retrieve a component with a fallback value.
* `setComponent(Message)`: Overwrites a component and marks it as dirty.
* `updateComponent(Class, Consumer<Builder>)`: Convenience method to modify an existing component via its Builder and mark it as dirty.
* **Note:** Dirty components are automatically flushed to the backend on disconnect or via explicit gRPC save calls.

### `TachyonProfileRegistry`
Manages all currently loaded `TachyonProfile` instances.

* `getProfiles()`: Fetches loaded profiles.
* `getProfile(UUID)`: Fetches the loaded profile for a player.
* `profileIsLoaded(UUID)`: Checks if a player's data is fully downloaded from the backend.

### `ComponentRegistry<V>`
The dictionary bridging raw Protobuf data with concrete Java objects and User Interfaces.
* `registerComponent(Message)`: Registers a Protobuf descriptor.
* `registerComponent(Message, ComponentPreviewHandler)`: Registers a component with a UI handler for the Snapshot GUI.
* `unpack(Any)`: Resolves a dynamic Protobuf `Any` wrapper into a concrete Java message.

---

## 📡 Services

### `SnapshotService`
Handles point-in-time recoveries and database backups.
* `takeDatabaseSnapshot(...)`: Creates a **FULL** snapshot of the player's profile based on the database state.
* `takeComponentSnapshot(...)`: Creates a **SPECIFIC_COMPONENT** snapshot (highly optimized raw binary backup for targeted events).
* `getSnapshots(UUID)`: Retrieves the metadata history of a player's snapshots.
* `toggleSnapshotLocking(...)`: Locks/unlocks a snapshot to protect it from the automated S3 Archiver.

### `AuditService`
The core telemetry contract. Used to log actions for moderation or analytics.
* `log(UUID, Action, Details)`: A fire-and-forget method that asynchronously dispatches logs to the backend.

### `PlayerDataService` & `PlayerSessionService`
Internal gRPC synchronization services handling locking mechanisms, network heartbeats, and queue flushing.
* `tryPullProfile(UUID)`: Attempts to fetch and lock a player's document across the network.
* `pushProfile(TachyonProfile)`: Flushes all dirty components to the backend.