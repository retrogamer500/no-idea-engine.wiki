Below is a list of entity systems which the base engine contains. Additional systems can always be implemented by the game programmer.

_Systems marked with an asterisk are added to Scene sub-classes by default unless explicitly unregistered_

### CollisionSystem
_requires [AbstractPositionComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractpositioncomponent), [AbstractCollisionComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractcollisioncomponent)_

Abstract system which resolves collisions for the scene. This system typically does not perform any action per frame, but rather is queried by the scene to test for collisions.
Implementations:
* NaiveCollisionSystem - Reference implementation with N^2 performance. Better performance and memory for scenes with very few entities.
* SpacialPartitionCollisionSystem* - Preferred implementation. Performs well with entities of uniform size, where the majority of entities do not move. Settings may be tweaked to optimize performance.

### StepRenderSystem*
_requires N/A_

System which calls the step and render method of each entity in the scene every step.

### FirstPersonCameraSystem
_requires [AbstractPositionComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractpositioncomponent), [FirstPersonCameraComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractcameracomponent)_

System which allows a 3D camera to be controlled via the mouse.

### FreeMovementSystem
_requires [AbstractPositionComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractpositioncomponent), [FreeMovementComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#freemovementcomponent), [AbstractCameraComponent](https://github.com/retrogamer500/no-idea-engine/wiki/Component-Registry#abstractcameracomponent)_

System which can move a camera freely. Behaves similarly to the free motion camera in the Source engine.