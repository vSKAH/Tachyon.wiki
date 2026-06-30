# 🧪 Advanced Examples

> 🌐 **Language / Langue :** **English** · [Français](../fr/Advanced-Examples)

Real-world recipes that combine Tachyon's features. They assume you've read
[Getting Started](Getting-Started) and [Profiles & Components](Profiles-and-Components).

---

## 1. Safe trade with a rollback point

Snapshot a component **before** a risky operation so you can recover if it goes wrong.

```java
public void performHighRiskTrade(Player player, TradeComponent updatedData) {
    UUID id = player.getUniqueId();
    TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(id);
    if (profile == null) return;

    // Snapshot the CURRENT state first
    TradeComponent oldState = profile.getComponent(
        TradeComponent.class, TradeComponent.getDefaultInstance());

    tachyon.getSnapshotService()
        .takeComponentSnapshot(id.toString(), "Pre-trade safety backup",
            SnapshotTriggerType.SNAPSHOT_TRIGGER_MANUAL, oldState)
        .thenAccept(v -> {
            player.sendMessage("§aBackup successful! Completing trade...");
            profile.setComponent(updatedData); // only now mutate
        })
        .exceptionally(ex -> {
            player.sendMessage("§cBackup failed — trade cancelled.");
            return null;
        });
}
```

---

## 2. Atomic increments with `updateComponent`

*Protobuf messages are immutable. `updateComponent` is the clean, correct way to mutate one —
it reads, gives you the builder, rebuilds, and marks it dirty in one shot.

```java
public void addExperience(Player player, long xp) {
    TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(player.getUniqueId());
    if (profile == null) return;

    profile.updateComponent(ExperienceComponent.class, (ExperienceComponent.Builder b) -> {
        b.setExperience(b.getExperience() + xp);
        b.setLastUpdated(System.currentTimeMillis());
    });
}
```

> If the player might not have the component yet, seed it first with `setComponent(...)`,
> since `updateComponent` mutates the *existing* value.

---

## 3. Audit critical actions

`AuditService.log(...)` is fire-and-forget and batched — call it liberally on the main
thread without performance worries.

```java
public void onPlayerBuyItem(Player player, String item, double price) {
    // ... economy logic ...
    tachyon.getAuditService().log(
        player.getUniqueId().toString(),
        "ECONOMY_PURCHASE",
        "Bought " + item + " for $" + price);
}
```

Use a consistent vocabulary for the `action` field (`TRADE_ACCEPT`, `ITEM_DROP`,
`FLAG_TRIGGERED`, …) so the logs are easy to query later.

---

## 4. Seed defaults when a profile loads

Instead of defaulting on every read, initialise missing components once, at load time, via
the [event bus](Events).

```java
tachyon.getEventBus().register(this, ProfileLoadedEvent.class, event -> {
    TachyonProfile profile = event.profile();
    if (profile.getComponent(CookieComponent.class) == null) {
        profile.setComponent(CookieComponent.newBuilder().setCookies(0).build());
    }
});
```

---

## 5. Register a backend-only component (no GUI)

Telemetry or hidden flags that admins never need to see in the snapshot GUI can be
registered without a `ComponentPreviewHandler`. They still sync over gRPC like any other
component.

```java
tachyon.getComponentRegistry()
    .registerComponent(InternalTelemetryComponent.getDefaultInstance());
```

They simply won't appear (or be clickable) in the `/snapshot` GUI.

---

## 6. Force-persist before a hard guarantee

Auto-save handles persistence for you, but sometimes you need the data in MongoDB **right
now** — for example, just before a FULL database snapshot (which reads from the DB, not
memory).

```java
public void backupNow(Player player) {
    UUID id = player.getUniqueId();
    TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(id);
    if (profile == null) return;

    CompletableFuture<Void> flush = profile.hasPendingChanges()
        ? tachyon.getPlayerDataService().pushProfile(profile)
        : CompletableFuture.completedFuture(null);

    flush.thenCompose(v -> tachyon.getSnapshotService()
            .takeDatabaseSnapshot(id.toString(), "Manual full backup",
                SnapshotTriggerType.SNAPSHOT_TRIGGER_MANUAL))
        .whenComplete((v, ex) ->
            player.sendMessage(ex == null ? "§aBacked up!" : "§cBackup failed."));
}
```

---

## 7. Restore a component from a snapshot

Combine `getSnapshots` → `decodeSnapshot` → `ComponentRegistry.unpack` → `setComponent`.

```java
public void restoreLatestCookies(UUID playerUuid) {
    SnapshotService snapshots = tachyon.getSnapshotService();

    snapshots.getSnapshots(playerUuid.toString()).thenCompose(list -> {
        // pick the most recent snapshot (metadata is lightweight)
        SnapshotInfo latest = list.getSnapshotsList().stream()
            .max(Comparator.comparingLong(SnapshotInfo::getTimestamp))
            .orElseThrow();
        return snapshots.decodeSnapshot(latest.getSnapshotId());
    }).thenAccept(decoded -> {
        decoded.getComponentsMap().values().forEach(any -> {
            Message msg = tachyon.getComponentRegistry().unpack(any);
            if (msg instanceof CookieComponent cookies) {
                TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(playerUuid);
                if (profile != null) profile.setComponent(cookies); // restores + marks dirty
            }
        });
    });
}
```

---

## 8. Abort async work during shutdown

When the server stops, don't enqueue new backend calls — they'll hang or fail. Guard with
`tachyonCoreDisabling()`.

```java
public void scheduledBackgroundSave(TachyonProfile profile) {
    if (tachyon.tachyonCoreDisabling()) return; // server stopping — bail out
    if (profile.hasPendingChanges()) {
        tachyon.getPlayerDataService().pushProfile(profile);
    }
}
```

---

## 9. Cross-plugin communication via custom events

Let other plugins react to your domain events without a compile-time dependency.

```java
public record RankUpEvent(UUID player, String newRank) implements TachyonEvent {}

// Publisher
tachyon.getEventBus().post(new RankUpEvent(player.getUniqueId(), "VIP"));

// Subscriber (in any plugin)
tachyon.getEventBus().register(this, RankUpEvent.class, e ->
    Bukkit.getScheduler().runTask(this, () ->
        Bukkit.broadcastMessage("§6" + e.player() + " is now " + e.newRank() + "!")));
```
