# Funs (Functions)

**Have lots of fun with Funs!**

Functions class contains methods that can be used with other functions or Stream API (or other Monads).

To use it, just do static import of `cc.kevinlee.functional.Functions`.

```java
import static cc.kevinlee.functional.Funs.*;
```


## `isNull()`
`isNull()` method returns a `Predicate` which checks if the given parameter is `null`.

```java
System.out.println(isNull().test(null));    // true
System.out.println(isNull().test(1));       // false
System.out.println(isNull().test("abc"));   // false
```

* It can be useful when using Stream.

```java
final List<String> listOfNull =
    Arrays.asList("a", "b", null, "c", null, null, "d")
        .stream()
        .filter(isNull())
        .collect(toList());

System.out.println("null found: " + listOfNull.size());
```

* Result:

```
null found:3
```

## `isNotNull()`
`isNotNull()` method returns a `Predicate` which checks if the given parameter is not `null`.

```java
System.out.println(isNotNull().test(null));   // false
System.out.println(isNotNull().test(1));      // true
System.out.println(isNotNull().test("abc"));  // true
```

* It can be useful when using Stream.

```java
final List<String> listOfNotNullString =
    Arrays.asList("a", "b", null, "c", null, null, "d")
        .stream()
        .filter(isNotNull())
        .collect(toList());

System.out.println("list of not null String values: " + listOfNotNullString);
```

* Result:

```
[a,b,c,d]
```

## `reversed()`
`reversed()` returns a `Comparator` which imposes the reversed order of the given Comparator.

