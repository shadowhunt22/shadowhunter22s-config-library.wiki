Like the Cloth Config API, this mod has a way to automatically build the config screen and the widgets to configure the values.  

## Config Class

In order for a config file to be registered without throwing compile-time errors or crashing the game, the config class needs to,

- Decorate the class with the [`@Config`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/Config.java) annotation, and at bare minimum, specify the `name`, or what I like to call the`definition`, of the config class.  `file` is the name of the config file and will default to `options` if no value is present (note: no need to suffix with `.json`).
- Implement [`ConfigData`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/api/v1/config/ConfigData.java).  

## Fields

An `int` config option needs to,

- Be decorated with the [`@ConfigEntry.Integer`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation and specify a `min` and `max` value.

A `float` config option needs to,

- Be decorated with the [`@ConfigEntry.Float`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation and specify a `min` and `max` value.

A `double` config option needs to,

- Be decorated with the [`@ConfigEntry.Double`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation and specify a `min` and `max` value.

## Categories

- A field needs to be decorated with the [`@ConfigEntry.Gui.Category`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation.

## Sections

To add sections, 

- A field needs to be decorated with the [`@ConfigEntry.Gui.Section`](../blob/-/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/annotation/ConfigEntry.java) annotation.

## Registering

There is no single way to register your config class, but depending on how you do it may require this API to be a hard dependency for others to install.

### Simple Way, But Hard Dependency

```java

// YourConfigClass.class

@Config(name = "your-config", /* optional --> */ file = "your-config")
public class YourConfigClass implements ConfigData {
    // fields, method getters, config event implementations, and annotations
}

// YourMod.class (Client Entrypoint)

public class YourMod implements ClientModInitializer {
    public static final YourConfigClass CONFIG = ConfigRegistry.register(YourConfigClass.class).getConfig();

    @Override
    public void onInitializeClient() {
        // initialization code
    }
}
```

### Less Simple Way, But Optional Dependency

```java
// AbstractYourConfigClass.class

public interface AbstractYourConfigClass {
    // method getters that return booleans.  example:

    boolean getOptionA();
    boolean getOptionB();
    boolean getOptionC();
}

// YourConfigClass.class

@Config(name = "your-config", /* optional --> */ file = "your-config")
public class YourConfigClass implements ConfigData, AbstractYourConfigClass {
    // implementation of method getters from AbstractYourConfigClass.class

    // fields, config event implementations, and annotations
}

// DefaultYourConfigClass.class

public class DefaultYourConfigClass.class implements AbstractYourConfig {
    // implementation of method getters from AbstractYourConfig.class
}

// YourMod.class (Client Entrypoint)

public class YourMod implements ClientModInitializer {
    public static final AbstractYourConfig CONFIG;

    @Override
    public void onInitializeClient() {
        // initialization code
    }

    static {
        if (FabricLoader.getInstance().isModLoaded("shadowhunter22s-config-library")) {
            CONFIG = ConfigRegistry.register(YourConfigClass.class).getConfig();
        } else {
            CONFIG = new DefaultYourConfigClass();
        }
    }
}
```