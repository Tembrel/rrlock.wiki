### DailyEvent

Find what's wrong with this API and fix it.
```java
/** Represents an event that takes place daily at a given clock time, with minute granularity. */
public interface DailyEvent {
    /** The scheduled hour of the event, in local time, 0 to 23 (8pm is 20). */
    int hour();
    /** The scheduled minute of the event, in local time, 0 to 59. */
    int minute();
    // ... other DailyEvent methods ...
}
```
Suggested solution: Replace `hour()` and  `minute()` with:
```java
    /** The scheduled local time of the event. */
    LocalTime localTime();
```

### Listener

Find what's wrong with this API and fix it.
```java
/** Kinds of birds */
public enum BirdType { ... }

/** A bird feeder that can be filled with food and emptied by bird visits. */
public interface BirdFeeder {
    /** Capacity of this feeder in food units. */
    int capacity();
    /** Add an amount of food (in food units) to the feeder. */
    void addFood(int amountAdded);
    /** Record visit by bird of given type where given amount is eaten. */
    void visit(BirdType bird, int amountEaten);
    /** Listen for food added events. */
    void onFoodAdded(FoodAddedEventListener listener);
    /** Listen for bird visit events. */
    void onBirdVisit(BirdVisitEventListener listener);
}

/** The event of food being added to a bird feeder. */
public class FoodAddedEvent {
    // accessor methods for how much was added
    // and what the final amount was
}

/** The event of a bird feeder being visited. */
public class BirdVisitEvent {
    // accessor methods for how much food was eaten
    // and what kind of bird visited
}

/** Listener for food added events. */
public interface FoodAddedEventListener {
    void notify(FoodAddedEvent event);
}

/** Listener for bird visit events. */
public interface BirdVisitEventListener {
    void notify(BirdVisitEvent event);
}
```
Suggested solution: Remove the listener interfaces and use `Consumer`.   
```java
    void onFoodAdded(Consumer<FoodAddedEvent> action);
    void onBirdVisit(Consumer<BirdVisitEvent> action);
```

### Overspecified
Fix this:
```java
public class Stats {
    /** Drains this set of statistics into the given map. */
    public void drainTo(ConcurrentHashMap<StatType, StatValue> into);
    // ... other Stats methods ...
}
```
Answer is to change `ConcurrentHashMap` to `ConcurrentMap`.
