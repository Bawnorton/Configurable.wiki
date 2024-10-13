
The backbone of this library is the `@Configurable` annotation. It allows you configure whatever you annotate.

Simple example:
```java
public class YourClass { 
    @Configurable 
    public static boolean yourField;
}
```
```json
{
   "your_field": false
}
```
### Defaults
The default value is determined by whatever is assigned to the field at compile time.<br>
If a field fails to deserialise, or its value violates its constraints, it will fall back to the default.

### Constraints
`@Configurable` has 3 constraints:
1. <b>Clamped</b>
   - Set via `@Configurable#min` and `@Configurable#max`
   - `min` must be at most equal to `max`, and vice versa, otherwise it will fail to compile
2. <b>Regex</b>
   - Set via `@Configurable#regex`
   - Accepts a regex pattern, if the pattern cannot be compiled an `@IllegalConfigException` is thrown when the config is laoded
3. <b>Predicate</b>
   - Set via `@Configurable#predicate`
   - Accepts the name of a method. See [Method Based Options](#method-based-options)

If a constraint is violated by a config value, it will fallback to the default, however, if the default violates its 
constraints then an `@IllegalConfigException` is thrown when the config is loaded.

### Keys
By default the name of the key for a `@Configurable` element is the element's name in `snake_case`, however, this can be overwritten like so:
```java
public class YourClass { 
    @Configurable("YOUR_FIELD")
    public static boolean yourField;
}
```
```json
{
   "YOUR_FIELD": false
}
```

You can also change the default naming strategy by implementing the [API](https://github.com/Bawnorton/Configurable/wiki/Configurable-API) and overriding `defaultFieldNamingStrategy`.

### Nesting
Configurable mimics program structure in the generated config, thus, nesting is trival.
```java
@Configurable("your_class")
public class YourClass { 
    @Configurable
    public static boolean yourField;
}
```
```json
{
   "your_class": {
      "your_field": false 
   }
}
```
Configurable supports deep nesting
```java
@Configurable
public class YourClass { 
    @Configurable
    public class YourOtherClass { 
        @Configurable
        public static boolean yourField;
    }
}
```
```json
{
   "your_class": {
      "your_other_class": {
         "your_field": false  
      }
   }
}
```
If an intermediary class does not have the `@Configurable` annotation, the nesting chain is broken and it resets to top-level
```java
@Configurable
public class YourClass { 
    @Configurable
    public static int yourField;
    
    public class YourOtherClass { 
        @Configurable
        public static boolean yourOtherField;
    }
}
```
```json
{
   "your_class": {
      "your_field": 0
   },
   "your_other_field": false
}
```
#### Note
Configurable classes cannot exist without a configurable field or subclass, so:
```java
@Configurable
public class YourClass {
   public static boolean yourField;
}
```
will fail to compile.

### Comments
Javadoc comments on an `@Configurable` element will be copied into the generated config.
```java
/**
 * Some Comment
 */
@Configurable
public class YourClass { 
    /**
     * Some Multi-line
     * Comment
     */
    @Configurable
    public static boolean yourField;
}
```
```json5
{
   // Some Comment
   "your_class": {
      // Some Multi-line
      // Comment
      "your_field": false 
   }
}
```
### Transitivity
Some `@Configurable` options have <b><i>Transitive</i></b> in their javadoc, this means that any nested elements will 
inherit that value if they do not specify it themselves.

### Server Enforcement
By default all entries are enforced by the server such that if a client attempts to change the value of an option and that option is server enforced, the change will be rejected. When a client joins their config will be synced with the server config. Whether a `@Configurable` option is server enforced can be set via `serverEnforces`. This value defaults to true if no [API](https://github.com/Bawnorton/Configurable/wiki/Configurable-API) implementation is provided, if one is provided then it defaults to the API implementation. 

#### Note
If `serverEnforces` is `false` for an option then the inverse is true and it becomes client enforced and the server cannot change the value.

### Method Based Options
Some options in `@Configurable` and contained annotations are method based.<br>
This means that they expect the name of a method to be used to control some behaviour.

These methods must be `public` and  `static` and match the signature outlined in the javadoc of the relevant 
method-based option.<br> 
For example `@Configurable#predicate` expects a method with the signature 
<pre>
public static boolean name(FieldType value)
</pre>
This would look like:
```java
public class YourClass { 
    @Configurable(predicate = "nonNegative")
    public static int yourField;
    
    public static boolean nonNegative(int value) {
        return value > 0;
    }
}
```
Method-based options also accept fully qualified references for methods outside of the class where the configurable element is:
```java
public class YourClass { 
    @Configurable(predicate = "com.your.project.OtherClass#nonNegative")
    public static int yourField;
}
```
```java
public class OtherClass {
   public static boolean nonNegative(int value) {
      return value > 0;
   }
}
```
The config will fail to compile if the method specified cannot be found or is inaccessible 