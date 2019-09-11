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

## Globbing

If you don't wish to define each and every resource manually in the game.json file, you can take advantage of filename globbing. To see which fields support globbing, look up the resource type in the documentation, or see which fields in the source code have a @GlobableField annotation. Here is an example of an image config defined using globbing:

```json
{
    "filename": "glob:data/images/*.png",
    "key": "{1}"
}
```

If the field begins with the string "glob:", then special syntax can be used to match multiple files or keys. The syntax is defined as follows:

* *: Matches any number of characters without crossing directory boundaries.
* **: Matches any number of characters, potentially crossing directory boundaries.
* {option1,option2}: Matches either option1 or option2. Any number of options can be specified here. Options may not be nested. Great for limiting matches based off of file type. Be careful not to insert extra spaces here because it will affect the match.

Each time any of these wildcard features are used, the text which the wildcard captures is stored in a capture group. This can be referenced using {1}, {2}, {3}, etc. in the other fields of the configuration. In the example above, the string {1} will be replaced by the text that the wildcard captures when it matches a file, since the wildcard is the first (and in this case, only) wildcard used.

If you wish to obtain the whole string, then you can access it with {0}.

## Resource Tags

Each resource may have a list of tags defined in the configuration file. A tag is a key-value pair. Here is an example:

```json
"tags": [
  {
    "key":"testKey",
    "value":"testValue"
  },
  {
    "key":"anotherTestKey",
    "value":"testValue"
  }
]
```
These tags may be used to assign special properties to a resource. They can be used to, for example, load a list of sprites with a certain tag.

## Loading Additional Configuration Files

There are a few reasons why you might want to load multiple configuration files. One example is if you wish to add modding support. You can load additional configurations by calling `game.getConfigurationLoader().load(ResourceMapper resourceMapper, DataSource configSource)`. You should do this in the game's loadConfiguration() method. You will have to provide your own resource mapper and a data source which points to the configuration file that you wish to load.
