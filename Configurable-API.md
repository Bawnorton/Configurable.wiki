Configurable provides an api for various other tasks

<details>
<summary><h3>Registering</h3></summary>

#### I am using Fabric
Inside your `fabric.mod.json` you will need to add the following entrypoint:
```json
  "entrypoints": {
    "configurable": [
      "com.example.mod.YourModConfigurableApiImpl"
    ]
  }
```
#### I am using NeoForge or anything else
You will need to declare a service called `com.bawnorton.configurable.api.ConfigurableApi` inside the `META-INF/services/` directory.<br>
The content of this file will need to be a reference to your `ConfigurableApi` implementation(s):
```
com.example.mod.YourModConfigurableApiImpl
```

</details>
<h3>Using</h3>

### Type Adapters
Registering additional type adapters may be desired for serialising and deserialising complex objects, such as `Block`s. Implementing
`getTypeAdapters()` allows you to provide additional type adapters to the internal serialiser.

### Config Loading/Saving
You can modify the saved / loaded config by implementing `beforeSave` or `afterLoad` which both accept and return the generated config.
You can also apply datafixing to the config that is about to be loaded by implementing `beforeLoad`

### Server Enforcement
You can override `serverEnforces` to set the default value for all `@Configurable`'s `serverEnforces` attribute. 

### Field Naming
Implementing `defaultFieldNamingStrategy` allows you to change how field names map to keys by default

### :warning: Required for Non-Fabric :warning: 
Configurable cannot tell which mod a service is provided from, thus, non-fabric users must implement `getConfigName()` in their api impl and return the name of their config (Should be your modid on NeoForge)