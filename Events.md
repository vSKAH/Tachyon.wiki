# 🔔 Events

> 🌐 **Language / Langue :** **English** · [Français](../fr/Events)

Tachyon ships its own **asynchronous event bus**, separate from Bukkit's. It's how you run
code at key moments in a profile's lifecycle — most importantly, **when a profile is fully
loaded** and **when it's unloaded**.

> Why a separate bus? Profiles load during `AsyncPlayerPreLoginEvent`, *before* a Bukkit
> `Player` object exists. Tachyon's bus lets you react at exactly the right time, with the
> profile already in hand, on a dedicated lock-free thread pool that never touches the main thread.

---

## The `EventBus<O>` contract

`O` is the **owner** type — your plugin instance. The owner is used to group subscriptions
so you can tear them all down at once in `onDisable`.

```java
<T extends TachyonEvent> void register(O owner, Class<T> eventClass, Consumer<T> handler);
<T extends TachyonEvent> void unregister(O owner, Class<T> eventClass, Consumer<T> handler);
void unregisterAll(O owner);
<T extends TachyonEvent> void post(T event);
```

| Method | Purpose |
|---|---|
| `register` | Subscribe a handler to an event type. |
| `unregister` | Remove a single handler. |
| `unregisterAll` | Remove every handler owned by `owner` — call this in `onDisable`. |
| `post` | Dispatch an event to all registered handlers. |

All `TachyonEvent`s are dispatched **asynchronously** on Tachyon's own thread pool.

---

## Built-in events

### `ProfileLoadedEvent`
Fired once a player's profile has been pulled from the backend, unpacked, and cached.

```java
public record ProfileLoadedEvent(UUID playerUuid, TachyonProfile profile)
        implements TachyonEvent {}
```

### `ProfileUnloadedEvent`
Fired when a profile is removed from the cache (disconnect, login denied, manual reload).

```java
public record ProfileUnloadedEvent(UUID playerUuid, TachyonProfile profile, String reason)
        implements TachyonEvent {}
```

`reason` is a short tag such as `"DISCONNECT"`, `"LOGIN_DENIED"`.

---

## Subscribing

Register your handlers in `onEnable`, after you've obtained the API:

```java
public final class MyPlugin extends JavaPlugin {

    private TachyonAPI<ItemStack> tachyon;

    @Override
    public void onEnable() {
        tachyon = getServer().getServicesManager()
            .getRegistration(TachyonAPI.class).getProvider();

        EventBus<MyPlugin> bus = tachyon.getEventBus();

        // Seed a default component the moment a profile loads
        bus.register(this, ProfileLoadedEvent.class, event -> {
            TachyonProfile profile = event.profile();
            if (profile.getComponent(CookieComponent.class) == null) {
                profile.setComponent(CookieComponent.newBuilder().setCookies(0).build());
            }
            getLogger().info("Profile ready for " + event.playerUuid());
        });

        // Observe unloads (e.g. for your own metrics)
        bus.register(this, ProfileUnloadedEvent.class, event ->
            getLogger().info("Profile unloaded (" + event.reason() + "): " + event.playerUuid()));
    }

    @Override
    public void onDisable() {
        // Remove ALL of this plugin's handlers in one call
        if (tachyon != null) tachyon.getEventBus().unregisterAll(this);
    }
}
```

> ⚠️ **Always `unregisterAll(this)` in `onDisable`.** Otherwise stale handlers from an old
> classloader can leak across `/reload`.

---

## Handlers run async — be careful

Your handler runs on Tachyon's thread pool, **not** the main server thread. That's great for
the profile work itself (reads/writes are in-memory), but **any Bukkit API call that
requires the main thread must be scheduled back**:

```java
bus.register(this, ProfileLoadedEvent.class, event -> {
    // ✅ Safe here: in-memory profile work
    long cookies = event.profile()
        .getComponent(CookieComponent.class, CookieComponent.getDefaultInstance())
        .getCookies();

    // ❌ NOT safe off-thread: most Bukkit calls. Hop back to the main thread:
    Bukkit.getScheduler().runTask(this, () -> {
        Player player = Bukkit.getPlayer(event.playerUuid());
        if (player != null) player.sendMessage("§6Welcome back! Cookies: " + cookies);
    });
});
```

> Note: when `ProfileLoadedEvent` fires (during pre-login), the `Player` object may not exist
> yet — `Bukkit.getPlayer(uuid)` can return `null`. Guard for it.

---

## Posting your own events

You can define and dispatch your own events by implementing the `TachyonEvent` marker
interface:

```java
public record TradeCompletedEvent(UUID buyer, UUID seller, long amount)
        implements TachyonEvent {}

// Elsewhere:
tachyon.getEventBus().post(new TradeCompletedEvent(buyerId, sellerId, 500L));

// Any plugin can subscribe:
bus.register(this, TradeCompletedEvent.class, e ->
    getLogger().info(e.buyer() + " bought from " + e.seller() + " for " + e.amount()));
```

This is a clean way to let plugins communicate without hard dependencies on each other.
