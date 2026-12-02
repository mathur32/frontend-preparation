# Java 8 Complete Interview Notes — Fresher to 10 Years

> A practical Java 8 guide covering core features, Stream API, internal working, real-world backend use cases, pattern printing with Streams, and interview questions from 1 to 10 years of experience.

---

## Table of Contents

1. [Java 8 Overview](#1-java-8-overview)
2. [Lambda Expressions](#2-lambda-expressions)
3. [Functional Interfaces](#3-functional-interfaces)
4. [Predicate](#4-predicate)
5. [Function](#5-function)
6. [Consumer](#6-consumer)
7. [Supplier](#7-supplier)
8. [UnaryOperator and BinaryOperator](#8-unaryoperator-and-binaryoperator)
9. [Method References](#9-method-references)
10. [Default and Static Interface Methods](#10-default-and-static-interface-methods)
11. [Optional](#11-optional)
12. [Stream API](#12-stream-api)
13. [All Important Stream Methods](#13-all-important-stream-methods)
14. [Stream Internal Working](#14-stream-internal-working)
15. [Lazy Evaluation](#15-lazy-evaluation)
16. [Short-Circuiting](#16-short-circuiting)
17. [Stateless vs Stateful Operations](#17-stateless-vs-stateful-operations)
18. [Primitive Streams](#18-primitive-streams)
19. [Collectors](#19-collectors)
20. [Grouping and Partitioning](#20-grouping-and-partitioning)
21. [reduce vs collect](#21-reduce-vs-collect)
22. [Parallel Streams](#22-parallel-streams)
23. [Spliterator](#23-spliterator)
24. [Java 8 Date and Time API](#24-java-8-date-and-time-api)
25. [CompletableFuture](#25-completablefuture)
26. [Real-World Spring Boot Use Cases](#26-real-world-spring-boot-use-cases)
27. [Pattern Printing Using Streams](#27-pattern-printing-using-streams)
28. [Java 8 Coding Interview Problems](#28-java-8-coding-interview-problems)
29. [Interview Questions: 1–2 Years](#29-interview-questions-1-2-years)
30. [Interview Questions: 2–3 Years](#30-interview-questions-2-3-years)
31. [Interview Questions: 3–5 Years](#31-interview-questions-3-5-years)
32. [Interview Questions: 5–7 Years](#32-interview-questions-5-7-years)
33. [Interview Questions: 7–10 Years](#33-interview-questions-7-10-years)
34. [Senior-Level Scenario Questions](#34-senior-level-scenario-questions)
35. [Final Revision Checklist](#35-final-revision-checklist)

---

# 1. Java 8 Overview

Java 8 was a major release because it introduced a more functional programming style while keeping Java object-oriented.

### Major Java 8 features

| Feature | Purpose |
|---|---|
| Lambda expressions | Pass behavior as data |
| Functional interfaces | Represent a single operation |
| Stream API | Declarative data processing |
| Method references | Shorter lambda syntax |
| Default methods | Add behavior to interfaces |
| Static interface methods | Utility behavior inside interfaces |
| Optional | Represent potentially absent values |
| Date/Time API | Better immutable date/time handling |
| CompletableFuture | Asynchronous programming |
| Collectors | Accumulate Stream results |

### Pre-Java 8 vs Java 8

Before:

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

for (Integer number : numbers) {
    if (number % 2 == 0) {
        System.out.println(number);
    }
}
```

Java 8:

```java
numbers.stream()
       .filter(number -> number % 2 == 0)
       .forEach(number -> System.out.println(number));
```

The second version describes **what** should happen instead of manually describing every iteration step.

---

# 2. Lambda Expressions

A lambda represents behavior.

### Syntax

```java
(parameters) -> expression
```

or:

```java
(parameters) -> {
    // statements
}
```

Example:

```java
(int a, int b) -> a + b
```

A lambda normally works with a functional interface.

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}
```

Usage:

```java
Calculator calculator = (a, b) -> a + b;

System.out.println(calculator.calculate(10, 20));
```

Output:

```text
30
```

## Why Lambda?

Without lambda:

```java
Calculator calculator = new Calculator() {
    @Override
    public int calculate(int a, int b) {
        return a + b;
    }
};
```

With lambda:

```java
Calculator calculator = (a, b) -> a + b;
```

### Internal idea

The JVM uses mechanisms such as `invokedynamic` and `LambdaMetafactory` to implement lambda expressions. A lambda should not simply be explained as "the compiler always creates an anonymous inner class."

### Interview questions

1. What is a lambda expression?
2. Why was lambda introduced?
3. Can a lambda exist without a functional interface target?
4. Can a lambda access local variables?
5. Why must captured local variables be final or effectively final?
6. How is lambda implementation different from an anonymous inner class?
7. What is `invokedynamic`?

---

# 3. Functional Interfaces

A functional interface has exactly **one abstract method**.

```java
@FunctionalInterface
interface PaymentProcessor {
    void process(double amount);
}
```

Usage:

```java
PaymentProcessor processor =
        amount -> System.out.println("Processing " + amount);

processor.process(5000);
```

`@FunctionalInterface` is not mandatory, but it tells the compiler to verify that the interface remains functional.

## Built-in functional interfaces

| Interface | Input | Output | Main method |
|---|---|---|---|
| Predicate<T> | T | boolean | test() |
| Function<T,R> | T | R | apply() |
| Consumer<T> | T | void | accept() |
| Supplier<T> | none | T | get() |
| UnaryOperator<T> | T | T | apply() |
| BinaryOperator<T> | T,T | T | apply() |

---

# 4. Predicate

A Predicate answers a yes/no question.

```java
Predicate<Integer> greaterThan10 =
        number -> number > 10;

System.out.println(greaterThan10.test(20));
```

Output:

```text
true
```

Important methods:

```java
test()
and()
or()
negate()
```

Example:

```java
Predicate<Integer> greaterThan10 =
        number -> number > 10;

Predicate<Integer> even =
        number -> number % 2 == 0;

Predicate<Integer> condition =
        greaterThan10.and(even);

System.out.println(condition.test(20));
```

### Real-world

```java
Predicate<Order> completed =
        order -> "COMPLETED".equals(order.getStatus());

Predicate<Order> expensive =
        order -> order.getAmount() > 10000;

orders.stream()
      .filter(completed.and(expensive))
      .forEach(order -> process(order));
```

---

# 5. Function

A Function transforms one value into another.

```java
Function<String, Integer> length =
        value -> value.length();

System.out.println(length.apply("Gautam"));
```

Important methods:

```java
apply()
andThen()
compose()
identity()
```

### andThen

```java
Function<Integer, Integer> multiply =
        number -> number * 2;

Function<Integer, Integer> add =
        number -> number + 10;

int result =
        multiply.andThen(add).apply(5);
```

Execution:

```text
5
 ↓ multiply
10
 ↓ add
20
```

### compose

```java
int result =
        multiply.compose(add).apply(5);
```

Execution:

```text
5
 ↓ add
15
 ↓ multiply
30
```

### Interview question

What is the difference between `andThen()` and `compose()`?

Answer:

```text
andThen:   firstFunction -> secondFunction
compose:   secondFunction -> firstFunction
```

---

# 6. Consumer

Consumer accepts a value and returns nothing.

```java
Consumer<String> printer =
        value -> System.out.println(value);

printer.accept("Gautam");
```

Real-world:

```java
users.forEach(user -> sendEmail(user));
```

`forEach` accepts a Consumer.

---

# 7. Supplier

Supplier takes no input and produces a value.

```java
Supplier<Double> randomNumber =
        () -> Math.random();

System.out.println(randomNumber.get());
```

Real-world:

```java
Supplier<Connection> connectionSupplier =
        () -> createConnection();
```

Useful when a value should be generated lazily.

---

# 8. UnaryOperator and BinaryOperator

## UnaryOperator

Input and output are the same type.

```java
UnaryOperator<Integer> square =
        number -> number * number;
```

Conceptually:

```text
Function<Integer, Integer>
```

## BinaryOperator

Two values of the same type produce the same type.

```java
BinaryOperator<Integer> sum =
        (a, b) -> a + b;
```

This is especially useful with `reduce()`.

---

# 9. Method References

There are four common forms.

## 9.1 Static method

```java
Integer::parseInt
```

Equivalent:

```java
value -> Integer.parseInt(value)
```

## 9.2 Instance method of a particular object

```java
System.out::println
```

Equivalent:

```java
value -> System.out.println(value)
```

## 9.3 Instance method of arbitrary object

```java
String::length
```

Equivalent:

```java
value -> value.length()
```

## 9.4 Constructor reference

```java
ArrayList::new
```

Equivalent:

```java
() -> new ArrayList<>()
```

### Learning recommendation

When learning Streams, first understand the lambda version:

```java
.map(user -> user.getName())
```

Then learn the shorter equivalent:

```java
.map(User::getName)
```

---

# 10. Default and Static Interface Methods

## Default method

Java 8 allows an interface to provide an implementation.

```java
interface Vehicle {

    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }
}
```

### Why?

Suppose an interface is implemented by hundreds of classes.

Adding a new abstract method would force every implementation to change.

A default method can provide backward-compatible behavior.

## Static interface method

```java
interface Utility {

    static void print() {
        System.out.println("Hello");
    }
}
```

Call:

```java
Utility.print();
```

The static method belongs to the interface, not to implementing objects.

---

# 11. Optional

`Optional<T>` represents a value that may or may not exist.

Instead of:

```java
User user = repository.findUser(id);

if (user != null) {
    return user.getName();
}
```

you may have:

```java
Optional<User> user =
        repository.findUser(id);
```

Then:

```java
user.ifPresent(
        value -> System.out.println(value.getName())
);
```

## Important Optional methods

### empty()

```java
Optional<String> value =
        Optional.empty();
```

### of()

```java
Optional<String> value =
        Optional.of("Gautam");
```

`of(null)` throws `NullPointerException`.

### ofNullable()

```java
Optional<String> value =
        Optional.ofNullable(name);
```

Accepts null.

### isPresent()

```java
if (value.isPresent()) {
    System.out.println(value.get());
}
```

### ifPresent()

```java
value.ifPresent(
        data -> System.out.println(data)
);
```

### orElse()

```java
String name =
        value.orElse("Unknown");
```

Important:

`orElse()` evaluates its fallback argument eagerly.

### orElseGet()

```java
String name =
        value.orElseGet(
                () -> createDefaultName()
        );
```

The supplier is evaluated only when needed.

### orElseThrow()

```java
User user =
        optionalUser.orElseThrow(
                () -> new RuntimeException("User not found")
        );
```

### map()

```java
String city =
        optionalUser
                .map(user -> user.getAddress())
                .map(address -> address.getCity())
                .orElse("Unknown");
```

### flatMap()

Useful when the mapping function already returns an Optional.

```java
Optional<String> city =
        optionalUser.flatMap(
                user -> user.getCity()
        );
```

### Important interview warning

Do not use Optional everywhere.

Usually avoid:

```java
Optional<String> field;
```

as entity fields or method parameters unless there is a specific design reason.

Optional is primarily useful for expressing potentially absent **return values**.

---

# 12. Stream API

A Stream is a pipeline for processing data.

A Stream is **not a collection** and does not normally store the data itself.

Example:

```java
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5, 6);

List<Integer> result =
        numbers.stream()
               .filter(number -> number % 2 == 0)
               .map(number -> number * 10)
               .collect(Collectors.toList());
```

Result:

```text
[20, 40, 60]
```

Mental model:

```text
Collection
    |
    v
Stream
    |
    v
Intermediate operations
    |
    v
Terminal operation
```

---

# 13. All Important Stream Methods

## 13.1 stream()

Creates a sequential Stream.

```java
numbers.stream();
```

## 13.2 parallelStream()

Creates a parallel Stream.

```java
numbers.parallelStream();
```

---

## 13.3 filter()

Keeps elements matching a condition.

```java
numbers.stream()
       .filter(number -> number % 2 == 0)
       .forEach(number -> System.out.println(number));
```

Concept:

```text
1 -> false -> discard
2 -> true  -> continue
3 -> false -> discard
4 -> true  -> continue
```

Type:

```text
Stream<T> -> Stream<T>
```

---

## 13.4 map()

Transforms each element.

```java
List<Integer> lengths =
        names.stream()
             .map(name -> name.length())
             .collect(Collectors.toList());
```

Concept:

```text
String -> Integer
```

Type:

```text
Stream<T> -> Stream<R>
```

`map()` is normally one input -> one output.

---

## 13.5 flatMap()

Flattens nested streams.

Given:

```java
List<List<Integer>> values =
        Arrays.asList(
                Arrays.asList(1, 2),
                Arrays.asList(3, 4),
                Arrays.asList(5, 6)
        );
```

`map()`:

```java
values.stream()
      .map(list -> list.stream());
```

Conceptually:

```text
Stream<Stream<Integer>>
```

`flatMap()`:

```java
List<Integer> result =
        values.stream()
              .flatMap(list -> list.stream())
              .collect(Collectors.toList());
```

Result:

```text
[1, 2, 3, 4, 5, 6]
```

### Real-world

```text
Order 1 -> Product A, Product B
Order 2 -> Product C
Order 3 -> Product D, Product E
```

All products:

```java
orders.stream()
      .flatMap(order -> order.getProducts().stream())
      .collect(Collectors.toList());
```

---

## 13.6 distinct()

Removes duplicate elements.

```java
List<Integer> result =
        numbers.stream()
               .distinct()
               .collect(Collectors.toList());
```

For custom objects, correct `equals()` and `hashCode()` behavior is important.

---

## 13.7 sorted()

Natural order:

```java
numbers.stream()
       .sorted()
       .collect(Collectors.toList());
```

Custom order:

```java
users.stream()
     .sorted(
             (u1, u2) ->
                     Integer.compare(
                             u1.getAge(),
                             u2.getAge()
                     )
     );
```

Avoid:

```java
u1.getAge() - u2.getAge()
```

because subtraction can overflow.

---

## 13.8 limit()

Keeps at most N elements.

```java
numbers.stream()
       .limit(3)
       .collect(Collectors.toList());
```

```text
[1, 2, 3, 4, 5]
       |
       v
[1, 2, 3]
```

---

## 13.9 skip()

Skips the first N elements.

```java
numbers.stream()
       .skip(3)
       .collect(Collectors.toList());
```

```text
[1, 2, 3, 4, 5]
       |
       v
[4, 5]
```

---

## 13.10 peek()

Primarily useful for debugging/observing a pipeline.

```java
numbers.stream()
       .filter(number -> number > 2)
       .peek(number ->
               System.out.println(
                       "After filter: " + number
               ))
       .map(number -> number * 10)
       .forEach(number ->
               System.out.println(number));
```

Important:

```java
numbers.stream()
       .peek(number -> System.out.println(number));
```

may print nothing because there is no terminal operation.

Do not use `peek()` as the main place for business side effects.

---

## 13.11 forEach()

Terminal operation.

```java
numbers.stream()
       .forEach(number ->
               System.out.println(number));
```

---

## 13.12 forEachOrdered()

Useful with parallel streams when encounter order must be maintained.

```java
numbers.parallelStream()
       .forEachOrdered(number ->
               System.out.println(number));
```

---

## 13.13 count()

```java
long count =
        numbers.stream()
               .filter(number -> number > 10)
               .count();
```

Return type:

```text
long
```

---

## 13.14 min()

```java
Optional<Integer> min =
        numbers.stream()
               .min(
                       (a, b) ->
                               Integer.compare(a, b)
               );
```

Why Optional?

The stream may be empty.

---

## 13.15 max()

```java
Optional<Integer> max =
        numbers.stream()
               .max(
                       (a, b) ->
                               Integer.compare(a, b)
               );
```

---

## 13.16 findFirst()

```java
Optional<Integer> first =
        numbers.stream()
               .filter(number -> number > 10)
               .findFirst();
```

Returns the first matching element according to encounter order.

---

## 13.17 findAny()

```java
Optional<Integer> value =
        numbers.parallelStream()
               .filter(number -> number > 10)
               .findAny();
```

May return any matching element.

Useful when order does not matter and parallel processing is possible.

---

## 13.18 anyMatch()

```java
boolean exists =
        numbers.stream()
               .anyMatch(number -> number > 100);
```

Meaning:

> Does at least one element satisfy the condition?

Short-circuiting.

---

## 13.19 allMatch()

```java
boolean result =
        numbers.stream()
               .allMatch(number -> number > 0);
```

Meaning:

> Do all elements satisfy the condition?

Short-circuiting.

---

## 13.20 noneMatch()

```java
boolean result =
        numbers.stream()
               .noneMatch(number -> number < 0);
```

Meaning:

> Does no element satisfy the condition?

Short-circuiting.

---

## 13.21 reduce()

Combines multiple elements into one result.

```java
int sum =
        numbers.stream()
               .reduce(
                       0,
                       (a, b) -> a + b
               );
```

Conceptually:

```text
0 + 1 = 1
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10
...
```

Product:

```java
int product =
        numbers.stream()
               .reduce(
                       1,
                       (a, b) -> a * b
               );
```

Important for parallel processing:

The reduction operation should be suitable for parallel combination; associativity is a key property.

---

## 13.22 collect()

Used to accumulate stream results.

```java
List<Integer> result =
        numbers.stream()
               .filter(number -> number % 2 == 0)
               .collect(Collectors.toList());
```

Common result types:

```text
List
Set
Map
String
Grouped data
Partitioned data
```

---

## 13.23 toArray()

```java
Integer[] result =
        numbers.stream()
               .toArray(Integer[]::new);
```

Conceptually:

```text
Stream<T> -> T[]
```

---

# 14. Stream Internal Working

Consider:

```java
numbers.stream()
       .filter(number -> number > 5)
       .map(number -> number * 2)
       .limit(2)
       .collect(Collectors.toList());
```

A beginner may imagine:

```text
filter entire list
       |
       v
temporary list
       |
       v
map entire list
       |
       v
temporary list
       |
       v
limit
```

That is not the best mental model.

A Stream pipeline is conceptually processed element-by-element through the pipeline.

```text
element
   |
   v
filter
   |
   v
map
   |
   v
limit
   |
   v
collect
```

Then the next element enters.

This helps explain why Streams can be lazy and why short-circuiting can stop work early.

### High-level internal architecture

```text
Source
  |
  v
Pipeline stages
  |
  +--> filter
  |
  +--> map
  |
  +--> sorted
  |
  +--> limit
  |
  v
Terminal operation
  |
  v
Result
```

Under the hood, the Stream implementation uses concepts such as:

- `PipelineHelper`
- `Sink`
- `Spliterator`
- terminal operation implementations

You do not normally need to memorize implementation classes, but you should understand their roles for senior interviews.

---

# 15. Lazy Evaluation

Intermediate operations are lazy.

Example:

```java
numbers.stream()
       .filter(number -> {
           System.out.println("filter: " + number);
           return number > 2;
       })
       .map(number -> {
           System.out.println("map: " + number);
           return number * 10;
       });
```

No terminal operation exists.

Therefore the pipeline is not consumed.

Add:

```java
.forEach(number ->
        System.out.println(number));
```

Now the pipeline executes.

### Mental model

```text
stream()
   |
filter()   -> builds pipeline
   |
map()      -> builds pipeline
   |
forEach()  -> starts traversal
```

---

# 16. Short-Circuiting

Some terminal/intermediate operations can stop early.

Important examples:

```text
findFirst()
findAny()
anyMatch()
allMatch()
noneMatch()
limit()
```

Example:

```java
Optional<Integer> result =
        numbers.stream()
               .filter(number -> number > 5)
               .findFirst();
```

Once a valid first element is found, remaining elements do not need to be processed.

This is one reason Streams can be efficient for certain workloads.

---

# 17. Stateless vs Stateful Operations

## Stateless

An operation can process an element without needing the complete set of previous elements.

Examples:

```text
filter
map
mapToInt
```

## Stateful

The operation may need to remember information about multiple elements.

Examples:

```text
sorted
distinct
```

Why is `sorted()` stateful?

Because the system cannot know the first sorted element until it has enough information about the input.

Why does this matter?

Because stateful operations can affect memory usage and parallel execution.

---

# 18. Primitive Streams

Java provides:

```text
IntStream
LongStream
DoubleStream
```

Example:

```java
int sum =
        numbers.stream()
               .mapToInt(number -> number)
               .sum();
```

Primitive streams help avoid unnecessary boxing/unboxing.

### mapToInt

```java
int total =
        employees.stream()
                 .mapToInt(employee ->
                         employee.getAge())
                 .sum();
```

### mapToLong

```java
long total =
        employees.stream()
                 .mapToLong(employee ->
                         employee.getSalary())
                 .sum();
```

### mapToDouble

```java
double total =
        employees.stream()
                 .mapToDouble(employee ->
                         employee.getSalary())
                 .sum();
```

### boxed()

Convert primitive stream to object stream.

```java
List<Integer> list =
        IntStream.range(1, 5)
                 .boxed()
                 .collect(Collectors.toList());
```

Result:

```text
[1, 2, 3, 4]
```

### range()

```java
IntStream.range(1, 5)
```

produces:

```text
1 2 3 4
```

### rangeClosed()

```java
IntStream.rangeClosed(1, 5)
```

produces:

```text
1 2 3 4 5
```

---

# 19. Collectors

Collectors provide reusable accumulation strategies.

## toList()

```java
List<String> result =
        names.stream()
             .collect(Collectors.toList());
```

## toSet()

```java
Set<String> result =
        names.stream()
             .collect(Collectors.toSet());
```

## joining()

```java
String result =
        names.stream()
             .collect(
                     Collectors.joining(", ")
             );
```

Output:

```text
Gautam, Rahul, Amit
```

With prefix and suffix:

```java
String result =
        names.stream()
             .collect(
                     Collectors.joining(
                             ", ",
                             "[",
                             "]"
                     )
             );
```

Output:

```text
[Gautam, Rahul, Amit]
```

## counting()

```java
long count =
        employees.stream()
                 .collect(Collectors.counting());
```

## averagingInt()

```java
Double average =
        employees.stream()
                 .collect(
                         Collectors.averagingInt(
                                 employee ->
                                         employee.getAge()
                         )
                 );
```

## averagingDouble()

```java
Double averageSalary =
        employees.stream()
                 .collect(
                         Collectors.averagingDouble(
                                 employee ->
                                         employee.getSalary()
                         )
                 );
```

## summingInt()

```java
Integer totalAge =
        employees.stream()
                 .collect(
                         Collectors.summingInt(
                                 employee ->
                                         employee.getAge()
                         )
                 );
```

## summarizingInt()

```java
IntSummaryStatistics stats =
        numbers.stream()
               .collect(
                       Collectors.summarizingInt(
                               number -> number
                       )
               );

stats.getCount();
stats.getSum();
stats.getMin();
stats.getMax();
stats.getAverage();
```

---

# 20. Grouping and Partitioning

## groupingBy()

Suppose:

```java
class Employee {
    private String name;
    private String department;
    private double salary;

    // getters
}
```

Group by department:

```java
Map<String, List<Employee>> result =
        employees.stream()
                 .collect(
                         Collectors.groupingBy(
                                 employee ->
                                         employee.getDepartment()
                         )
                 );
```

Concept:

```text
IT
  -> Employee1
  -> Employee2

HR
  -> Employee3

Finance
  -> Employee4
```

## groupingBy + counting

```java
Map<String, Long> count =
        employees.stream()
                 .collect(
                         Collectors.groupingBy(
                                 employee ->
                                         employee.getDepartment(),
                                 Collectors.counting()
                         )
                 );
```

## groupingBy + averaging

```java
Map<String, Double> averageSalary =
        employees.stream()
                 .collect(
                         Collectors.groupingBy(
                                 employee ->
                                         employee.getDepartment(),
                                 Collectors.averagingDouble(
                                         employee ->
                                                 employee.getSalary()
                                 )
                         )
                 );
```

## groupingBy + mapping

Get only employee names per department:

```java
Map<String, List<String>> result =
        employees.stream()
                 .collect(
                         Collectors.groupingBy(
                                 employee ->
                                         employee.getDepartment(),
                                 Collectors.mapping(
                                         employee ->
                                                 employee.getName(),
                                         Collectors.toList()
                                 )
                         )
                 );
```

## partitioningBy()

Always partitions based on boolean:

```java
Map<Boolean, List<Employee>> result =
        employees.stream()
                 .collect(
                         Collectors.partitioningBy(
                                 employee ->
                                         employee.getSalary() > 100000
                         )
                 );
```

Concept:

```text
true  -> salary > 100000
false -> salary <= 100000
```

### groupingBy vs partitioningBy

```text
groupingBy
    -> multiple keys/categories

partitioningBy
    -> true/false
```

---

# 21. reduce vs collect

This is a common interview question.

## reduce()

Use when many values should become one value.

```java
int sum =
        numbers.stream()
               .reduce(0, (a, b) -> a + b);
```

Concept:

```text
many values
     |
     v
one value
```

## collect()

Use when accumulating into a result container.

```java
List<Integer> result =
        numbers.stream()
               .collect(Collectors.toList());
```

Concept:

```text
many values
     |
     v
List / Set / Map / String / custom result
```

### Interview shortcut

```text
reduce  -> one combined value
collect -> mutable/result container
```

---

# 22. Parallel Streams

Create:

```java
numbers.parallelStream();
```

or:

```java
numbers.stream().parallel();
```

Parallel streams use the common ForkJoinPool by default.

### Important warning

Parallel does NOT automatically mean faster.

For:

- small collections
- cheap operations
- I/O-heavy operations
- blocking calls
- shared mutable state

parallel streams can be worse.

### Bad example

```java
List<Integer> result =
        new ArrayList<>();

numbers.parallelStream()
       .forEach(number ->
               result.add(number));
```

This uses shared mutable state and is unsafe.

Better:

```java
List<Integer> result =
        numbers.parallelStream()
               .map(number -> number * 2)
               .collect(Collectors.toList());
```

### Avoid parallel stream for

```text
database calls
REST calls
blocking I/O
transaction-sensitive logic
shared mutable state
small datasets
```

unless you have a specific, measured reason.

---

# 23. Spliterator

`Spliterator` means approximately:

> Split + Iterator

It supports traversal and partitioning of data.

Important methods:

```text
tryAdvance()
forEachRemaining()
trySplit()
estimateSize()
characteristics()
```

Example concept:

```text
Large dataset
      |
      +---------+
      |         |
   Part A     Part B
      |         |
   Worker 1  Worker 2
```

This is particularly relevant to parallel stream processing.

### Senior interview question

Why is `Spliterator` important?

Answer:

It provides a mechanism for traversing elements and, importantly, splitting the source into portions that can be processed independently.

---

# 24. Java 8 Date and Time API

Important classes:

```text
LocalDate
LocalTime
LocalDateTime
Instant
ZonedDateTime
ZoneId
Duration
Period
DateTimeFormatter
```

## LocalDate

```java
LocalDate today =
        LocalDate.now();

LocalDate date =
        LocalDate.of(2026, 10, 5);
```

## LocalDateTime

```java
LocalDateTime now =
        LocalDateTime.now();
```

Use when timezone is not part of the business meaning.

## Instant

```java
Instant now =
        Instant.now();
```

Useful for:

- logs
- audit timestamps
- distributed systems
- machine timestamps

## ZonedDateTime

```java
ZonedDateTime now =
        ZonedDateTime.now(
                ZoneId.of("Asia/Kolkata")
        );
```

Useful for applications operating across time zones.

## DateTimeFormatter

```java
DateTimeFormatter formatter =
        DateTimeFormatter.ofPattern(
                "dd-MM-yyyy"
        );

String result =
        LocalDate.now().format(formatter);
```

---

# 25. CompletableFuture

Used for asynchronous programming.

## supplyAsync()

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
                () -> getUserName()
        );
```

## thenApply()

Transforms a result.

```java
future.thenApply(
        name -> name.toUpperCase()
);
```

Concept:

```text
A -> B
```

## thenAccept()

Consumes the result.

```java
future.thenAccept(
        name -> System.out.println(name)
);
```

Concept:

```text
A -> void
```

## thenRun()

Runs an action after completion but does not receive the result.

```java
future.thenRun(
        () -> System.out.println("Done")
);
```

## thenCompose()

Chains dependent asynchronous operations.

```java
getUser()
    .thenCompose(
            user -> getOrders(user.getId())
    );
```

Concept:

```text
Future<A>
   |
   v
async operation
   |
   v
Future<B>
```

Without composition you can end up with:

```text
CompletableFuture<CompletableFuture<B>>
```

## thenCombine()

Combine independent futures.

```java
CompletableFuture<User> userFuture =
        getUser();

CompletableFuture<List<Order>> orderFuture =
        getOrders();

CompletableFuture<String> result =
        userFuture.thenCombine(
                orderFuture,
                (user, orders) ->
                        user.getName()
                                + ": "
                                + orders.size()
        );
```

## allOf()

Wait for multiple independent futures.

```java
CompletableFuture.allOf(
        userFuture,
        orderFuture
);
```

---

# 26. Real-World Spring Boot Use Cases

## Use case 1: Filter completed orders

```java
List<Order> result =
        orders.stream()
              .filter(order ->
                      "COMPLETED".equals(
                              order.getStatus()
                      ))
              .collect(Collectors.toList());
```

## Use case 2: Extract IDs

```java
List<Long> ids =
        users.stream()
             .map(user -> user.getId())
             .collect(Collectors.toList());
```

## Use case 3: Get all products from orders

```java
List<Product> products =
        orders.stream()
              .flatMap(order ->
                      order.getProducts().stream())
              .collect(Collectors.toList());
```

## Use case 4: Group orders by status

```java
Map<String, List<Order>> grouped =
        orders.stream()
              .collect(
                      Collectors.groupingBy(
                              order ->
                                      order.getStatus()
                      )
              );
```

## Use case 5: Count orders by status

```java
Map<String, Long> count =
        orders.stream()
              .collect(
                      Collectors.groupingBy(
                              order ->
                                      order.getStatus(),
                              Collectors.counting()
                      )
              );
```

## Use case 6: Find highest order

```java
Optional<Order> highest =
        orders.stream()
              .max(
                      (a, b) ->
                              Double.compare(
                                      a.getAmount(),
                                      b.getAmount()
                              )
              );
```

## Use case 7: Find second-highest distinct amount

```java
Optional<Double> secondHighest =
        orders.stream()
              .map(order -> order.getAmount())
              .distinct()
              .sorted(
                      (a, b) ->
                              Double.compare(b, a)
              )
              .skip(1)
              .findFirst();
```

## Use case 8: Convert list to Map

```java
Map<Long, String> result =
        users.stream()
             .collect(
                     Collectors.toMap(
                             user -> user.getId(),
                             user -> user.getName()
                     )
             );
```

### Duplicate key warning

If IDs can duplicate:

```java
Map<Long, String> result =
        users.stream()
             .collect(
                     Collectors.toMap(
                             user -> user.getId(),
                             user -> user.getName(),
                             (oldValue, newValue) ->
                                     newValue
                     )
             );
```

---

# 27. Pattern Printing Using Streams

This is a useful interview trick.

Important point:

> Java Streams are primarily designed for data processing, not traditional pattern printing.

However, interviewers sometimes ask whether you can generate patterns using Java 8 features.

The basic idea is:

```text
IntStream.range(...)
```

creates the rows, and another stream creates the characters/spaces inside each row.

---

## Pattern 1: Increasing stars

Expected:

```text
*
**
***
****
*****
```

Traditional:

```java
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("*");
    }
    System.out.println();
}
```

Using Streams:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {
             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print("*"));

             System.out.println();
         });
```

### Mental model

Outer stream:

```text
1
2
3
4
5
```

For each row `i`, inner stream generates:

```text
1..i
```

---

## Pattern 2: Increasing numbers

Expected:

```text
1
12
123
1234
12345
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {
             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print(j));

             System.out.println();
         });
```

---

## Pattern 3: Same number per row

Expected:

```text
1
22
333
4444
55555
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {
             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print(i));

             System.out.println();
         });
```

---

## Pattern 4: Decreasing stars

Expected:

```text
*****
****
***
**
*
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .map(i -> 6 - i)
         .forEach(count -> {

             IntStream.rangeClosed(1, count)
                      .forEach(j ->
                              System.out.print("*"));

             System.out.println();
         });
```

Alternative:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {

             IntStream.rangeClosed(i, 5)
                      .forEach(j ->
                              System.out.print("*"));

             System.out.println();
         });
```

---

## Pattern 5: Right-aligned triangle

Expected:

```text
    *
   **
  ***
 ****
*****
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {

             IntStream.rangeClosed(i + 1, 5)
                      .forEach(j ->
                              System.out.print(" "));

             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print("*"));

             System.out.println();
         });
```

---

## Pattern 6: Pyramid

Expected:

```text
    *
   ***
  *****
 *******
*********
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {

             IntStream.rangeClosed(i + 1, 5)
                      .forEach(j ->
                              System.out.print(" "));

             IntStream.rangeClosed(1, 2 * i - 1)
                      .forEach(j ->
                              System.out.print("*"));

             System.out.println();
         });
```

The important formula is:

```text
spaces = n - i
stars  = 2 * i - 1
```

---

## Pattern 7: Inverted pyramid

Expected:

```text
*********
 *******
  *****
   ***
    *
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {

             IntStream.rangeClosed(1, i - 1)
                      .forEach(j ->
                              System.out.print(" "));

             IntStream.rangeClosed(1, 2 * (5 - i) + 1)
                      .forEach(j ->
                              System.out.print("*"));

             System.out.println();
         });
```

---

## Pattern 8: Floyd's triangle

Expected:

```text
1
23
456
78910
```

Code:

```java
AtomicInteger number =
        new AtomicInteger(1);

IntStream.rangeClosed(1, 4)
         .forEach(i -> {

             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print(
                                      number.getAndIncrement()
                              ));

             System.out.println();
         });
```

### Important interview point

This example introduces mutable state through `AtomicInteger`.

It works, but it demonstrates why Streams are not always the best tool for pattern generation.

A normal nested loop is often clearer.

---

## Pattern 9: Character triangle

Expected:

```text
A
AB
ABC
ABCD
ABCDE
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {

             IntStream.rangeClosed(0, i - 1)
                      .forEach(j ->
                              System.out.print(
                                      (char) ('A' + j)
                              ));

             System.out.println();
         });
```

---

## Pattern 10: 0/1 triangle

Expected:

```text
1
01
101
0101
10101
```

Code:

```java
IntStream.rangeClosed(1, 5)
         .forEach(i -> {

             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print(
                                      (i + j) % 2
                              ));

             System.out.println();
         });
```

---

# 27.1 Pattern Interview Questions

These are good Java 8 practice questions.

### Q1

Print:

```text
*
**
***
****
*****
```

using Streams.

### Q2

Print:

```text
1
12
123
1234
12345
```

using `IntStream`.

### Q3

Print:

```text
    *
   **
  ***
 ****
*****
```

using nested streams.

### Q4

Print:

```text
    *
   ***
  *****
 *******
*********
```

using Streams.

### Q5

Print:

```text
*****
****
***
**
*
```

using `IntStream`.

### Q6

Print:

```text
1
22
333
4444
55555
```

using Streams.

### Q7

Print:

```text
A
AB
ABC
ABCD
ABCDE
```

using Streams.

### Q8

Print a multiplication-table pattern using `IntStream`.

### Q9

Generate a matrix using nested `IntStream.range()`.

### Q10

Can pattern printing be done without mutable state?

This is a good senior-level discussion question.

---

# 27.2 Should you actually use Streams for patterns?

Usually no.

This:

```java
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("*");
    }
    System.out.println();
}
```

is clearer than:

```java
IntStream.rangeClosed(1, n)
         .forEach(i -> {
             IntStream.rangeClosed(1, i)
                      .forEach(j ->
                              System.out.print("*"));
             System.out.println();
         });
```

The Stream version is useful mainly to demonstrate:

- `IntStream`
- nested stream operations
- lambda expressions
- functional style
- interview knowledge

Do not force Streams into production code merely because Streams exist.

---

# 28. Java 8 Coding Interview Problems

Practice these without looking at solutions.

## Beginner

1. Print even numbers.
2. Print odd numbers.
3. Find sum.
4. Find maximum.
5. Find minimum.
6. Count elements.
7. Remove duplicates.
8. Sort ascending.
9. Sort descending.
10. Convert strings to uppercase.
11. Find strings starting with `A`.
12. Find string lengths.
13. Join strings with commas.
14. Find first element.
15. Check whether any number is greater than 100.

## Intermediate

16. Find duplicate elements.
17. Find frequency of each element.
18. Find first non-repeated character.
19. Find second-highest number.
20. Find second-highest salary.
21. Group employees by department.
22. Count employees by department.
23. Find average salary by department.
24. Partition employees by salary.
25. Convert List<Employee> to Map<Id, Employee>.
26. Find highest-paid employee per department.
27. Find youngest employee per department.
28. Find duplicate employee IDs.
29. Flatten nested lists.
30. Find common elements between two lists.

## Advanced

31. Find top 3 salaries.
32. Find top 3 distinct salaries.
33. Find highest salary per department.
34. Find department with highest average salary.
35. Group transactions by month.
36. Group transactions by month and status.
37. Find duplicate transactions.
38. Flatten nested orders/products.
39. Build a frequency map.
40. Process a large dataset using primitive streams.
41. Explain when parallel streams should be avoided.
42. Implement a custom collector.
43. Explain how `groupingBy()` accumulates values.
44. Explain a Stream pipeline internally.
45. Explain how `Spliterator` supports parallel processing.

---

# 29. Interview Questions: 1–2 Years

Focus on syntax + practical usage.

1. What are the major Java 8 features?
2. What is lambda?
3. What is a functional interface?
4. What is `@FunctionalInterface`?
5. Explain Predicate.
6. Explain Function.
7. Explain Consumer.
8. Explain Supplier.
9. Difference between Predicate and Function?
10. Difference between map and filter?
11. What is Stream?
12. Collection vs Stream?
13. Intermediate vs terminal operations?
14. What is `forEach()`?
15. What is `collect()`?
16. What is Optional?
17. `orElse()` vs `orElseGet()`?
18. `map()` vs `flatMap()`?
19. What is method reference?
20. What is a default interface method?

---

# 30. Interview Questions: 2–3 Years

Focus on problem solving.

1. Find duplicates using Streams.
2. Find second-highest salary.
3. Group employees by department.
4. Count employees by department.
5. Find average salary by department.
6. Convert List to Map.
7. Handle duplicate keys in `toMap()`.
8. Explain `findFirst()` vs `findAny()`.
9. Explain `anyMatch()`, `allMatch()`, `noneMatch()`.
10. Explain lazy evaluation.
11. Why can a Stream not be reused?
12. What is `peek()`?
13. What is `distinct()` internally dependent on?
14. What happens with an empty stream and `min()`?
15. Why does `count()` return long?
16. Explain `flatMap()` with a real-world example.
17. Explain primitive streams.
18. Explain `mapToInt()`.
19. Explain `boxed()`.
20. Print a pattern using `IntStream`.

---

# 31. Interview Questions: 3–5 Years

Focus on internal behavior and performance.

1. Explain Stream pipeline execution.
2. Why are intermediate operations lazy?
3. What is short-circuiting?
4. Which Stream operations are short-circuiting?
5. Stateful vs stateless operations?
6. Why is `sorted()` stateful?
7. Why is `distinct()` potentially stateful?
8. Explain `reduce()`.
9. Explain identity, accumulator and combiner.
10. `reduce()` vs `collect()`?
11. How does `groupingBy()` work?
12. `groupingBy()` vs `partitioningBy()`?
13. `groupingBy()` vs `groupingByConcurrent()`?
14. What is a parallel stream?
15. How does a parallel stream split work?
16. What is ForkJoinPool?
17. Why can parallel streams be slower?
18. Why is shared mutable state dangerous?
19. What is Spliterator?
20. How would you optimize a slow Stream pipeline?

---

# 32. Interview Questions: 5–7 Years

Focus on production decisions.

1. When should Streams not be used?
2. When should parallel Streams not be used?
3. How does a parallel Stream use ForkJoinPool?
4. What happens to `sorted()` in parallel processing?
5. What makes reduction suitable for parallel execution?
6. Explain associativity in `reduce()`.
7. How does boxing affect performance?
8. When would you choose `IntStream`?
9. How do stateful operations affect parallel processing?
10. How do you avoid shared mutable state?
11. How do exceptions behave inside lambdas?
12. How do you handle checked exceptions in functional pipelines?
13. How do you process millions of database records safely?
14. Why shouldn't you perform arbitrary database calls inside Stream operations?
15. How do you avoid N+1 queries when processing entities?
16. Explain `CompletableFuture`.
17. `thenApply()` vs `thenCompose()`.
18. `thenCompose()` vs `thenCombine()`.
19. `allOf()` vs sequential future chaining.
20. How would you debug a slow asynchronous pipeline?

---

# 33. Interview Questions: 7–10 Years

At this level, interviewers care more about engineering judgment than remembering method names.

1. Explain the complete Stream execution model.
2. Explain Source -> Spliterator -> Pipeline -> Sink -> Terminal operation.
3. How does lazy evaluation reduce unnecessary work?
4. How does short-circuiting work?
5. What happens when a stateful operation appears in a parallel pipeline?
6. Explain ordering guarantees.
7. Difference between `findFirst()` and `findAny()` in parallel processing.
8. How does `forEachOrdered()` affect parallel processing?
9. How would you choose between loop, Stream and parallel Stream?
10. How would you choose between Stream and CompletableFuture?
11. How would you process 100 million records?
12. How would you avoid loading all records into memory?
13. How would database pagination interact with Streams?
14. How would you design a custom Collector?
15. What are the risks of side effects in Streams?
16. How would you measure whether a parallel Stream is beneficial?
17. What happens if a Stream lambda accesses shared mutable state?
18. Explain `Spliterator.trySplit()`.
19. What characteristics can a Spliterator expose?
20. How would you troubleshoot a production Stream performance problem?

---

# 34. Senior-Level Scenario Questions

These are more realistic than syntax questions.

## Scenario 1

You have 5 million employees.

You need:

```text
department -> highest salary
```

Would you use:

```text
for loop
Stream
parallel Stream
database GROUP BY
```

What would you choose and why?

Expected discussion:

> If the data is already in memory, Streams may provide readable processing. But if the data originates in a database, pushing aggregation to the database is often much more efficient because the database can aggregate before transferring millions of rows to the application.

---

## Scenario 2

You have:

```text
100,000 orders
```

For each order, someone writes:

```java
orderRepository.findCustomer(order.getCustomerId());
```

inside a Stream.

What problem can happen?

Answer:

> N+1 database calls.

The Stream syntax may look elegant while the application performs thousands of database queries.

---

## Scenario 3

A developer writes:

```java
orders.parallelStream()
      .forEach(order ->
              orderRepository.save(order));
```

Would you approve this?

Discuss:

- database connection pool pressure
- transaction boundaries
- thread safety
- ordering
- common ForkJoinPool
- error handling
- throughput
- batch operations

---

## Scenario 4

A Stream pipeline is slow:

```java
users.stream()
     .filter(...)
     .sorted(...)
     .distinct()
     .map(...)
     .collect(...);
```

How do you investigate?

Think about:

1. Dataset size.
2. Cost of each lambda.
3. Number of elements before/after filtering.
4. Stateful operations.
5. Boxing/unboxing.
6. Database/network calls.
7. Object allocation.
8. Whether sorting can be avoided.
9. Whether work should move to the database.
10. Whether parallelism actually helps.

---

# 35. Final Revision Checklist

Before a Java interview, make sure you can explain these without looking at notes.

## Java 8 Core

- [ ] Lambda
- [ ] Functional Interface
- [ ] Predicate
- [ ] Function
- [ ] Consumer
- [ ] Supplier
- [ ] UnaryOperator
- [ ] BinaryOperator
- [ ] Method Reference
- [ ] Default Method
- [ ] Static Interface Method
- [ ] Optional

## Stream

- [ ] stream()
- [ ] parallelStream()
- [ ] filter()
- [ ] map()
- [ ] flatMap()
- [ ] distinct()
- [ ] sorted()
- [ ] peek()
- [ ] limit()
- [ ] skip()
- [ ] forEach()
- [ ] forEachOrdered()
- [ ] count()
- [ ] min()
- [ ] max()
- [ ] findFirst()
- [ ] findAny()
- [ ] anyMatch()
- [ ] allMatch()
- [ ] noneMatch()
- [ ] reduce()
- [ ] collect()
- [ ] toArray()

## Primitive Streams

- [ ] IntStream
- [ ] LongStream
- [ ] DoubleStream
- [ ] mapToInt()
- [ ] mapToLong()
- [ ] mapToDouble()
- [ ] boxed()
- [ ] range()
- [ ] rangeClosed()

## Collectors

- [ ] toList()
- [ ] toSet()
- [ ] toMap()
- [ ] joining()
- [ ] counting()
- [ ] summingInt()
- [ ] averagingInt()
- [ ] summarizingInt()
- [ ] groupingBy()
- [ ] partitioningBy()
- [ ] mapping()

## Internal Working

- [ ] Lazy evaluation
- [ ] Pipeline
- [ ] Sink
- [ ] Spliterator
- [ ] Short-circuiting
- [ ] Stateful operation
- [ ] Stateless operation
- [ ] Sequential Stream
- [ ] Parallel Stream
- [ ] ForkJoinPool
- [ ] Associativity
- [ ] Side effects
- [ ] Ordering

## Async

- [ ] CompletableFuture
- [ ] supplyAsync()
- [ ] runAsync()
- [ ] thenApply()
- [ ] thenAccept()
- [ ] thenRun()
- [ ] thenCompose()
- [ ] thenCombine()
- [ ] allOf()
- [ ] exceptionally()
- [ ] handle()
- [ ] whenComplete()

---

# Quick Interview Cheat Sheet

```text
Predicate<T>
    T -> boolean

Function<T,R>
    T -> R

Consumer<T>
    T -> void

Supplier<T>
    () -> T

UnaryOperator<T>
    T -> T

BinaryOperator<T>
    (T,T) -> T
```

```text
filter()
    Keep elements

map()
    Transform elements

flatMap()
    Flatten nested structures

distinct()
    Remove duplicates

sorted()
    Sort

limit()
    Take first N

skip()
    Ignore first N

peek()
    Observe/debug

reduce()
    Many -> one value

collect()
    Many -> result container

findFirst()
    First matching element

findAny()
    Any matching element

anyMatch()
    At least one?

allMatch()
    All?

noneMatch()
    None?
```

```text
groupingBy()
    Multiple groups

partitioningBy()
    true / false

joining()
    Combine strings

toMap()
    Create Map

mapToInt()
    Object Stream -> IntStream

boxed()
    Primitive Stream -> Object Stream
```

```text
thenApply()
    Transform async result

thenAccept()
    Consume async result

thenCompose()
    Chain dependent async operations

thenCombine()
    Combine independent async operations

allOf()
    Wait for multiple futures
```

---

# Most Important Java 8 Interview Rule

Do not just memorize:

```java
filter()
map()
flatMap()
reduce()
collect()
```

For every operation, be able to answer:

```text
1. What does it do?
2. What does it return?
3. Is it intermediate or terminal?
4. Is it lazy?
5. Is it short-circuiting?
6. Is it stateful?
7. Does ordering matter?
8. What happens with an empty Stream?
9. What happens in a parallel Stream?
10. What is the real-world use case?
11. What is the performance implication?
12. When should I NOT use it?
```

That level of understanding is much more useful for a 4–10 year Java/Spring Boot interview than simply knowing Stream syntax.
