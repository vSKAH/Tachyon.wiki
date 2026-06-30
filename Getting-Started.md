# 🚀 Getting Started

> 🌐 **Language / Langue :** **English** · [Français](../fr/Getting-Started)

This guide walks you through building a complete plugin on top of Tachyon — from defining
your data schema to reading and writing it safely. The running example is a tiny
**Cookie Clicker** (the same one shipped in `tachyon-minecraft-example`).

> **Prerequisites:** Java **25+**, a running **Tachyon-Core** plugin connected to the
> backend, and Maven. See [Configuration](Configuration) for deploying the backend.

---

## Overview

Integrating Tachyon is always the same four steps:

1. **Define** your data as a Protobuf `.proto` message.
2. **Build** it with the Protobuf Maven plugin **+ the relocation rule**.
3. **Register** the component (and optionally a UI preview) when your plugin enables.
4. **Read / write** it through a player's `TachyonProfile`.

---

## 1. Define your component (Protobuf)

Create `src/main/proto/cookies.proto`:

```protobuf
syntax = "proto3";
package tech.skworks.tachyon.exampleplugin.components;

option java_multiple_files = true;
option java_package = "tech.skworks.tachyon.exampleplugin.components";

message CookieComponent {
  int64 cookies = 1;
}
```

Each Protobuf `message` becomes one **component** — an independently stored, independently
versionable unit of player data. Add fields freely over time; Protobuf keeps old data
readable as long as you never reuse field numbers.

---

## 2. Build it (with the Protobuf relocation) {#protobuf-relocation}

⚠️ **This is the single most important step.** Tachyon ships Protobuf **relocated** to
`tech.skworks.tachyon.libs.com.google.protobuf` to avoid clashing with Bukkit and other
plugins. Your generated Protobuf classes must use that same relocated package, otherwise
the `ComponentRegistry` won't recognise your messages at runtime.

Add this to your `pom.xml`. The `protobuf-maven-plugin` generates the Java sources, and the
`replacer` plugin rewrites `com.google.protobuf` → `tech.skworks.tachyon.libs.com.google.protobuf`:

```xml
<build>
  <extensions>
    <extension>
      <groupId>kr.motd.maven</groupId>
      <artifactId>os-maven-plugin</artifactId>
      <version>1.7.1</version>
    </extension>
  </extensions>

  <plugins>
    <!-- 1. Generate Java sources from .proto -->
    <plugin>
      <groupId>org.xolstice.maven.plugins</groupId>
      <artifactId>protobuf-maven-plugin</artifactId>
      <version>0.6.1</version>
      <configuration>
        <protocArtifact>com.google.protobuf:protoc:${protobuf.version}:exe:${os.detected.classifier}</protocArtifact>
      </configuration>
      <executions>
        <execution><goals><goal>compile</goal></goals></execution>
      </executions>
    </plugin>

    <!-- 2. Relocate com.google.protobuf to match Tachyon's shaded runtime -->
    <plugin>
      <groupId>com.google.code.maven-replacer-plugin</groupId>
      <artifactId>replacer</artifactId>
      <version>1.5.3</version>
      <executions>
        <execution>
          <phase>process-sources</phase>
          <goals><goal>replace</goal></goals>
        </execution>
      </executions>
      <configuration>
        <includes>
          <include>${project.build.directory}/generated-sources/protobuf/**/*.java</include>
        </includes>
        <replacements>
          <replacement>
            <token>com\.google\.protobuf</token>
            <value>tech.skworks.tachyon.libs.com.google.protobuf</value>
          </replacement>
        </replacements>
      </configuration>
    </plugin>
  </plugins>
</build>
```

Dependencies (all `provided` — they are supplied at runtime by Tachyon-Core):

```xml
<dependencies>
  <dependency>
    <groupId>io.papermc.paper</groupId>
    <artifactId>paper-api</artifactId>
    <version>1.21.9-rc1-R0.1-SNAPSHOT</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>com.google.protobuf</groupId>
    <artifactId>protobuf-java</artifactId>
    <version>${protobuf.version}</version>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>tech.sk-works.minecraft</groupId>
    <artifactId>tachyon-api</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

> 💡 After generation, import the message as
> `tech.skworks.tachyon.exampleplugin.components.CookieComponent`, but the Protobuf base
> types come from `tech.skworks.tachyon.libs.com.google.protobuf.Message`.

Finally, declare a dependency on Tachyon-Core in your `plugin.yml`:

```yaml
name: Tachyon-Cookies
version: 1.0
main: tech.skworks.tachyon.exampleplugin.TachyonCookies
depend: [Tachyon-Core]
commands:
  cookie:
    aliases: [cookies]
