[Entities](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/state/entity/Entity.java) are one of the most important parts of both the engine, and your game. They can be used to represent just about anything in your game world. To create a new type of entity, simply create a subclass. Then override any methods where you want to add custom behavior.

The most important methods to an entity are the [event methods](https://github.com/retrogamer500/no-idea-engine/wiki/Entities#event-methods). These are called by the engine either every frame, or when certain events happen, such as when the entity is created or destroyed. Most of your logic will happen in these methods, so carefully read the documentation below.

Of course, entities are useless unless they have been added to the scene. So after calling the constructor on a new entity, remember to call `scene.add(entity)` in order to actually place the entity into the scene.
## Persistence
An entity may be marked as persistent by calling `setPersistent(boolean persistent)`. When the game state changes, the entity will be added to a list of persistent entities maintained by the game. Then, when the next scene starts, as long as the entity's generics show that the entity can be added back into the scene, the entity will be placed into the new scene.

If the next game state is not a scene or a scene that isn't compatible with the entity's generics, then the entity will not be added. It will instead sit on this list maintained by the game until the state gets changed to where the entity can be added back.
## Collisions and Masks
In order for this entity to collide and be collided with, it must have a collision mask. This can be set by calling either `setShape(Shape shape)`, or `createMaskFromSprite()`. For more information, check the wiki page on [shapes](https://github.com/retrogamer500/no-idea-engine/wiki/Shapes).
## Event Order and Depth
When an entity is added, or destroyed, the onCreate or onDestroy methods get called immediately. When a scene starts, the onCreate method is called for every entity before the beginScene method.

Every frame, the following events take place in this order:
1. beforeStep
2. step
3. afterStep
4. render

The order that each entity has their method called is determined by the depth of the entity. Entities with a greater depth are stepped and rendered first. When an entity's depth is modified, this will not take into effect until the next frame.

If you take advantage of the entity-component-system functionality, every system is executed between the beforeStep and step events.

## Method Documentation
#### General Methods
* `getSprite()` and `setSprite(Sprite sprite)`: Sets the entity's sprite. By default, the render method will draw this sprite as long as it is not null.
* `destroy()`: Destroys the entity.
* `getAlarms()`: Returns an alarm system which may be used to execute logic at a future time.
* `getGame()` and `getScene()`: Access the current game and scene.
* `isPersistent()` and `setPersistent(boolean persistent)`: Marks the entity as persistent. Persistent entities are transferred to the next scene unless they are destroyed.
* `getDepth()` and `setDepth(float depth)`: Gets and sets the depth of the entity.
* `nearest(Class<C> clazz)`: Returns the nearest entity of a particular class.
* `furthest(Class<C> clazz)`: Returns the furthest entity of a particular class.
* `nearest(Class<C> clazz, int count)`: Returns a list of the nearest N entities of a particular class.
* `distance(Entity other)`: Returns the distance between this entity and another.
* `distanceSqr(Entity other)`: Returns the square of the distance between this entity and another.
#### Event Methods
These methods are called by the scene and may be overridden in subclasses to implement custom behavior. When overriding these classes, you should always call the super method unless you really know what you are doing.
* `onCreate(G game, S scene)`: This method is called immediately after the entity is placed in the room. It is recommended that you place most of your creation logic here, rather than the constructor.
* `onDestroy(G game, S scene)`: This method is called immediately after a call to `destroy()`. Use this method to handle logic which should occur when the entity is destroyed.
* `beforeStep(G game, S scene, float delta)`: Called prior to the step event. The delta parameter is the number of milliseconds since the last frame.
* `step(G game, S scene, float delta)`: Called each frame the entity is in the scene, only after every entity has had their beforeStep method triggered.
* `afterStep(G game, S scene, float delta)`: Called after every entity's step event has been called.
* `render(G game, S scene, Renderer renderer)`: All rendering should take place within this method.
* `beginScene(G game, S scene)`: This method is called only for entities which are added to the scene in the scene's `beginState(G game)` method. Note that this method gets called on persistent entities when the get moved into a new scene.
* `endScene(G game, S scene)`: Called on every remaining entity when the scene finally ends.
#### Entity-Component-System Methods
* `addComponent(Component component)`: Adds a component to this entity.
* `removeComponent(Component component)`: Removes a specific component from this entity.
* `getComponents()`: Returns an immutable map containing all the components.
* `getComponent(Class<C> clazz)`: Retrieves a component, or null of it doesn't belong to this entity.
#### Position Methods
To use these methods, the entity must have an AbstractPositionComponent as a component. By default, an entity has one, so no need to worry unless you decide to really customize how things work. Many of the methods below which contain parameters for the X and Y position have versions which accept a Z parameter, plus another version which accepts a 3-vector.
* `getPos()`: Retrieve a vector representing the entity's position in 3D space.
* `setPos(Vector3fc v)`: Sets the entity's position based on a vector.
* `getX()` and `setX(float x)`: Sets the x position, in world coordinates.
* `getY()` and `setY(float y)`: Sets the y position, in world coordinates.
* `getZ()` and `setZ(float z)`: Sets the z position, in world coordinates.
* `setPos(float x, float y)`: Sets the entity's position in 2D space. This method is _very slightly_ faster than calling setX and setY separately. The reason for this is that the scene's broadphase collision system receives updates whenever an entity is repositioned, and by calling this method, you will only have to update the broadphase once.
* `move(float x, float y)`: Moves the entity by a relative amount.
* `move(SweepResult result)`: Moves this entity to the intersection point as determined by a sweep test.
#### Collision Methods
To use these methods, the entity must have a BasicCollisionComponent as a component. Once again, this is populated by default so it's not something you should need to worry about unless you decide to remove that component. As mentioned above, many of these methods have versions which accept 3 float coordinates, or 3-vectors.
* `getShape()` and `setShape(Shape shape)`:
* `getShapeOffsetX()` and `setShapeOffetX(float x)`: Sets the shape's offset from the origin of the entity.
* `getShapeOffsetY()` and `setShapeOffetY(float y)`: Sets the shape's offset from the origin of the entity.
* `getShapeOffsetZ()` and `setShapeOffetZ(float z)`: Sets the shape's offset from the origin of the entity.
* `createMaskFromSprite()`: If the entity has a sprite, this method sets the entity's mask to be a rectangle which encompasses its current sprite.
* `collidesWith(Class<? extends Entity> clazz)`: Returns a boolean whether there is a collision with a certain type of entity.
* `getCollision(Class<C> clazz)`: Returns an entity of a certain type which collides with this entity. Otherwise, if no entity collides with the caller, returns null.
* `getCollisionAt(Class<C> clazz, float x, float y)`: Returns an entity which collides with this one, assuming that this entity is moved to a certain location.
* `getCollisions(Class<C> clazz)`: Returns a list of entities of a certain type which collide with the caller.
* `getCollisionsAt(Class<C> clazz, float x, float y)`: Returns a list of entities which collide with this one, assuming that this entity is moved to a certain location.
* `placeMeeting(Class<? extends Entity> clazz, float x, float y)`: Returns whether a collision would occur at a certain location.
* `placeFree(Class<? extends Entity> clazz, float x, float y)`: Returns whether a certain location is free from collisions.
* `sweep(float vx, float vy, Class<E> clazz)`: Searches for intersections which would arise if you move the entity a certain amount. Returns a SweepResult object which contains the position of intersection, as well as methods for obtaining a reflection of the current velocity.
