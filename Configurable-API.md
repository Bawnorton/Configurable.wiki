Configurable provides an api to handle tasks that can't be done automatically.

## Registering
### I am using Fabric
Inside your `fabric.mod.json` you will need to add the following entrypoint:
```json
  "entrypoints": {
    "configurable": [
      "com.example.mod.YourModConfigurableApiImpl"
    ]
  }
```
### I am using NeoForge or anything else
You will need to declare a service called `com.bawnorton.configurable.api.ConfigurableApi` inside the `META-INF/services/` directory.<br>
The content of this file will need to be a reference to your `ConfigurableApi` implementation(s):
```
com.example.mod.YourModConfigurableApiImpl
```