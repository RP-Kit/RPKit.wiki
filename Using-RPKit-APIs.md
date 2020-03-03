&raquo; [[Home]] &raquo; [[Development]] &raquo; Using RPKit APIs

In order to use RPKit APIs in your own plugins, first determine what area of functionality you need - since the libraries are modular, you will have to determine which ones you need to use. For example, if you wanted to get character information, you would need to use rpk-character-lib. If you needed to use economy information, you would need to use rpk-economy-lib, and so forth.

Next, add a dependency on the libraries you need - you will need to depend on rpk-core-bukkit, plus any libraries. You do not need a dependency on any of the implementations.

Gradle Groovy DSL:
```groovy
repositories {
  maven { url "https://repo.rpkit.com/repository/maven-releases/" }
}

dependencies {
  implementation group: "com.rpkit", name: "rpk-core-bukkit", version: "1.8.0"
  implementation group: "com.rpkit", name: "rpk-character-lib-bukkit", version: "1.8.0"
}
```

Gradle Kotlin DSL:
```kotlin
repositories {
  maven(url = "https://repo.rpkit.com/repository/maven-releases/")
}

dependencies {
  "implementation"(group = "com.rpkit", name = "rpk-core-bukkit", version = "1.8.0")
  "implementation"(group = "com.rpkit", name = "rpk-character-lib-bukkit", version = "1.8.0")
}
```

Maven:
```xml
<repositories>
  <repository>
    <id>rpkit-repo</id>
    <url>https://repo.rpkit.com/repository/maven-releases/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.rpkit</groupId>
    <artifactId>rpk-core-bukkit</artifactId>
    <version>1.8.0</version>
  </dependency>
  <dependency>
    <groupId>com.rpkit</groupId>
    <artifactId>rpk-character-lib-bukkit</artifactId>
    <version>1.8.0</version>
  </dependency>
</dependencies>
```

Now that we have these, in order to access core, you currently need to extend `RPKBukkitPlugin` in your main class:

```java
public class MyPlugin extends RPKBukkitPlugin {
}
```

You can now access the core instance from your plugin instance, and use any service providers provided by RPKit. Here's an example listener that uses character data:

```java
public final class PlayerJoinListener implements Listener {
  private final MyPlugin plugin;

  public PlayerJoinListener(MyPlugin plugin) {
    this.plugin = plugin;
  }

  @EventHandler
  public void onPlayerJoin(PlayerJoinEvent event) {
    final RPKMinecraftProfileProvider minecraftProfileProvider = plugin.getCore().getServiceManager().getServiceProvider(RPKMinecraftProfileProvider.class);
    final RPKMinecraftProfile minecraftProfile = minecraftProfileProvider.getMinecraftProfile(event.getPlayer());
    if (minecraftProfile == null) return;

    final RPKCharacterProvider characterProvider = plugin.getCore().getServiceManager().getServiceProvider(RPKCharacterProvider.class);
    final RPKCharacter character = characterProvider.getActiveCharacter(minecraftProfile);
    if (character == null) return;

    event.getPlayer().sendMessage("Hello, " + character.getName());
  }
}
```