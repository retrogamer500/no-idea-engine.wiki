In Java, creating objects on the heap is generally fairly expensive and pollutes memory which causes garbage collection to run longer. Even with modern JVMs, this is still an issue, although less so than in the past. Regarding object allocation, this engine follows this philosophy:

* Avoid allocating memory in processes that run many times every frame (or may be called many times every frame).
* Allocating memory on Entity creation is acceptable, since entities will typically last thousands of frames.

The goal is to try to meet the middle ground where the code follows Java conventions and style as much as possible, while also being highly performant.

Many entity-related methods return objects which must be allocated on the heap. In this scenario, two copies of these methods may exist:

1) A copy which requires an instance of the return value to be passed into the first parameter of the method. This way, the implementer of the engine may worry about memory allocation.
2) A copy which always returns a static copy of the return value. Calling this version of the method is straightforward, but one must keep in mind that the result may be overwritten by subsequent calls to engine methods.