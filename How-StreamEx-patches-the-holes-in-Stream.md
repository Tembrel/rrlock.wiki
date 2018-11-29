It's not an exaggeration to say that the Streams API changed the way I program in Java and has improved my codebase significantly. The downside is a steep learning curve made steeper by the fact that there are some lacunae in the API that make common operations more difficult or verbose than they should be. Enter StreamEx, which fills those lacunae admirably.

## Holes in the Streams API

### Stream does not implement Iterable

Because Stream does not implement Iterable, even though it has an `iterator` method, you cannot easily iterate over a Stream in a for-each loop or in any other context expecting an Iterable. This has the effect of segregating streamy and iterative approaches even when they can work together effectively.

__Aside:__ In particular, this means that API designers who would like to give client code the option of using either streamy or iterative traversal of some result are forced to present the result as a collection (which could be wasteful if the collection is large and you only need to traverse a small portion of it) or to provide separate methods for each return type (or to pick one and hope the client can manage).

There's no way to get around this, but StreamEx can help you cope: StreamEx implements Iterable and can be constructed from Iterator, making it easy to go between stream and iterative styles. You can pass a StreamEx instance into a context expecting an Iterable or (unsurprisingly) into one expecting a Stream, and you can collect the elements of a StreamEx into whatever collection type a context requires. Whatever an API gives you as a result value, you can construct a StreamEx instance from it. If you're handed Iterable `it`, use `StreamEx.of(it.iterator())`. If you're handed a Collection, a Stream, or an array `x`, use `StreamEx.of(x)`.

Which brings up another point.

### More flexible construction

A Stream can be constructed in essentially only three ways: From a collection (using `stream()`), from an array of elements (or a single element), or using a `Stream.Builder`. (There are also `generate` and `iterate` methods, but these are less commonly useful.)

StreamEx has many more static construction methods than Stream, including
- from an indexed range of an array,
- from an Optional,
- from a Spliterator,
- from the keys (or values) of a Map, and
- lines from a Reader or a Path.

(Streams are necessarily limited by a need to avoid dependencies. The standard library has a way to achieve that last one, and the second to last one isn't at all hard to achieve without StreamEx, but both are convenient to have. It's nice that they are immediately discoverable from the StreamEx docs.)

This is just a selection; there are many more. For example, one very handy static construction method is `produce`, which, as the javadoc puts it, "is particularly useful when producer changes the mutable object which should be left in known state after the full stream consumption." You can use this in Java 8 to get the effect of `Matcher.results()` (which returns `Stream<MatchResult>` but was only introduced in Java 9):
```java
public static Stream<MatchResult> results(Matcher matcher) {
    return StreamEx.produce(action -> {
	if (matcher.find()) {
	    action.accept(matcher.toMatchResult());
	    return true;
	}
	return false;
    });
}
```
For another example, see the EntryStream section below.

### Append and prepend

While you can `concat` two streams or build a stream out of elements with `Stream.Builder`, the code required to build a stream out of a mix of elements and streams is non-uniform and hard to read (and write). StreamEx solves this with `append` and `prepend`, which take either streams or elements (or arrays/collections of elements) as arguments. Adding an element to the beginning of a list non-destructively becomes trivial:
```java
List<String> options = StreamEx.of(words)
    .prepend("<Select a word below>")
    .toList();
```
This example also demonstrates a StreamEx shortcut, `toList`.

### Shortcuts

StreamEx promotes some common expressions to fluent operations:

