### CollisionSystem
_requires BasicCollisionComponent, AbstractPositionComponent_

Abstract system which resolves collisions for the scene.
Implementations:
* NaiveCollisionSystem - Reference implementation with N^2 performance.
* SpacialPartitionCollisionSystem - Preferred implementation. Performs well with entities of uniform size, where the majority of entities do not move. Settings may be tweaked to optimize performance.