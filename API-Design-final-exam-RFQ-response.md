### DailyEvent

Find what's wrong with this API and fix it.
```java
/** Represents an event that takes place daily at a given clock time, with minute granularity. */
public interface DailyEvent {
    /** The scheduled hour of the event, in local time, 0 to 23 (8pm is 20). */
    int hour();
    /** The schedule minute of the event, in local time, 0 to 59. */
    int minute();
    // ... other DailyEvent methods ...
}
```
