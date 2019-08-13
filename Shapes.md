When using the built-in collision detection, the entity's collision component's shape is tested against all other entities in the scene. The engine contains a limited number of shapes, however a user is always able to specify their own shapes and how that shape is tested for intersection.

Each shape contains variables describing its shape, as well as its current position in the scene. Every time an entity moves, its shape's position is updated.

## Creating a new shape

To create a shape, simply extend [Shape.java](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/shape/Shape.java). You will have to implement methods for retrieving a bounding box and setting the position. Then you can specify an IntersectionHandler which determines how to check for intersection between two shapes.

## Creating an IntersectionHandler

[IntersectionHandlers](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/shape/IntersectionHandler.java) are maintained by the engine in a 2D array where each row and column corresponds to a particular type of shape. When the engine tries to determine whether two shapes intersect, the particular element in the array is accessed and then the IntersectionHandler is evaluated.

Here is an example of an IntersectionHandler from [Point.java](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/shape/Point.java):

````
ShapeIntersectionEngine.addHandler(Point.class, Circle.class, (point, circle) ->
    MathUtils.distanceSqr(circle.getX(), circle.getY(), point.getX(), point.getY()) <=
    (circle.getRadius()) * (circle.getRadius())
);
````

This IntersectionHandler manages intersection between two different shapes, a point and a circle. Note that handlers can also be set up to handle the intersection between two of the same shape. The final argument is an IntersectionHandler object, which here is written as a lambda.

This call to ShapeIntersectionEngine is within a static block at the bottom of Point.java. You can make this method call from anywhere as long as you add the handler prior to checking for intersections between that particular pair of shapes. Remember that this handler just needs to be set up once per shape-pair.

If the engine tries to check for intersections between two shapes which do not have a handler set up, then the intersection check will always return false.