The game's configuration is by default stored in a file called game.json at the root of the project. This file contains references to all the resources and all of their associated configurations.

The location of game.json can be changed prior to running the game by calling `game.setConfigSource(DataSource source)`. This can allow the configuration to be stored within the jar itself.

## Sample game.json

Below is a sample game.json file. This particular file contains three different resources, an image, a font, and a sound. There are many other types of resources, and these resources may have optional properties which you can set. For how those look in the game.json file, please look at their own pages in the wiki.

```json
{
  "resources": {
    "images": [
      {
        "filename": "data/images/test.png",
        "key": "test"
      }
    ],
    "fonts": [
      {
        "filename": "data/fonts/roboto.ttf",
        "key": "roboto",
        "size": 32.0
      }
    ],
    "audio": [
      {
        "filename": "data/audio/test.ogg",
        "key": "test",
        "group": 1
      }
    ]
  }
}
```

## Keys and Resource Managers

Each resource has a [ResourceManager](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/resources/ResourceManager.java) which can be used to access the resource. Each one also has a property called "key" defined in the game.json. This string is what is used to reference them from within the game. For example, to obtain a reference to the image defined above, you can call `game.getImageManager().get("test")`. These keys should be unique across their type of resource.

## Filename Globbing

If you don't wish to define each and every resource manually in the game.json file, you can take advantage of filename globbing. This feature can be used for every type of resource with a "filename" property. Here is an example of an image config defined using globbing:

```json
{
    "filename": "glob:data/images/*.png",
    "key": "{1}"
}
```

If the filename must begin with the string "glob:", then special syntax can be used to match multiple files. The syntax is defined as follows:

* *: Matches any number of characters without crossing directory boundaries.
* **: Matches any number of characters, potentially crossing directory boundaries.
* {option1,option2}: Matches either option1 or option2. Any number of options can be specified here. Options may not be nested. Great for limiting matches based off of file type. Be careful not to insert extra spaces here because it will affect the match.

Each time any of these wildcard features are used, the text which the wildcard captures is stored in a capture group. This can be referenced using {1}, {2}, {3}, etc. in the other fields of the configuration. In the example above, the string {1} will be replaced by the text that the wildcard captures when it matches a file, since the wildcard is the first (and in this case, only) wildcard used.

If you wish to obtain the whole filename string, then you can access it with {0}.

## Resource Mappers

The game contains a default ResourceMapper which is used for converting filenames within the game.json into actual files which may be used to load data. This mapper converts the filename string from the configuration file into an actual file. This mapper assumes that the filename is a subdirectory of the game's current directory.

By using a different resource mapper, it is possible to load resources from zip files, or from within your games. You may change the resource mapper by calling `game.setResourceMapper(ResourceMapper mapper)` anytime before the game's run method is called.

## Loading Additional Configuration Files

## Resource Groups

