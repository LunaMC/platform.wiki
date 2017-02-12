## Set Properties by JVM Arguments

Properties can be specified using a JVM argument `-D<propertyName>=<propertyValue>`. This example shows how to modify the `io.lunamc.platform.pluginManagerImpl` property:

```
java -Dio.lunamc.platform.pluginManagerImpl="com.github.username.CustomPluginManager" -jar platform.jar
```

## Set Property by File

Additionally LunaMC Platform provides another way to set properties. Just create a `environment.properties` file in the working directory of your LunaMC Platform application. You can specify the system properties like:

```ini
io.lunamc.platform.pluginManagerImpl="com.github.username.CustomPluginManager"
io.lunamc.platform.serviceRegistryImpl="com.github.username.CustomServiceRegistry"
```

**Hint:** The file path can be customized by specify a `-Dio.lunamc.platform.propertiesFile` jvm argument with the path.

## Available Properties

| Property Name                            | Description                                  |
|------------------------------------------|----------------------------------------------|
| `io.lunamc.platform.pluginManagerImpl`   | Implementation class name of the PluginManager (see [Custom PluginManager](Custom PluginManager)) |
| `io.lunamc.platform.serviceRegistryImpl` | Implementation class name of the ServiceRegistry (see [Custom ServiceRegistry](Custom ServiceRegistry)) |
| `io.lunamc.platform.disableAdvanceSecurity` | Skips security checks if set to `true` (**not** recommended) |
| `io.lunamc.platform.propertiesFile`      | The filename of the properties file (must be specified using `-D` jvm argument) |
| `io.lunamc.platform.pluginsFile`         | The filename of the plugins configuration file |