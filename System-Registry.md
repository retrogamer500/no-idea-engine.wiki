### CollisionSystem
_requires [AbstractPositionComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractpositioncomponent), [AbstractCollisionComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractcollisioncomponent)_

Abstract system which resolves collisions for the scene.
Implementations:
* NaiveCollisionSystem - Reference implementation with N^2 performance.
* SpacialPartitionCollisionSystem - Preferred implementation. Performs well with entities of uniform size, where the majority of entities do not move. Settings may be tweaked to optimize performance.

### StepRenderSystem
_requires N/A_

System which calls the step and render method of each entity in the scene every step.