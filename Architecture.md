# 🏗️ Architecture

> 🌐 **Language / Langue :** **English** · [Français](../fr/Architecture)

Tachyon relies on a strict **separation of concerns**: your Minecraft servers stay light
and responsive, while all the heavy database and storage work happens in an isolated
backend microservice.

---

## The big picture

```mermaid
graph TB
    subgraph MC["🎮 Minecraft server (Spigot/Paper)"]
        Plugin["Your plugin"] -->|TachyonAPI&lt;V&gt;| Core["Tachyon-Core plugin"]
        Core --> Registry["ProfileRegistry<br/>(in-memory cache)"]
        Core --> RetryQ["Retry Queue"]
    end

    Core -->|gRPC streams| Service["Tachyon Microservice (Quarkus)"]

    subgraph BE["☁️ Backend"]
        Service --> Mongo[("MongoDB<br/>players · snapshots · audit")]
        Service --> S3["S3-compatible storage<br/>(archived snapshots)"]
    end

    Core -.->|Prometheus| Grafana["📊 Grafana / Prometheus"]
    Service -.->|/q/metrics| Grafana
    Service -.->|OTLP traces| Jaeger["🔍 Jaeger"]
```

---

## Module responsibilities

### `tachyon-service` — the backend
A standalone **Quarkus** application (the only place that touches a database):

- Exposes **gRPC** services: `PlayerDataService`, `PlayerSessionService`, `SnapshotService`, `AuditService`, `SystemService`.
- Persists profiles in **MongoDB** (`tachyon` database) with `majority` write concern + journaling for zero-data-loss guarantees.
- Handles **snapshots** (full + per-component) and the **S3 archiver** that offloads old snapshots.
- Exposes **Prometheus** metrics at `/q/metrics` and emits **OpenTelemetry** traces.

### `tachyon-api` — the contract
A small, dependency-free module containing only **interfaces, records and enums**. This is
what your plugin compiles against (`provided` scope). It never pulls in the backend.

### `tachyon-minecraft-plugin` — `Tachyon-Core`
The Spigot/Paper plugin that:

- Implements every `tachyon-api` interface.
- Registers `TachyonAPI<ItemStack>` into the **Bukkit Services Manager** so other plugins can fetch it.
- Owns the **in-memory profile cache**, the **auto-save task**, the **heartbeat task**, and the **retry queue**.
- Provides the `/snapshot` admin command and its GUI.

### `tachyon-libs` — the shaded runtime
Bundles Protobuf + gRPC, **relocated** to `tech.skworks.tachyon.libs.com.google.protobuf`
to avoid classpath clashes with other plugins. ⚠️ This relocation directly affects how you
write your plugin — see [Getting Started](Getting-Started#protobuf-relocation).

---

## Player connection lifecycle

This is the heart of Tachyon. Understanding it explains *when* data is available and *when*
it is saved.

```mermaid
sequenceDiagram
    participant P as Player
    participant MC as Tachyon-Core
    participant S as Backend
    participant DB as MongoDB

    P->>MC: AsyncPlayerPreLoginEvent
    MC->>S: PullProfile (acquire lock)
    S->>DB: read document + lock session
    DB-->>S: components
    S-->>MC: PullProfileResponse
    MC->>MC: buildProfile() → cache
    Note over MC: ProfileLoadedEvent fired
    MC-->>P: login allowed, data ready

    loop every 5s
        MC->>S: Heartbeat (keep session alive)
    end
    loop every 10s
        MC->>S: PushProfile (flush dirty components)
    end

    P->>MC: PlayerQuitEvent
    MC->>S: PushProfile (final flush of dirty)
    MC->>S: flush retry queue + unlock session
    MC->>MC: unloadProfile()
    Note over MC: ProfileUnloadedEvent fired
```

**Key guarantees:**

1. **Data-before-join** — the profile is pulled and locked during `AsyncPlayerPreLoginEvent`. If the pull fails after the configured retries, the player is kicked with a clear message (never joins with empty data).
2. **Cross-server lock** — while a player is on server A, their profile is locked. Server B can't load a stale copy, which is what prevents dupe glitches.
3. **No data loss on quit** — on disconnect, all *dirty* components are flushed, the retry queue is drained, then the session is unlocked.
4. **Login denied late?** — if the login is rejected *after* the profile was loaded (e.g. a whitelist plugin at `MONITOR`), Tachyon releases the lock and unloads the profile so it doesn't get stuck.

---

## The dirty / save model

Tachyon never writes to the database on every change — that would be far too chatty.
Instead it tracks which components are **dirty** (changed since the last save):

- `setComponent(...)` / `updateComponent(...)` → mutate in memory **and mark dirty**.
- An **auto-save task** flushes dirty components to the backend every `10s` (configurable, rate-limited per tick).
- On **disconnect**, a final `pushProfile(...)` flushes whatever is still dirty.

The dirty set acts as a **safety net**: even if an explicit save hasn't been confirmed yet,
the disconnect flush will catch it. See [Profiles & Components](Profiles-and-Components) for the full model.

---

## Resiliency: the retry queue

Network blip? Backend restart? DB timeout? Tachyon does not drop data. Failed gRPC
operations are pushed onto a **retry queue** and re-attempted once connectivity is restored.
Combined with MongoDB's `majority` write concern, this gives the **zero-data-loss**
guarantee Tachyon is built around.

---

## Observability

| Layer | Mechanism |
|---|---|
| Minecraft server | Custom Prometheus exporter (TPS, MSPT, profiles cached, gRPC latency, …) on the metrics port. |
| Backend | Micrometer → Prometheus at `/q/metrics`. |
| Tracing | OpenTelemetry / OTLP exported to Jaeger. |
| Dashboards | Ready-made Grafana boards for JVM, Minecraft performance and Tachyon internals. |

See [Configuration](Configuration) for the exact ports and tuning knobs.
