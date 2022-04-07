&raquo; [[Home]] &raquo; FAQ

**Q:**

> I'm getting the error "A Minecraft profile has not been created for you, or was unable to be retrieved" when trying to do anything. How do I solve this?

**A:**

This is often caused by one or more plugins failing to load. Check your logs for "UnknownDependencyException: (plugin)" and install the required plugin(s).
You can also reference [[Module Dependencies]] to see which modules are required for your desired setup.

**Q:**

> Do you support PlaceholderAPI?

**A:**

Support is planned, see [#432](https://github.com/RP-Kit/RPKit/issues/432)

**Q:**

> What are the lib plugins for? Do I need them?

**A:**

The lib plugins allow modules to seamlessly operate with areas of functionality without knowing the underlying implementation.
This means servers can write their own plugins for common functionality, e.g. characters, and have the rest of RPKit work with it.
You need the lib plugins for the areas of functionality you want to support. See [[Module Dependencies]] for which ones you need.

For most servers that do not have their own developer, you should install the lib plugin and the reference implementation. For example, if you want character cards, this would mean installing rpk-character-lib and rpk-characters.