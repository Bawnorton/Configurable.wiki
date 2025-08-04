`@Validator` provides `@Configurable` with how the field should be validated and how errors should be reported.

### Validator Method
the `value` attribute of `@Validator` expects a method reference for a method that is `public`, `static`, returns a `boolean` and accepts a parameter of the type of the annotated field.<br>
The method reference should be in the format `package.to.ClassName#methodName`.<br>
If the method is in the same class, you can omit the class reference: `methodName`.<br><br>

For Example:
```
@Configurable(validator = @Validator("mustBe42"))
public static int myField = 42;

public static boolean mustBe42(int value) {
  return value == 42;
}
```