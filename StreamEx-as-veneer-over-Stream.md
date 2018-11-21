It's not an exaggeration to say that the Streams API changed the way I program in Java and has improved my codebase significantly. The downside is a steep learning curve made steeper by the fact that there are some lacunae in the API that make common operations more difficult or verbose than they should be. Enter StreamEx, which fills those lacunae admirably.

Most importantly, StreamEx implements Iterable and can be constructed from Iterator, making it easy to go between stream and iterative styles.

StreamEx has many more static construction methods than Stream, including
- from an indexed range of an array,
- from an Optional,
- from a Spliterator,
- from the keys (or values) of a Map, and
- lines from a Reader or a Path.

One very handy static construction method is `produce`, which, as the javadoc puts it, "is particularly useful when producer changes the mutable object which should be left in known state after the full stream consumption." You can use this in Java 8 to get the effect of `Matcher.results()` (which returns `Stream<MatchResult>` but was only introduced in Java 9):
```java
    public static StreamEx<MatchResult> results(Matcher matcher) {
        return StreamEx.produce(action -> {
            if (matcher.find()) {
                action.accept(matcher.toMatchResult());
                return true;
            }
            return false;
        });
    }
```

There are common terminal operations that are so common that StreamEx promotes them to methods:

- joining (short for `collect(joining(...))`)
- groupingBy, groupingTo (short for `collect(groupingBy(...))`
- remove (opposite of filter)
- toList, toSet (short for `collect(toList())`, `collect(toSet())`)

It's not that you can't program without `remove`, say. It's that I used to waste valuable time writing something like this:
```java
List<String> nonEmpty = stringList.stream()
    .filter(s -> !s.isEmpty())
    .collect(toList());
```
when I could have written:
```java
List<String> nonEmpty = StreamEx.of(stringList)
    .remove(String::isEmpty)
    .toList();
```
It might not seem like much, but when you do this a lot, the thorniness of the former can build up to near-unintelligibility. The latter reads more naturally.

One of the biggest holes in Streams is that they don't play well with Map. StreamEx has a special case for streams of Map entries, called `EntryStream`. You can construct one from a Map, and it has a `toMap` method. You can filter/remove/map keys and values independently, and there are various of ways of going between StreamEx and EntryStream fluently.

Another hole: There's no easy way to zip two Streams together, but StreamEx provides both a way to zip using a binary function that combines each pair and to zip into an EntryStream.

While my list of plugged holes here is not exhaustive, I will testify that the StreamEx API is frighteningly complete. That might be its biggest problem, in fact: You can't get your head around all of it, you just have to trust that what you need will be there. And it will be.

There are more advanced things that I won't say address specific holes in the Streams API, but that would be next to impossible to do with raw Streams. I'll mention one: `headTail`. This one is not for the faint of heart, but it allows you to write what looks superficially like recursive calls to StreamEx-producing methods but doesn't actually use up the stack.

Some of the facilities that StreamEx provided have made their way into Streams:

- dropWhile and takeWhile
- ofNullable
- 3 argument form of iterate

I can only hope that the trend will continue.
