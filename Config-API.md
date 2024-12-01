Like the Cloth Config API, this mod has a way to automatically build the config screen and the widgets to configure the values.  

## Config Class

In order for a config file to be registered without throwing compile-time errors or crashing the game, the config class needs to,

- Decorate the class with the [`@Config`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/Config.java) annotation, and at bare minimum, specify the `name`, or what I like to call the`definition`, of the config class.  `file` is the name of the config file and will default to `options` if no value is present (note: no need to suffix with `.json`).
- Implement [`ConfigData`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/api/v1/config/ConfigData.java).  

## Fields

An `int` config option needs to,

- Be decorated with the [`@ConfigEntry.Integer`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation and specify a `min` and `max` value.

## Categories

- A field needs to be decorated with the [`@ConfigEntry.Gui.Category`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation.

## Sections

To add sections, 

- A field needs to be decorated with the [`@ConfigEntry.Gui.Section`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation.

## Registering

There is no single way to register your config class, but it may look something like this:

```java

// YourConfigClass.class

@Config(name = "your-config", /* optional --> */ file = "your-config")
public class YourConfigClass implements ConfigData {
    // fields, method getters, config event implementations, and annotations
}

// YourMod.class (Client Entrypoint)

public class YourMod implements ClientModInitializer {
    public static final YourConfigClass config = ConfigRegistry.register(YourConfigClass.class).getConfig();

    @Override
    public void onInitializeClient() {
        // initialization code
    }
}
```