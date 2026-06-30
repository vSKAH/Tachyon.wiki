# 🧩 Core Interfaces

> 🌐 **Language / Langue :** **English** · [Français](../fr/Core-Interfaces)

Tachyon exposes a clean, decoupled API. Every capability lives behind its own service, and
all of them are reached through a single gateway: **`TachyonAPI`**. This page is a quick
reference; the authoritative source is the **[JavaDoc](https://vskah.github.io/Tachyon/)**.

> All Protobuf types referenced below (`Message`, `Any`, …) come from the relocated package
> `tech.skworks.tachyon.libs.com.google.protobuf`.

---

## 🚪 The gateway — `TachyonAPI<V>`

The central hub. Obtain it from the Bukkit Services Manager. `V` is the **visual type**
used by the UI layer (`org.bukkit.inventory.ItemStack` on Spigot/Paper).

```java
RegisteredServiceProvider<TachyonAPI> rsp =
    getServer().getServicesManager().getRegistration(TachyonAPI.class);
TachyonAPI<ItemStack> tachyon = rsp.getProvider();
```

| Method | Returns | Purpose |
|---|---|---|
| `getTachyonProfileRegistry()` | `TachyonProfileRegistry` | Access live, cached player profiles. |
| `getComponentRegistry()` | `ComponentRegistry<V>` | Register components & resolve Protobuf types. |
| `getSystemService()` | `SystemService` | Low-level backend connectivity (ping). |
| `getAuditService()` | `AuditService` | Dispatch audit/telemetry logs. |
| `getSnapshotService()` | `SnapshotService` | Create, list, lock & decode snapshots. |
| `getPlayerSessionService()` | `PlayerSessionService` | Heartbeats & session unlocking. |
| `getPlayerDataService()` | `PlayerDataService` | Pull / push / flush raw profile data. |
| `getEventBus()` | `EventBus` | Subscribe to Tachyon events. |
| `tachyonCoreDisabling()` | `boolean` | `true` while the server is shutting down — abort async work. |

> **Best practice:** before starting any new async gRPC work, check
> `tachyon.tachyonCoreDisabling()`. If `true`, the server is stopping — don't enqueue new
> backend calls.

---

## 📦 Data management

### `TachyonProfile`
The live, in-memory state of one player's data. A safe wrapper around raw Protobuf components.

| Method | Description |
|---|---|
| `setComponent(T)` | Overwrite a component and mark it **dirty**. |
| `updateComponent(Class<T>, Consumer<B>)` | Mutate via the builder, then mark dirty. |
| `getComponent(Class<T>, T default)` | Get a component, or the fallback (never `null`). |
| `getComponent(Class<T>)` | Get a component, or `null`. |
| `getComponent(String shortName)` | Get a component by short name (e.g. `"CookieComponent"`). |
| `removeComponent(T defaultInstance)` | Mark a component for deletion. |
| `hasPendingChanges()` | `true` if any component is dirty or pending deletion. |
| `getUuid()` | The owner's UUID. |

See [Profiles & Components](Profiles-and-Components) for the dirty/save lifecycle.

### `TachyonProfileRegistry`
Manages all currently loaded profiles.

| Method | Description |
|---|---|
| `getProfile(UUID)` | The loaded profile, or `null`. |
| `getProfiles()` | All currently cached profiles. |
| `profileIsLoaded(UUID)` | Whether a player's data is fully loaded. |
| `unloadProfile(UUID[, reason])` | Remove a profile from cache (fires `ProfileUnloadedEvent`). |

### `ComponentRegistry<V>`
The dictionary bridging raw Protobuf bytes with concrete Java messages and UI handlers.

| Method | Description |
|---|---|
| `registerComponent(T default, ComponentPreviewHandler<V>)` | Register a component **with** a GUI preview. |
| `registerComponent(T default)` | Register a component **without** a preview. |
| `unpack(Any)` | Resolve a Protobuf `Any` to a concrete message (or `null`). |
| `unpackRawBytes(String fullName, byte[])` | Parse raw bytes by full descriptor name. |
| `componentFullNameRegistered(String)` / `componentShortNameRegistered(String)` | Membership checks. |
| `getComponentShortName(String fullName)` | Resolve short name from full name. |
| `getRegisteredComponentsFullNames()` / `...ShortsNames()` | All registered names. |
| `getPreviewHandler(String fullName)` | The UI handler for a component (or `null`). |
| `registeredCount()` | Number of registered components. |

### `ComponentPreviewHandler<T>`
Renders a component inside the `/snapshot` admin GUI.

| Method | Description |
|---|---|
| `buildComponentIcon()` | The icon representing this component in selection menus. |
| `buildComponentDataDisplay(C message)` | The detailed visual layout of the decoded data. |

---

## 📡 Services

### `SnapshotService`
Point-in-time backups & restores. Full reference: [Snapshots](Snapshots).

| Method | Description |
|---|---|
| `takeDatabaseSnapshot(uuid, reason, trigger)` | **FULL** snapshot from the *database* state. |
| `takeComponentSnapshot(uuid, reason, trigger, component)` | **Per-component** snapshot (Zstd-compressed). |
| `toggleSnapshotLocking(snapshotId, executorId)` | Lock/unlock a snapshot to protect it from the S3 archiver. |
| `getSnapshots(uuid)` | Lightweight metadata history (no payloads). |
| `decodeSnapshot(snapshotId)` | Download & decode a snapshot's actual data. |

All methods return a `CompletableFuture`.

### `AuditService`
Structured, fire-and-forget logging.

```java
void log(String uuid, String action, String details);
```

Logs are buffered and dispatched asynchronously in batches — calling this never blocks the
main thread.

### `PlayerDataService`
Raw profile synchronisation (mostly used internally, but available to you).

| Method | Description |
|---|---|
| `tryPullProfile(UUID)` | Fetch **and lock** a player's document across the network. |
| `pushProfile(TachyonProfile)` | Flush all dirty components now → `CompletableFuture<Void>`. |
| `flushQueueForPlayer(UUID)` | Aggressively drain the retry queue for one player. |

### `PlayerSessionService`
Cross-server session management.

| Method | Description |
|---|---|
| `sendHeartBeats(Collection<TachyonProfile>, boolean log)` | Keep sessions alive. |
| `unlockPlayerProfile(UUID, playerName)` | Release a network lock (prevents stuck sessions). |

### `SystemService`
```java
CompletableFuture<Boolean> pingBackend();
```
Checks backend reachability.

---

## 🔔 Events — `EventBus<O>`

Lock-free, asynchronous event dispatch. `O` is the owner type (your plugin). Full
reference: [Events](Events).

| Method | Description |
|---|---|
| `register(O owner, Class<T> eventClass, Consumer<T> handler)` | Subscribe to an event. |
| `unregister(O owner, Class<T> eventClass, Consumer<T> handler)` | Remove one handler. |
| `unregisterAll(O owner)` | Remove all of an owner's handlers (call in `onDisable`). |
| `post(T event)` | Dispatch an event. |

Built-in events: `ProfileLoadedEvent`, `ProfileUnloadedEvent`.
