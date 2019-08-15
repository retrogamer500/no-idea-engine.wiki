## Method Documentation
#### General Methods
* ``:
* ``:
* ``:
#### Event Methods
These methods are called by the scene and may be overridden in subclasses to implement custom behavior. When overriding these classes, you should always call the super method unless you really know what you are doing.
* `onCreate(G game, S scene)`: This method is called immediately after the entity is placed in the room. It is recommended that you place most of your creation logic here, rather than the constructor.
* `onDestroy(G game, S scene)`: This method is called immediately after a call to `destroy()`. Use this method to handle logic which should occur when the entity is destroyed.
* `beforeStep(G game, S scene, float delta)`: Called prior to the step event. The delta parameter is the number of milliseconds since the last frame.
* `step(G game, S scene, float delta)`: Called each frame the entity is in the scene, only after every entity has had their beforeStep method triggered.
* `afterStep(G game, S scene, float delta)`: Called after every entity's step event has been called.
* `render(G game, S scene, Renderer renderer)`:
* `beginScene(G game, S scene)`: This method is called only for entities which are added to the scene in the scene's `beginState(G game)` method. Note that this method gets called on persistent entities when the get moved into a new scene.
* `endScene(G game, S scene)`: Called on every remaining entity when the scene finally ends.
#### Position Methods
#### Collision Methods