- `remove` (opposite of `filter`)
- `joining` (short for `collect(joining(...))`)
- `groupingBy`, `groupingTo` (short for `collect(groupingBy(...))`
- `toList`, `toSet` (short for `collect(toList())`, `collect(toSet())`)

It's not that you can't program without these shortcuts. It's that I used to waste valuable time writing something like this:
```java
String joined = stringList.stream()
    .filter(s -> s != null && !s.isEmpty())
    .collect(joining(", "));
```
when I could have written:
```java
String joined = StreamEx.of(stringList)
    .nonNull()
    .remove(String::isEmpty)
    .joining(", ");
```
It might not seem like much, but when you do this a lot, the thorniness of the former can build up to near-unintelligibility. The latter reads more naturally.

### EntryStream

One of the biggest holes in Streams is that they don't play well with Map. StreamEx has a special case for streams of Map entries, called `EntryStream`. You can construct one from a Map, and it has a `toMap` method. You can filter/remove/map keys and values independently, and there are various of ways of going between StreamEx and EntryStream fluently.

Here's an example of using `EntryStream` to construct a Guava graph:
```java
ImmutableValueGraph<Seat, Integer> seatGraph(List<Seat> seats) {
    MutableValueGraph<Seat, Integer> graph = ValueGraphBuilder.undirected().build();
    seats.stream().forEach(graph::addNode);
    EntryStream.ofPairs(seats)
        .filterKeyValue(this::hasEdge)
        .forKeyValue((a, b) -> addEdge(graph, a, b));
    return ImmutableValueGraph.copyOf(graph);
}
```
Here is a more complicated example that takes a Guava ListMultimap from the ID of a (theatrical) event to the payment histories of orders that include tickets for that event, and produces an ImmutableSortedMap from ID to a summary payment history for that event, where the keys are sorted chronologically by the time of event. Note that we use StreamEx in the `mapToValue` operation even though we aren't using any StreamEx-specific methods, because we are passing the result to a context expecting Iterable.
```java
public ImmutableSortedMap<String, PaymentHistory> getEventSummaries(
	    String accountName, ListMultimap<String, PaymentHistory> histories) {
    return EntryStream.of(histories.asMap())
	.mapToValue((eventId, eventHistories) -> new PaymentHistory(
	    accountName,
	    StreamEx.of(eventHistories) // PaymentHistory ctor takes Iterable
		.map(history -> history.getEntrySum(eventId))
		.sorted(BY_CREATION)
	))
	.collect(toImmutableSortedMap(
	    chronologically(accountName, searchIndex.getEventEntries()),
	    e -> e.getKey(),
	    e -> e.getValue()
	));
}
```

### Zip

Another hole: There's no easy way to zip two Streams together, but StreamEx provides both a way to zip using a binary function that combines each pair and to zip into an EntryStream.

### User-defined fluent operations

You can't extend Streams with user-defined fluent operations. If you want to wrap some common behavior into an operation you have to give up on fluency. This has the effect of discouraging users from factoring out common behavior in the first place, because the loss of fluency makes for code that is hard to read and maintain.

StreamEx provides a reasonable workaround for this: the `chain` operation, which takes a function on streams and applies it fluently. For example, where you might have written `myFun(streamex)` you can write `streamex.chain(this::myFun)`. This short example isn't an improvement, but consider `myFun(streamex.map(...)).filter(...)` versus `streamex.map(...).chain(this::myFun).filter(...)` and then think about longer fluent expressions.

## Documentation

While my list of plugged holes here is not exhaustive, I will testify that the StreamEx API is frighteningly complete. That might be its biggest problem, in fact: You can't get your head around all of it, you just have to trust that what you need will be there. And it will be.

But with StreamEx, as with Stream, you will initially have a hard time finding what you need. One aspect that should be better documented is how method name patterns can reduce the cognitive burden imposed by the StreamEx API. A few examples:
- `...By` methods take a `Function` or `Predicate` that maps stream elements to some kind of classification value.
  For example:
  * `.removeBy(String::toLowerCase, "waldo")` filters out string elements that are `waldo` when lower-cased;
  * `.groupingBy(String::length)` produces a map from an integer to a list of string elements of that length;
  * `.sortedBy(String::length)` sorts stream elements by length.
- `...To` methods take a `Supplier` argument that provides a container for results, where the version without
  the `-To` uses a default container. For example, `.groupingTo(String::length, ArrayDeque::new)` is like the
  `groupingBy` example above, except that the resulting map values are `ArrayDeque` instead of `List`.
  (There is no `groupingByTo`, however; it's just `groupingTo`, since the latter is unambiguous.)
- There are bewilderingly many mapping methods in both `StreamEx` and `EntryStream`, but they break
  into groups:
  * `map...` methods map one element to a new element, possibly of a different type.
  * `flatMap...` methods map one element to a stream of elements.
  * `(map|flatMap)ToEntry` methods of `StreamEx` convert the pipeline into an `EntryStream` pipeline.
  * `(map|flatMap)KeyValue` methods of `EntryStream` convert the pipeline into a `StreamEx` pipeline.
  * `(map|flatMap)(Keys|Values)` methods of `EntryStream` map keys to new keys (or streams of keys) or
    values to new values (or streams of values).
  * `(map|flatMap)To(Key|Value)` methods of `EntryStream` map key-value pairs to new keys (or streams
    of keys) or to new values (or streams of values). The difference with the preceding item is that
    these methods take a `BiFunction` to handle key and value inputs and the preceding methods take `Function`
    to handle key __or__ value inputs.
  * `(map|flatMap)To(Int|Long|Double|Obj)` methods convert among `StreamEx` and the various primitive flavors
    `(Int|Long|Double)StreamEx`.


## Advanced features

There are more advanced things that I won't say address specific holes in the Streams API, but that would be next to impossible to do with raw Streams. 

### `headTail`

The `headTail` operation is not for the faint of heart, but it allows you to write what looks superficially like recursive calls to StreamEx-producing methods but doesn't actually use up the stack. It takes advantage of certain operations being *tail stream optimized*, allowing `headTail` to shorten the call stack when the return value is the result of a recursive call.

### Quasi-intermediate operations

Stream pipelines are limited to being either entirely parallel or entirely sequential. StreamEx introduces the notion of *quasi-intermediate operations*, which allow you switch the handling of a pipeline from parallel to sequential (or vice versa) midway through a pipeline. They also you to prevent an unordered collector from treating an ordered stream as unordered all the way through the pipeline.

### Efficient primitive collectors

Mutable reductions on primitive streams use boxed values, which is inefficient. StreamEx provides primitive collectors that avoid boxing as much as possible.

### Short-circuiting collectors

Standard collectors have no way to short-circuit when there is no need to process any more elements. StreamEx introduces short-circuiting collectors.

## Evolution of Streams API

Some of the facilities that StreamEx provided have made their way into Streams:

- dropWhile and takeWhile
- ofNullable
- 3 argument form of iterate

I can only hope that the trend will continue.
