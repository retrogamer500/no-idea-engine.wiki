JavaScript is currently the only supported scripting language by the engine. The engine uses GraalJs for executing the JavaScript code. To run in faster AOT mode, you must follow the steps [here](https://github.com/graalvm/graal-js-jdk11-maven-demo).

## JavaScript - Java Interoperability

Any JavaScript code has a `Java` object which can be used to assist in Java interoperability. Note that this object is custom for NoIdeaEngine, it is not the same as the `Java` object that comes with Nashorn or Graal! The following calls can be made:

#### `Java.type`

Works similar to Nashorn or Graal. Returns a java Class object based on a fully qualified type. Example: `const Object = Java.type('java.lang.Object');`

#### `Java.extend`

Works similar to Nashorn but with many enhancements. Calling this allows you to dynamically extend existing Java classes. Example:

```javascript
'use strict';
const ScriptedEntity = Java.type('net.loganford.noideaengine.scripting.engine.javascript.JsScriptEngineTest$ScriptedEntity');

function getClass() {
    return Java.extend(ScriptedEntity, {
        i: 42,
        onCreate: function(game, scene) {
            Java.superCall();
            print(this.i);
            this.setPos(500 * Math.random(), 500 * Math.random());
            this.setSprite(game.getSpriteManager().get('test_sprite'));
        }
    });
}
```

The first parameter is the Java Class you are extending, and the second is an object which contains variables and functions. Note that due to sandboxing, you can only extend classes marked with the @Scriptable annotation.

You may define fields and methods that belong to the new class which are are defining in the second parameter. If a method has the same name and contains the same number of parameters as a Java method, then this JavaScript method will override the Java method. You can only override Java methods which are marked with the @Scriptable annotation. If there are multiple Java methods with the same name and parameter count, the result is undefined.

Class methods and fields may be accessed using the `this` keyword, as long as either that method or field is defined in JavaScript, or that Java method or field is marked with the @Scriptable annotation.

Calling `Java.extend` will return a Java Class object.

#### `Java.superCall`

When overriding a Java method, you can call the parent class's method by calling `Java.superCall()`. This function always has zero parameters. When the parent class's method is called, the same parameters which are passed in the JavaScript method will be passed into the Java method. For an example, see above.

Calling this method outside of an overridden method will either result in an exception or undefined behavior.

### Creating instances of Java classes in JavaScript

The `new` keyword can be used within JavaScript. See [here](https://github.com/graalvm/graaljs/blob/master/docs/user/JavaInterop.md#constructing-java-objects). Keep in mind that the constructor must be marked with the @Scriptable annotation.