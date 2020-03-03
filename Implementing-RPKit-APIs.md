&raquo; [[Home]] &raquo; [[Development]] &raquo; Implementing RPKit APIs

## Setup

If you wish to implement RPKit APIs, you must depend on the library containing the provider interfaces you wish to implement. If you are making your own library, you must depend on core.

The maven repository can be found at https://repo.rpkit.com/repository/maven-releases/ and browsed at https://repo.rpkit.com/#browse/browse:maven-releases.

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

Your main plugin class should extend RPKBukkitPlugin (as opposed to JavaPlugin), which allows access to "core" after your plugin has enabled (it isn't available within onEnable but after that it can be used)

```java
public class MyPlugin extends RPKBukkitPlugin {
}
```
## Service providers

Your plugin should call setServiceProviders with any service providers it provides in onEnable. These will then be registered with core.

```java
@Override
public void onEnable() {
  setServiceProviders(new ServiceProvider[] {
    new MyServiceProvider();
  }
}
```

Service providers should implement a service provider interface - these inherit from ServiceProvider and may be found in various libs. For example if you're making a custom character plugin, you can use rpk-character-lib's RPKCharacterProvider interface, and any plugins which use characters will automatically support it.

```java
public final class MyCharacterProvider implements RPKCharacterProvider {

  private final MyPlugin plugin;

  public MyCharacterProvider(MyPlugin plugin) {
    this.plugin = plugin;
  }

  @Override
  public RPKCharacter getCharacter(int id) {
    return new MyCharacter(id);
  }
  @Override
  public RPKCharacter getActiveCharacter(RPKMinecraftProfile minecraftProfile) {
    return plugin.getCore().getDatabase().getTable(MyCharacterTable.class).get(minecraftProfile);
  }
  // etc...
}
```

## Database

For database tables, RPKit provides a `Table` class that can be extended for any of your custom tables.
Database tables should be registered in the main class in the `createTables` method.

```java
public void createTables(Database database) throws SQLException {
  database.addTable(new MyCharacterTable(database, this);
}
```

```java
public final class MyCharacterTable extends Table<RPKCharacter> {
  public MyCharacterTable(Database database, MyPlugin plugin) {
    super(database, RPKCharacter.class);
  }

  public void create() {
    getDatabase().getCreate().createTableIfNotExists(RPKIT_CHARACTER)
      .column(RPKIT_CHARACTER.ID, SQLDataType.INTEGER.identity(true))
      .column(RPKIT_CHARACTER.NAME, SQLDataType.VARCHAR(256))
      // etc
      .constraints(
        constraint("pk_rpkit_character").primaryKey(RPKIT_CHARACTER.ID)
      )
      .execute()
  }

  public void applyMigrations() {
    if (getDatabase().getTableVersion(this) == null) {
      getDatabase().setTableVersion(this, "1.7.0");
    }
    // Any handling for migrating from older versions of your database table...
  }

  // etc...
```

After creating your table and registering it with the database, you can now use it from within code:

```java
plugin.getCore().getDatabase().getTable(MyCharacterTable.class).insert(new MyCharacter());

RPKCharacter character = plugin.getCore().getDatabase().getTable(MyCharacterTable.class).get(id);

character.setName("Barbara");
plugin.getCore().getDatabase().getTable(MyCharacterTable.class).update(character);

plugin.getCore().getDatabase().getTable(MyCharacterTable.class).delete(character);
```

# Messages

RPKit provides a messages instance for each plugin, which can be used to access messages set in the messages.yml file. It is recommended you use this when showing any text to the player.
To set default messages override `setDefaultMessages` in your main plugin class.
```java
@Override
public void setDefaultMessages() {
  getMessages().setDefault("no-character", "&cYou do not have a character.");
}
```

```java
player.sendMessage(plugin.getMessages().get("no-character");
```

# Servlets

If you wish to provide web functionality, you may do so by setting the servlets in the onEnable.

```java
@Override
public void onEnable() {
  setServlets(new RPKServlet[] {
    new MyServlet(this);
  });
}
```

```java
public final class MyServlet extends RPKServlet {
  private final MyPlugin plugin;
  public MyServlet(MyPlugin plugin) {
    this.plugin = plugin;
  }

  @Override
  public String getUrl() {
    return "/characters/"
  }

  @Override
  public void doGet(HttpServletRequest req, HttpServletResponse resp) {
    resp.setContentType("text/html");
    resp.setStatus(HttpServletResponse.SC_OK);
    StringBuilder templateBuilder = new StringBuilder();
    Scanner scanner = new Scanner(getClass().getResourceAsStream("/web/characters.html");
    while (scanner.hasNextLine()) {
      templateBuilder.append(scanner.nextLine()).append('\n');
    }
    VelocityContext velocityContext = new VelocityContext();
    velocityContext.put("server", plugin.getCore().getWeb().getTitle());
    velocityContext.put("navigationBar", plugin.getCore().getWeb().getNavigationBar());
    velocityContext.put("activeProfile", null);
    Velocity.evaluate(velocityContext, resp.getWriter(), "/web/characters.html", templateBuilder.toString());
  }
  }
}
```

## Commands and listeners

There are a couple of convenience methods to register commands and listeners in RPKBukkitPlugin - you may of course do this the standard Spigot/Bukkit way but you may find RPKit's methods easier to use:

```
@Override
public void registerCommands() {
  getCommand("mycommand").setExecutor(new MyCommandExecutor());
}

@Override
public void registerListeners() {
  registerListeners(
    new MyListener(this),
    new MyOtherListener(this)
  );
}
```

## Custom character card fields

With rpk-character-lib, you may provide custom character card fields that may be included in the character card template. For example, rpk-economy provides a money field that allows you to show a character's money on their character card.

Custom character card fields may either implement CharacterCardField or HideableCharacterCardField, HideableCharacterCardFields may be hidden by the player.

```java
public class MoneyField implements HideableCharacterCardField {

  private final RPKEconomyBukkit plugin;

  public MoneyField(RPKEconomyBukkit plugin) {
    this.plugin = plugin;
  }

  @Override
  public String getName() {
    return "money";
  }

  @Override
  public String get(RPKCharacter character) {
    if (isHidden(character)) {
      return "[HIDDEN]";
    } else {
      RPKEconomyProvider economyProvider = plugin.getCore().getServiceManager().getServiceProvider(RPKEconomyProvider.class);
      RPKCurrencyProvider currencyProvider = plugin.getCore().getServiceManager().getServiceProvider(RPKCurrencyProvider.class);
      return currencyProvider.getCurrencies()
              .stream()
              .map(currency -> {
                int balance = economyProvider.getBalance(character, currency);
                return balance + balance == 1 ? currency.getNameSingular() : currency.getNamePlural();
              })
              .collect(Collectors.joining(", "));
  }

  @Override
  public boolean isHidden(RPKCharacter character) {
    return plugin.getCore().getDatabase().getTable(MoneyHiddenTable.class).get(character) != null
  }

  @Override
  public void setHidden(RPKCharacter character, boolean hidden) {
    MoneyHiddenTable table = plugin.getCore().getDatabase().getTable(MoneyHiddenTable.class);
    if (hidden) {
      if (table.get(character) == null) {
        table.insert(new MoneyHidden(0, character);
      }
    } else {
      MoneyHidden moneyHidden = table.get(character);
      if (moneyHidden != null) {
        table.delete(moneyHidden);
      }
    }
  }

}
```

Character card registration is slightly tricky in that you don't know when a character card field provider will become available. It should be attempted when the plugin enables, and then when each plugin enables after that.

For example, have a method to attempt initialisation, and a flag which records whether it has been enabled yet.

```java
private boolean moneyFieldInitialised = false;

public void attemptCharacterCardFieldInitialisation() {
  if (!moneyFieldInitialised) {
    try {
      getCore().getServiceManager().getServiceProvider(RPKCharacterCardFieldProvider.class)
        .getCharacterCardFields().add(new MoneyField(this));
      moneyFieldInitialised = true
    } catch (UnregisteredServiceException ignore) {}
  }
}
```

then call this within your ```onPostEnable``` method and in a listener for PluginEnableEvent.

```java
@Override
public void onPostEnable() {
  attemptCharacterCardFieldInitialisation();
}

@EventHandler(priority = EventPriority.MONITOR)
public void onPluginEnable(PluginEnableEvent event) {
  if (event.getPlugin() instanceof RPKBukkitPlugin) {
    attemptCharacterCardFieldInitialisation();
  }
}

@Override
public void onEnable() {
  getServer().getPluginManager().registerEvents(this, this);
}
```

## Custom stat variables

Following a similar pattern to the above, but with rpk-stat-lib, you can make implementations of `RPKStatVariable`, and register them with `RPKStatVariableProvider`. These may then be used to calculate stats in the stat plugin.

## Skills

Again, following the same pattern, you can use rpk-skill-lib, implement `RPKSkill`, and register them with with `RPKSkillProvider`.