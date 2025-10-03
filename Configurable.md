
The backbone of this library is the `@Configurable` annotation. It allows you configure whatever you annotate.

Simple example:
```java
@Configurable 
public static boolean yourField = false;
```
```json5
{
   your_field: false
}
```
```toml
your_field = false
```

### Defaults
The default value is determined by whatever is on the right side of the field definition at compile time.<br>
If a field fails to deserialise, or its value violates its [@Validator](https://gitub.com/Bawnorton/Configurable/wiki/Validator), it will fallback to the default, provided the validator allows it.

### Keys
By default the name of the key for a `@Configurable` element is the element's name in `lower_case_with_underscores`, however, this can be overwritten like so:
```java
@Configurable("YOUR_FIELD")
public static boolean yourField = false;
```
```json5
{
   YOUR_FIELD: false
}
```
```toml
YOUR_FIELD = false
```

You can also change the default naming policy by setting `naming_policy` in the properties file. See [configurable.properties](https://github.com/Bawnorton/Configurable/wiki/Properties)

### Groups
Configurable allows you to define how your config element should be grouped
```java
@Configurable(group = "your_group")
public static boolean yourField = false;
```
```json5
{
   your_group: {
      your_field: false 
   }
}
```
```toml
[your_group]
    your_field = false
```
Configurable supports deep groups:
```java
@Configurable(group = "your_group.your_deep_group")
public static boolean yourField = false;
```
```json5
{
   your_group: {
      your_deep_group: {
         your_field: false  
      }
   }
}
```
```toml
[your_group]
    [your_deep_group]
        your_field = false
```

### Comments
Javadoc comments on an `@Configurable` element will be copied into the generated config.
```java
/**
 * Some Multi-line
 * Comment
 */
@Configurable
public static boolean yourField = false;
```
```json5
{
    // Some Multi-line
    // Comment
    your_field: false 
}
```
```toml
# Some Multi-line
# Comment
your_field = false
```

#### Note:
Non javadoc comments will not be included as they are not exposed to the compiler

### Syncing
By default all entries are synced with the server such that when a value is changed on the server the config values can be sent to the clients by calling `ConfigurableApi.saveChanges(world/level, true)`. See [ConfigurableApi](https://github.com/Bawnorton/Configurable/wiki/Configurable-API).

You can turn off syncing by specifying
```java
@Configurable(sync = false)
``` 

### OnSet
`@Configurable` provides an `onSet` attribute which expects a method reference for a method that is `public`, `static` and returns `void`. It must also accept the annotated field type and a `boolean` for whether it was set via syncing.<br>
The method reference should be in the format `package.to.ClassName#methodName`.<br>
If the method is in the same class, you can omit the class reference: `methodName`.<br>
The boolean is only true when on the client thread so it is safe to perform client operations then.

For Example:
```java
@Configurable(onSet = "logOnSet")
public static int myField = 42;

public static void logOnSet(Integer value, boolean fromSync) {
    LOGGER.info("myField was set to " + value + " (sync: " + fromSync + ")");
}
```