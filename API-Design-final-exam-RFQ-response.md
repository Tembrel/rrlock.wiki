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
/** A bird feeder that can be visited by birds. */
public interface BirdFeeder {
    /** Record visit by bird of given type. */
    void birdVisited(Instant timestamp, BirdType birdType);
    /** Listen for bird visit events. */
    void onBirdVisit(BirdVisitEventListener listener);
}

/** The event of a bird feeder being visited. */
public class BirdVisitEvent {
    /** The time of the visit. */
    public Instant timestamp() { ... }
    
    /** The type of bird visiting. */
    public BirdType birdType() { ... }
    
    // ...
}

/** Listener for bird visit events. */
public interface BirdVisitEventListener {
    void notify(BirdVisitEvent event);
}

// Sample usage:
    BirdFeeder feeder = ...;
    feeder.onBirdVisit(e -> {
        Instant timestamp = e.timestamp();
        BirdType birdType = e.birdType();
        // do something with timestamp and birdType
    });
```
Suggested solution: Remove the listener and event types and use `BiConsumer`.   
```java
    void onBirdVisit(BiConsumer<Instant, BirdType> action);
```
The sample usage above is now cleaner:
```java
    feeder.onBirdVisit((timestamp, birdType) -> {
        // do something with timestamp and birdType
    });
```

#### Follow-up

How would your answer change if you wanted to include the amount
of food eaten with each visit?

Suggested answer: If you want to carry more than two pieces of
information, consider either of these:

- Restore the event type, add `amountEaten` accessor, and use `Consumer<BirdVisitEvent>`.
- Use a listener type with a method that takes as many arguments
  as there are items, e.g.:
  
  ```java
  public interface BirdVisitListener {
      void notify(Instant timestamp, BirdType birdType, int amountEaten);
  }
  ````

### Overspecified

Make one simple change to this API to improve it.
```java
public class Statistics {
    /**
     * Asynchronously puts a weakly-consistent snapshot of Statistics into
     * the given shared map. (StatType is an enum, and there is a StatValue
     * for each StatType.)
     */
    public void snapshot(ConcurrentHashMap<StatType, StatValue> into);
    
    // ... other methods ...
}
```
Suggested fix: Change `ConcurrentHashMap` to `ConcurrentMap`; no need to
use a concrete type here. Using `Map` is not sufficient, because the map
might be shared by different threads.

This might have a different answer if the key set weren't always the same.

### Account/user

Fix this: Accounts have users, and user ids are unique for a given account, but not in general.
```java
    /** Takes account and user in {@code <account>/<user>} form and returns metadata for user. */
    Optional<UserMetadata> userMetadata(String accountUser);

    /** Return users of an account in {@code <account>/<user>} form. */
    List<String> users(String account);
```
Suggested fix: Add a `UserKey` type that encapsulates account and user ids.
