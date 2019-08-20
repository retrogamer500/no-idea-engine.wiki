Alarms are an easy way to execute an action after a set period of time. Alarms may be either repeatable, or can can be triggered only once. Alarms are created by calling a method which exists in an alarm system. Alarm systems exist for the game, each game state, and each entity.

Time only passes for an alarm if the game, game state, or entity is active. For example, if an entity is destroyed, then the alarm will no longer tick and its action will not execute. If an alarm has not been triggered, but you wish to permanently disable it, you can call `alarm.setActive(false)`.

Once an alarm is set as inactive, it will be removed from the alarm system. It will not tick again until it is both enabled, and added back to the alarm system.

## Creating an Alarm

There are several ways to create an alarm. Note that the examples below create an alarm associated with an entity, but it is just as easy to add an alarm to a game or a state.

```java
//Shorthand way to create an alarm
entity.getAlarmSystem().add(100, ()->{
    System.out.println("Alarm triggered!");
});
```

```java
//Explicitly creating an alarm, the second parameter is whether it should repeat or not
Alarm alarm = new Alarm(100, false, ()->{
    System.out.println("Alarm triggered!");
});
entity.getAlarmSystem().add(alarm);
```

## Creating a Repeating Alarm

These alarms will repeat until either they are manually deactivated, or the game, entity or scene ends.

```java
//The second parameter marks the alarm as repeatable
entity.getAlarmSystem().add(100, true, ()->{
    System.out.println("Alarm triggered!");
});
```

```java
Alarm alarm = new Alarm(100, true, ()->{
    System.out.println("Alarm triggered!");
});
entity.getAlarmSystem().add(alarm);
```