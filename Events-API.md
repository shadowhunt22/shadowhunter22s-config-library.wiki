One of my mods, [Ender Eyes](https://modrinth.com/mod/ender-eyes), makes a lot of changes to the config option's default and max values and after applying those changes on the client-side, sends a packet to the server to make those changes visible to all players.  

## Methods

To support this behavior, this mod provides the following, *optionally implemented*, methods from [`ConfigData`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/api/v1/config/ConfigData.java):     

- `ConfigData#afterMigration`
- `ConfigData#afterLoad`
- `ConfigData#afterSave`
- `ConfigData#afterChange`
- `ConfigData#afterScreenClose`

See [`ConfigData`](../blob/master/src/client/java/dev/shadowhunter22/shadowhunter22sconfiglibrary/api/v1/config/ConfigData.java) for a description of each method.