Scripts are a resource which can be used to execute code stored in files. They can be used to better separate game logic from engine logic, or to allow modding.

## Resource JSON

```json
"scripts": [
    {
        "filename": "data/scripts/test.js",
        "key": "test",
        "group": 0
    }
]
```

* `filename` **(required)**: Filename of the resource. May be [globbed](https://github.com/retrogamer500/no-idea-engine/wiki/Configuration#filename-globbing).
* `key` **(required)**: [Key](https://github.com/retrogamer500/no-idea-engine/wiki/Resources#keys-and-resource-managers) used to retrieve the resource from the resource manager.
* `group` (default 0): [Loading group](https://github.com/retrogamer500/no-idea-engine/wiki/Resources#resource-groups) of the resource.
* `tags` (default empty): A collection of key-value pairs which can be used by the user to store metadata. See [here](https://github.com/retrogamer500/no-idea-engine/wiki/Configuration#resource-tags).

## Resource Manager

Scripts use the game's script manager. Example: `Script script = game.getScriptManager.get("test");`.

## Script Engines

The script engine is used to interpret scripts. Currently the only and default script engine is the JsScriptEngine, which interprets [JavaScript](https://github.com/retrogamer500/no-idea-engine/wiki/JavaScript) files.

## Sandboxing

Each script is given its own execution context so it may not access variables from other scripts. Scripts may access Java classes, methods, and fields. How this is done depends on the scripting engine. For details, see the wiki page for the particular script engine being used.

The @Scriptable annotation is used to limit access to Java resources. Only methods with the @Scriptable annotation may be called within the script. In addition, only constructors with the annotation may be used to construct new instances, and only classes with the annotation may be extended. This way, untrusted scripts may be executed with reasonable confidence that they will not affect anything outside of the running game.

## Execution

Scripts may be executed by calling `execute()`.

Variables within the script may be called by using `getFloat(String key)`, `getInt(String key)`, `getString(String key)`, or `getObject(String key, Class<C> clazz)`. If a variable doesn't exist, a default value will be returned instead, which may be null for objects. If any of these methods are called prior to script execution, the script will be executed automatically.

## Functions

Scripts may contain functions. These functions can be obtained by calling `getFunction(String key)`. The [Function class](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/scripting/Function.java) contains useful methods for evaluating a function as well as retrieving the return value of the function.