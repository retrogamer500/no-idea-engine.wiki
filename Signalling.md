This engine does not currently have a message queue, however there are easy ways to create events and subscribe to these events.

## Signals

A [signal](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/utils/messaging/Signal.java) represents an event that can be sent out to all of its listeners. To create a new signal, simply subclass this class. This class's generics represent which object gets sent as data to the listeners when the signal is fired. Then create a new instance of this subclass.

To fire off a signal, call the signal's `dispatch` method and pass in the message payload.

## Listeners

If you have a class which you wish to subscribe to these signals, then extend the [Listener](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/utils/messaging/Listener.java) interface. Then subscribe to a signal with `entity.getAfterMotionSignal().subscribe(this);`. Then in the implemented `receive` method, handle what needs to be done when the signal is received.

Internally, the signal contains a list of weak references to subscribed listeners. This way, if other references to the listener are removed, the listener will be garbage collected even if subscriptions are still active. However, it still is best practices to call the signal's `unsubscribe` method when you are no longer in receiving events.

## Existing Signals Within Entity

Entity objects contain a list of existing signals which you may subscribe to:

#### entity.getComponentAddedSignal()
This signal is triggered when a component is added to the entity.
#### entity.getComponentRemovedSignal()
This signal is triggered when a component is removed from the entity.
#### entity.getDepthChangedSignal()
This signal is triggered when the depth of the entity changes.
#### entity.getDestructionSignal()
This signal is triggered when the entity is destroyed.
#### entity.getBeforeMotionSignal()
This signal is called before the entity is moved, or before the entity's collision mask or offset is modified.
#### entity.getAfterMotionSignal()
This signal is called after the entity is moved, or after the entity's collision mask or offset is modified.
