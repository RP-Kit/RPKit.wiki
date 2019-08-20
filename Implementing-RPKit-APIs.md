&raquo; [[Home]] &raquo; [[Development]] &raquo; Implementing RPKit APIs

If you wish to implement RPKit APIs, you must depend on the library containing the provider interfaces you wish to implement. If you are making your own library, you must depend on core.

The maven repository can be found at https://repo.rpkit.com/repository/maven-releases/ and browsed at https://repo.rpkit.com/#browse/browse:maven-releases. Use the first link in your pom.xml or build.gradle, and use the second to find the dependency information.

Your main plugin class should extend RPKBukkitPlugin (as opposed to JavaPlugin), which allows access to "core" after your plugin has enabled (it isn't available within onEnable but after that it can be used)

Your plugin should call setServiceProviders with any service providers it provides in onEnable. These will then be registered with core.

Service providers should implement a service provider interface - these inherit from ServiceProvider and may be found in various libs. For example if you're making a custom character plugin, you can use rpk-character-lib's RPKCharacterProvider interface, and any plugins which use characters will automatically support it.