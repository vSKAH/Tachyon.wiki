# ⏪ Snapshots & Backups

> 🌐 **Language / Langue :** **English** · [Français](../fr/Snapshots)

Snapshots are point-in-time backups of player data. Unlike a nightly full-database dump,
Tachyon lets you back up **a single component** for **a single player** — and restore it
later. This page covers the API, the admin command, and the storage lifecycle.

---

## Two kinds of snapshot

| | `takeDatabaseSnapshot` | `takeComponentSnapshot` |
|---|---|---|
| **Granularity** | `FULL` — every component on the player's document | `SPECIFIC_COMPONENT` — one component |
| **Source** | The **database** state | The **component instance you pass in** |
| **Payload** | JSON of the whole profile | Raw Zstd-compressed bytes |
| **Use for** | Bans, major manual backups, scheduled saves | Frequent, targeted safety backups (trades, rank changes) |

> ⚠️ **Critical:** `takeDatabaseSnapshot` snapshots what's **in the database**, *not* the
> live in-memory profile. If the player has unflushed dirty components, they won't be in the
> snapshot. Call `pushProfile(...)` first if you need the latest state (see
> [Profiles & Components](Profiles-and-Components#when-should-i-flush-manually)).

---

## Trigger types

Every snapshot records *why* it was created via `SnapshotTriggerType`:

```java
SnapshotTriggerType.SNAPSHOT_TRIGGER_MANUAL       // an admin/plugin asked for it
SnapshotTriggerType.SNAPSHOT_TRIGGER_SPIGOT_TASK  // a scheduled server task
SnapshotTriggerType.SNAPSHOT_TRIGGER_OTHER        // anything else
SnapshotTriggerType.SNAPSHOT_TRIGGER_UNSPECIFIED  // default / unknown
```

---

## Creating snapshots

### Full database snapshot
```java
tachyon.getSnapshotService()
    .takeDatabaseSnapshot(
        player.getUniqueId().toString(),
        "Pre-ban backup",
        SnapshotTriggerType.SNAPSHOT_TRIGGER_MANUAL)
    .whenComplete((v, ex) -> {
        if (ex != null) {
            getLogger().severe("Snapshot failed: " + ex.getMessage());
            return;
        }
        getLogger().info("Full snapshot stored.");
    });
```

### Component snapshot (recommended for risky operations)
Back up the **current** component right before mutating it, so you can roll back if the
operation goes wrong:

```java
public void performHighRiskTrade(Player player, TradeComponent newTradeData) {
    UUID id = player.getUniqueId();
    TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(id);
    if (profile == null) return;

    // 1. Capture the OLD state
    TradeComponent oldState = profile.getComponent(
        TradeComponent.class, TradeComponent.getDefaultInstance());

    // 2. Snapshot it, THEN apply the change
    tachyon.getSnapshotService()
        .takeComponentSnapshot(
            id.toString(),
            "Pre-trade safety backup",
            SnapshotTriggerType.SNAPSHOT_TRIGGER_MANUAL,
            oldState)
        .thenAccept(v -> {
            player.sendMessage("§aBackup done, completing trade...");
            profile.setComponent(newTradeData);
        });
}
```

---

## Listing & decoding snapshots

`getSnapshots(uuid)` returns **lightweight metadata only** (ids, timestamps, reasons,
granularity, lock state) — perfect for building a history list without downloading payloads:

```java
tachyon.getSnapshotService()
    .getSnapshots(playerUuid.toString())
    .thenAccept(response -> {
        for (SnapshotInfo info : response.getSnapshotsList()) {
            getLogger().info(info.getSnapshotId()
                + " | " + info.getGranularity()
                + " | " + info.getReason()
                + " | locked=" + info.getLocked());
        }
    });
```

To actually read the data, `decodeSnapshot(snapshotId)` downloads and decodes the payload.
The components come back as Protobuf `Any` objects, which you resolve through the
`ComponentRegistry`:

```java
tachyon.getSnapshotService()
    .decodeSnapshot(snapshotId)
    .thenAccept(response -> {
        response.getComponentsMap().forEach((name, any) -> {
            Message decoded = tachyon.getComponentRegistry().unpack(any);
            if (decoded instanceof CookieComponent cookies) {
                getLogger().info("Snapshot had " + cookies.getCookies() + " cookies");
            }
        });
    });
```

---

## Locking snapshots

The backend runs an **S3 archiver** that purges old snapshots from MongoDB (moving them to
S3 to save space). A **locked** snapshot is protected from this automation — use it to pin
forensically important backups:

```java
tachyon.getSnapshotService()
    .toggleSnapshotLocking(snapshotId, admin.getUniqueId().toString())
    .thenAccept(resp ->
        getLogger().info("Snapshot now locked = " + resp.getLockStatus()));
```

`toggleSnapshotLocking` **flips** the current state: it locks an unlocked snapshot and
unlocks a locked one.

---

## The `/snapshot` admin command

Tachyon-Core ships a built-in command (permission `tachyon.command.snapshot`):

| Command | Action |
|---|---|
| `/snapshot list <player>` | Opens the snapshot-history GUI for a player. |
| `/snapshot take full <player> [reason]` | Takes a FULL database snapshot. |
| `/snapshot take component <player> <component> [reason]` | Snapshots one component (tab-completes registered names). |

The GUI uses each component's registered `ComponentPreviewHandler` to render the decoded
data — which is exactly why you provide one at registration time.

---

## Storage lifecycle

```mermaid
graph LR
    Take["takeDatabaseSnapshot /<br/>takeComponentSnapshot"] --> Mongo[("MongoDB<br/>snapshots collection")]
    Mongo -->|aged out| Archiver["S3 Archiver job"]
    Archiver --> S3["S3-compatible storage"]
    Mongo -. locked = protected .-> Archiver
```

1. Snapshots are written to MongoDB.
2. The archiver periodically offloads old, **unlocked** snapshots to S3.
3. Locked snapshots stay put until you unlock them.

---

## Best practices

- **Prefer component snapshots** for high-frequency, targeted backups — they're tiny (Zstd) and cheap.
- **Flush before a full snapshot** if you need the latest in-memory state (`pushProfile`).
- **Lock** snapshots tied to investigations so the archiver can't reclaim them.
- Always provide a **clear `reason`** — it's what admins read in the history GUI.
