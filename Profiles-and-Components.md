# 📦 Profiles & Components

> 🌐 **Language / Langue :** **English** · [Français](../fr/Profiles-and-Components)

This page explains Tachyon's data model in depth: what a **component** is, how a
**profile** holds them, and exactly *when* changes get persisted (the dirty/save model).
Master this and you'll never lose data or block the main thread.

---

## Components

A **component** is a single Protobuf `message`. Each one is an independent unit of player
data — cookies, an inventory, a rank, telemetry — stored and versioned separately.

```protobuf
message CookieComponent {
  int64 cookies = 1;
}
```

Why components instead of one giant blob?

- **Modularity** — each plugin owns its own components; they never collide.
- **Granular backups** — snapshot just an inventory before a trade, not the whole profile.
- **Cheap evolution** — add fields anytime; Protobuf keeps old data readable (just never reuse a field number).

Components are identified by their Protobuf descriptor:
- **full name** — `tech.skworks.tachyon.exampleplugin.components.CookieComponent`
- **short name** — `CookieComponent`

Both are usable for lookups via the `ComponentRegistry` and `getComponent(String)`.

> Every component must be **registered** at startup (see [Getting Started](Getting-Started#3-register-your-component)) so the registry can decode it.

---

## Profiles

A `TachyonProfile` is the **live, in-memory** representation of one player's data. It's
created during `AsyncPlayerPreLoginEvent` and cached until the player disconnects.

```java
TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(playerUuid);
if (profile == null) {
    // Not loaded (player offline, or still connecting). Always guard for this.
    return;
}
```

> `getProfile(...)` returns `null` if the profile isn't loaded. Guard every access.
> Inside normal gameplay (the player is online), it's safe; in async tasks or for offline
> players, always null-check.

---

## Reading components

There are three overloads, for three situations:

```java
// 1. With a fallback — never returns null. The idiomatic choice.
CookieComponent c = profile.getComponent(
    CookieComponent.class,
    CookieComponent.newBuilder().setCookies(0).build());

// 2. Nullable — when "absent" is meaningful to your logic.
CookieComponent maybe = profile.getComponent(CookieComponent.class);
if (maybe == null) { /* player has never earned a cookie */ }

// 3. By short name — useful for generic/admin tooling where you only have a String.
Message generic = profile.getComponent("CookieComponent");
```

---

## Writing components

Protobuf messages are **immutable** in Java, so you mutate through a builder. Tachyon
gives you two ways:

### `updateComponent` — the clean way
Reads the current value, hands you its builder, rebuilds, and marks dirty:

```java
profile.updateComponent(CookieComponent.class, (CookieComponent.Builder b) -> {
    b.setCookies(b.getCookies() + 1);
});
```

> ⚠️ `updateComponent` operates on the component **already in the profile**. If the player
> doesn't have it yet, seed it first with `setComponent(...)`.

### `setComponent` — overwrite wholesale
When you build the message yourself:

```java
CookieComponent fresh = CookieComponent.newBuilder().setCookies(100).build();
profile.setComponent(fresh); // overwrites + marks dirty
```

### Removing a component
```java
profile.removeComponent(CookieComponent.getDefaultInstance());
```
The component is marked for deletion and removed from the backend on the next flush.

---

## The dirty / save lifecycle

This is the most important concept in Tachyon. **Writing is a two-phase process:**

1. **Mutate in memory** (`setComponent` / `updateComponent` / `removeComponent`) → the
   component is added to the profile's **dirty set**. No network call happens yet.
2. **Flush** → dirty components are sent to the backend over gRPC and the dirty set is cleared.

```mermaid
graph LR
    A["updateComponent()<br/>setComponent()"] -->|marks dirty| D["Dirty set"]
    D -->|every 10s| AS["Auto-save task"]
    D -->|on disconnect| Q["Quit flush"]
    D -->|manual| P["pushProfile()"]
    AS --> BE["Backend / MongoDB"]
    Q --> BE
    P --> BE
```

**Flushes happen automatically:**

| Trigger | When |
|---|---|
| **Auto-save task** | Every `10s` (configurable), rate-limited per tick. |
| **Disconnect** | Final flush of all dirty components on `PlayerQuitEvent`. |
| **Manual** | `tachyon.getPlayerDataService().pushProfile(profile)` whenever you choose. |

Because the disconnect flush always runs, the dirty set is a **safety net**: even if an
auto-save cycle hasn't fired yet, nothing is lost when the player leaves.

### When should I flush manually?
Almost never — let auto-save do its job. Reach for `pushProfile(...)` only when you need a
**hard guarantee right now** (e.g. immediately before taking a database snapshot, since
snapshots read from the DB, not memory — see [Snapshots](Snapshots)):

```java
tachyon.getPlayerDataService()
    .pushProfile(profile)
    .thenRun(() -> {
        // dirty components are now persisted in MongoDB
    });
```

`hasPendingChanges()` tells you whether a flush would actually do anything:

```java
if (profile.hasPendingChanges()) {
    tachyon.getPlayerDataService().pushProfile(profile);
}
```

---

## Thread-safety

`TachyonProfile` is designed to be touched from the main thread during normal gameplay.
Reads and writes mutate in-memory state; the actual gRPC I/O is offloaded by Tachyon, so
your handlers stay non-blocking. When you operate on profiles from async tasks, treat
component reads/writes as you would any shared state and keep them short.

---

## Quick reference

```java
// Read
CookieComponent c = profile.getComponent(CookieComponent.class, DEFAULT);

// Increment
profile.updateComponent(CookieComponent.class, b -> b.setCookies(b.getCookies() + 1));

// Overwrite
profile.setComponent(CookieComponent.newBuilder().setCookies(0).build());

// Delete
profile.removeComponent(CookieComponent.getDefaultInstance());

// Persist now (rarely needed)
tachyon.getPlayerDataService().pushProfile(profile);
```