```

---

## 3. Register your component

Fetch `TachyonAPI<ItemStack>` from the **Bukkit Services Manager** and register your
component. The optional `ComponentPreviewHandler` controls how the data is rendered inside
the admin `/snapshot` GUI.

```java
public class TachyonCookies extends JavaPlugin {

    // <ItemStack> = the visual type used by the ComponentRegistry for the Snapshot UI
    private TachyonAPI<ItemStack> tachyon;

    @Override
    public void onEnable() {
        if (!setupTachyon()) {
            getLogger().severe("Tachyon API missing! Disabling...");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }

        // Register the component + how to display it in the Snapshot GUI
        tachyon.getComponentRegistry().registerComponent(
            CookieComponent.getDefaultInstance(),
            new ComponentPreviewHandler<>() {

                @Override
                public ItemStack buildComponentIcon() {
                    return new ItemStack(Material.COOKIE);
                }

                @Override
                public <C extends Message> ItemStack[] buildComponentDataDisplay(C message) {
                    CookieComponent cookies = (CookieComponent) message;

                    ItemStack item = new ItemStack(Material.COOKIE);
                    ItemMeta meta = item.getItemMeta();
                    meta.setDisplayName("§6Cookies: §e" + cookies.getCookies());
                    item.setItemMeta(meta);
                    return new ItemStack[]{ item };
                }
            });

        getCommand("cookie").setExecutor(new CookieCommand(this));
        getLogger().info("Cookie Clicker loaded!");
    }

    private boolean setupTachyon() {
        RegisteredServiceProvider<TachyonAPI> rsp =
            getServer().getServicesManager().getRegistration(TachyonAPI.class);
        if (rsp == null) return false;
        tachyon = rsp.getProvider();
        return tachyon != null;
    }

    public TachyonAPI<ItemStack> getTachyon() {
        return tachyon;
    }
}
```

> Don't need a GUI preview? Use the single-argument overload:
> `tachyon.getComponentRegistry().registerComponent(MyComponent.getDefaultInstance());`

---

## 4. Read & write player data

A player's live data lives in their `TachyonProfile`, fetched from the registry by UUID.
**Reads and writes happen in memory** — Tachyon flushes to the backend for you (auto-save
+ on disconnect). You never block the main thread on a database call.

```java
public class CookieCommand implements CommandExecutor {

    private final TachyonAPI<ItemStack> tachyon;

    public CookieCommand(TachyonCookies plugin) {
        this.tachyon = plugin.getTachyon();
    }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player player)) return true;

        final UUID id = player.getUniqueId();
        final TachyonProfile profile = tachyon.getTachyonProfileRegistry().getProfile(id);

        if (profile == null) {
            player.sendMessage("§cYour profile isn't loaded yet.");
            return true;
        }

        // Read with a fallback (player may not have the component yet)
        CookieComponent component = profile.getComponent(
            CookieComponent.class,
            CookieComponent.newBuilder().setCookies(0).build());

        if (args.length == 1 && args[0].equalsIgnoreCase("click")) {
            long total = component.getCookies() + 1;

            // Mutate via the builder; this marks the component dirty for the next flush
            profile.updateComponent(CookieComponent.class,
                (CookieComponent.Builder b) -> b.setCookies(total));

            // Fire-and-forget audit log
            tachyon.getAuditService().log(id.toString(), "GAIN_COOKIES", "+1");

            player.sendMessage("§6+1 Cookie! §e(Total: " + total + ")");
            return true;
        }

        player.sendMessage("§7Use §f/cookie click §7to gain cookies.");
        return true;
    }
}
```

---

## What just happened?

- `getComponent(class, default)` returns the stored value or your fallback — **never `null`**.
- `updateComponent(...)` converts the (immutable) Protobuf message to a builder, applies your
  change, rebuilds it, and **marks it dirty**.
- You did **not** save anything explicitly. Tachyon's auto-save and disconnect flush handle
  persistence. (Want an explicit save? Use `PlayerDataService.pushProfile(...)` — see
  [Profiles & Components](Profiles-and-Components).)

---

## Next steps

- 📖 [Profiles & Components](Profiles-and-Components) — the dirty/save model in depth, removing components, the three `getComponent` overloads.
- ⏪ [Snapshots](Snapshots) — back up and restore data before risky operations.
- 🔔 [Events](Events) — run code when a profile loads or unloads.
- 🧪 [Advanced Examples](Advanced-Examples) — real-world recipes.
