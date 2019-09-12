When using the built-in collision detection, the entity's collision component's shape is tested against all other entities in the scene. The engine contains a limited number of shapes, however a user is always able to specify their own shapes and how that shape is tested for intersection.

Each shape contains variables describing its shape, as well as its current position in the scene. Every time an entity moves, its shape's position is updated. Shapes can be tested for intersection against each other directly by calling `boolean collides = shape1.collidesWith(shape2);`.

## Shapes as Masks

If an entity contains a [collision component](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/state/entity/components/BasicCollisionComponent.java) (which it does by default), You can set the entities collision mask by calling `entity.setShape(shape)`. If the entity has a sprite, you can automatically give the entity a rectangular collision shape the same size as the sprite by calling `entity.createMaskFromSprite()`.

This collision mask can be offset from the origin of the entity by calling `entity.setShapeOffsetX(5.0)` or `entity.setShapeOffsetY(5.0)`.

With the mask set up, then any calls to the entity's collision methods like `collidesWith`, `getCollision`, `getCollisionAt`, `getCollisions`, or `getCollisionsAt` will return whether this entity intersects other entities in the scene.

Currently, modifying the fields of a collision mask on the fly isn't well supported. For example, modifying the width of a rectangular collision mask after it has been added to an entity will break the spacial partition collision broadphase. If you absolutely must do this, modify these fields between calls to the entity's beforeMotionSignal and afterMotionSignal.

## Creating a New Shape

To create a shape, simply extend [Shape.java](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/shape/Shape.java). You will have to implement methods for retrieving a bounding box and setting the position. Then you can specify an IntersectionHandler which determines how to check for intersection between this shapes and any others that it should interact with.

## Creating an IntersectionHandler

[IntersectionHandlers](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/shape/IntersectionHandler.java) are maintained by the engine in a 2D array where each row and column corresponds to a particular type of shape. When the engine tries to determine whether two shapes intersect, the particular element in the array is accessed and then the IntersectionHandler is evaluated.

Here is an example of an IntersectionHandler from [Point.java](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/shape/Point.java):

```java
ShapeIntersectionEngine.getInstance().addIntersectionHandler(Point.class, Circle.class, (point, circle) ->
    MathUtils.distanceSqr(circle.getX(), circle.getY(), point.getX(), point.getY()) <=
    (circle.getRadius()) * (circle.getRadius())
);
```

This IntersectionHandler manages intersection between two different shapes, a point and a circle. Note that handlers can also be set up to handle the intersection between two of the same shape. The final argument is an IntersectionHandler object, which here is written as a lambda.

This call to ShapeIntersectionEngine is within a static block at the bottom of Point.java. You can make this method call from anywhere as long as you add the handler prior to checking for intersections between that particular pair of shapes. Remember that this handler just needs to be set up once per shape-pair.

If the engine tries to check for intersections between two shapes which do not have a handler set up, then the intersection check will always return false. Handlers are associative-- if a handler exists between two shapes, then `a.collidesWith(b)` will use the same handler as `b.collidesWith(a)`.

## Creating an SweepHandler

While standard intersection tests only allow us to see if a shape intersects with another at a single position, swept intersections allow us to see if an intersection occurs anywhere between a shape's current position, and the desired position. This is very useful if the shape is moving large distances every frame, so we don't need to worry about the shape 'jumping' over a wall.

SweepHandlers are created in a similar way to intersection handlers, except that they use the SweepHandler class.

```java
ShapeIntersectionEngine.getInstance().addSweepHandler(Point.class, Rect.class, (result, point, velocity, rect) -> {
	//Within this method, we must do the following things to the result parameter:
	//Call result.clear(), which sets the sweep result to a default state where no intersection has occurred.
	//Then, we test for swept intersection mathematically.
	//If an intersection occurs, we need to set the following fields of the sweep result:
	//1) distance - must be set to a value between 0-1 which describes where in the motion the intersection happens.
	//2) shape - shape which is intersecting test shape (in this case it would be stored in the rect parameter)
	//3) normal - normal vector of the intersection
});
```

Currently swept intersections are only enabled between point-rect and rect-rect intersections, however additional tests can always be implemented by the engine user.