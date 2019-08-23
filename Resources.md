## Keys and Resource Managers

Each resource has a [ResourceManager](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/resources/ResourceManager.java) which can be used to access the resource. Each one also has a property called "key" defined in the game.json. This string is what is used to reference them from within the game. For example, to obtain a reference to the image defined above, you can call `game.getImageManager().get("test")`. These keys should be unique across their type of resource.

## Resource Mappers

The game contains a default ResourceMapper which is used for converting filenames within the game.json into actual files which may be used to load data. This mapper converts the filename string from the configuration file into an actual file. This mapper assumes that the filename is a subdirectory of the game's current directory.

By using a different resource mapper, it is possible to load resources from zip files, or from within your games. You may change the resource mapper by calling `game.setResourceMapper(ResourceMapper mapper)` anytime before the game's run method is called.

## Resource Groups

Every resource belongs to a loading group. Unless otherwise specified, the default loading group is 0.