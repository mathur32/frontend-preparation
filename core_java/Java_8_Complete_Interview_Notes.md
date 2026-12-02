# Java 8 Stream API --- Complete Intermediate, Terminal and Collector Generic Signatures

This is a focused reference for **Java 8 Stream operations**. Each
method includes its generic signature, what the type variables mean,
what it accepts, what it returns, and a practical example. Signatures
are written in Java 8 style; imports and domain classes are omitted
where obvious.

## 1. Understand the generic letters first

  -----------------------------------------------------------------------
  Symbol                  Meaning                 Example
  ----------------------- ----------------------- -----------------------
  `T`                     Input stream element    `Employee`
                          type                    

  `R`                     Result/output type      `String`, `EmployeeDto`

  `U`                     Another intermediate    `Integer`
                          type                    

  `A`                     Mutable accumulation    `ArrayList<Employee>`
                          type used internally by 
                          a collector             

  `K`                     Map key type            `String` department

  `V`                     Map value type          `Employee`

  `D`                     Downstream collector's  `Long`, `List<String>`
                          final result type       

  `? extends X`           X or a subtype of X;    mapper returns a
                          commonly used for       subtype
                          produced/read values    

  `? super X`             X or a supertype of X;  predicate can accept X
                          commonly used for       
                          consumed values         
  -----------------------------------------------------------------------

**How to read a generic method:**

``` java
<R> Stream<R> map(Function<? super T, ? extends R> mapper);
```

-   `<R>` declares a new method-level type variable.
-   `Stream<R>` is the returned stream's element type.
-   `T` is the current stream element type.
-   `Function` accepts a `T` (or its supertype) and produces an `R` (or
    subtype).
-   If the current stream is `Stream<Employee>`, the lambda form is
    `employee -> employee.getName()` and its method-reference form is
    `Employee::getName`. In either form, `T = Employee`, `R = String`,
    and the result is `Stream<String>`.

## 1.1 Java Generics: `? extends T` vs `? super T` — Detailed Explanation

This section explains bounded wildcards using `Animal`, `Dog`, and `Cat`. The most important idea is that **the type you are allowed to add is not necessarily the type you can safely read from the collection**.

### 1. Start with the class hierarchy

```java
class Animal {
    void eat() {
        System.out.println("Animal eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barking");
    }
}

class Cat extends Animal {
    void meow() {
        System.out.println("Cat meowing");
    }
}
```

The inheritance relationship is:

```text
          Animal
          /    \
        Dog    Cat
```

A `Dog` is an `Animal`, and a `Cat` is an `Animal`.

### 2. Important: Java generics are invariant

Even though `Dog extends Animal`, `List<Dog>` is **not** a subtype of `List<Animal>`.

```java
List<Dog> dogs = new ArrayList<>();
// List<Animal> animals = dogs; // Compilation error
```

Why? If Java allowed this assignment, the following unsafe operation would become possible:

```java
List<Dog> dogs = new ArrayList<>();

// Imagine Java allowed this assignment:
List<Animal> animals = dogs;
animals.add(new Cat());

Dog dog = dogs.get(0); // Would attempt to treat a Cat as a Dog!
```

Java prevents this at compile time to protect type safety.

### 3. `? extends Animal` — upper-bounded wildcard

```java
List<? extends Animal> animals;
```

This means the list's actual element type is some unknown type that is `Animal` or a subtype of `Animal`.

Possible assignments:

```java
List<Dog> dogs = new ArrayList<>();
List<Cat> cats = new ArrayList<>();
List<Animal> allAnimals = new ArrayList<>();

List<? extends Animal> animals;
animals = dogs;       // Valid
animals = cats;       // Valid
animals = allAnimals; // Valid
```

#### 3.1 Why can we read as `Animal`?

Regardless of whether the actual list is `List<Dog>`, `List<Cat>`, or `List<Animal>`, every element is guaranteed to be an `Animal` or a subtype of `Animal`.

```java
Animal animal = animals.get(0); // Valid
Object obj = animals.get(0);    // Valid
```

#### 3.2 Why can't we add a `Dog` or `Cat`?

The actual list type is unknown. It might be `List<Cat>`.

```java
animals.add(new Dog()); // Compilation error
animals.add(new Cat()); // Compilation error
animals.add(new Animal()); // Compilation error
```

If the actual list were `List<Cat>`, inserting a Dog would violate its element type. The only value that can be added (apart from no value) is `null`:

```java
animals.add(null); // Compiles, although usually not useful
```

#### 3.3 Practical example: consume/read values

```java
static void printAnimals(List<? extends Animal> animals) {
    for (Animal animal : animals) {
        animal.eat();
    }
}

List<Dog> dogs = Arrays.asList(new Dog(), new Dog());
List<Cat> cats = Arrays.asList(new Cat(), new Cat());

printAnimals(dogs); // Valid
printAnimals(cats); // Valid
```

The method only reads values as `Animal`, so it works with lists of any Animal subtype.

### 4. `? super Dog` — lower-bounded wildcard

```java
List<? super Dog> dogList;
```

This means the actual element type is some unknown type that is `Dog` or a superclass of `Dog`.

Possible assignments:

```java
List<Dog> dogs = new ArrayList<>();
List<Animal> animals = new ArrayList<>();
List<Object> objects = new ArrayList<>();

List<? super Dog> dogList;
dogList = dogs;    // Valid
 dogList = animals; // Valid
 dogList = objects; // Valid
```

The exact list type is not known inside a method that receives `List<? super Dog>`.

#### 4.1 Why can we add a `Dog`?

All possible actual list types can store a Dog:

- `List<Dog>` can store a Dog.
- `List<Animal>` can store a Dog because Dog extends Animal.
- `List<Object>` can store a Dog because every class type extends Object.

Therefore:

```java
static void addDogs(List<? super Dog> dogList) {
    dogList.add(new Dog()); // Valid
}
```

A subclass of Dog can also be added, because it is also a Dog:

```java
class Labrador extends Dog { }

dogList.add(new Labrador()); // Valid
```

But these are not safe:

```java
dogList.add(new Animal()); // Compilation error
dogList.add(new Cat());    // Compilation error
dogList.add(new Object()); // Compilation error
```

For example, the actual list might be `List<Dog>`, which cannot accept an arbitrary Animal, Cat, or Object.

#### 4.2 The important question: if we can add Dog, why can't we read Dog?

Because **adding and reading have different safety requirements**.

Adding a Dog is safe for every permitted list type. But the list might already contain values that are not Dogs.

Consider three callers of the same method:

**Case A — actual list is `List<Dog>`**

```java
List<Dog> dogs = new ArrayList<>();
dogs.add(new Dog());
addDogs(dogs);
```

This particular list contains Dogs, so reading a Dog would be safe for this caller.

**Case B — actual list is `List<Animal>`**

```java
List<Animal> animals = new ArrayList<>();
animals.add(new Cat());
addDogs(animals);
```

The method parameter `dogList` refers to the same `List<Animal>`. It can contain a Cat as well as a Dog. Therefore, the first element is not guaranteed to be a Dog.

**Case C — actual list is `List<Object>`**

```java
List<Object> objects = new ArrayList<>();
objects.add("Hello");
addDogs(objects);
```

The list can contain a String, an Integer, a Dog, or other objects. Therefore, its first element is not guaranteed to be an Animal or a Dog.

Since the method must be valid for all three callers, Java cannot allow either of these assignments:

```java
Dog dog = dogList.get(0);       // Compilation error
Animal animal = dogList.get(0); // Compilation error
```

The only common safe type is `Object`:

```java
Object value = dogList.get(0); // Valid
```

#### 4.3 Complete example

```java
static void addDogs(List<? super Dog> dogList) {
    dogList.add(new Dog());

    Object value = dogList.get(0); // Valid

    // Dog dog = dogList.get(0);       // Compilation error
    // Animal animal = dogList.get(0); // Compilation error
}

public static void main(String[] args) {
    List<Dog> dogs = new ArrayList<>();
    List<Animal> animals = new ArrayList<>();
    List<Object> objects = new ArrayList<>();

    addDogs(dogs);    // Valid
    addDogs(animals); // Valid
    addDogs(objects); // Valid
}
```

### 5. What Java knows about the unknown type

For `List<? super Dog>`, imagine Java represents the unknown element type with a compiler-internal placeholder such as `CAP#1`.

The compiler knows that `Dog` is assignable to this unknown type, because the unknown type is Dog or one of its supertypes. So adding a Dog is safe.

But the compiler does not know that this unknown type is exactly Dog, or even that its existing values are Animals. When a value is read, Java can only promise the broad type `Object`.

This is a conceptual model to understand wildcard capture; `CAP#1` is not Java syntax you write in your program.

### 6. Side-by-side comparison

| Operation | `List<? extends Animal>` | `List<? super Dog>` |
|---|---|---|
| Accept `List<Dog>` | Yes | Yes |
| Accept `List<Cat>` | Yes | No |
| Accept `List<Animal>` | Yes | Yes |
| Accept `List<Object>` | No | Yes |
| Add a `Dog` | No (except `null`) | Yes |
| Add an `Animal` | No (except `null`) | No (except `null`) |
| Read as `Dog` | No guarantee | No guarantee |
| Read as `Animal` | Yes | No guarantee |
| Read as `Object` | Yes | Yes |

### 7. PECS: Producer Extends, Consumer Super

PECS is a useful rule when designing APIs:

- **Producer Extends:** If a parameter supplies values for your code to read, use `? extends T` when appropriate. The collection produces T values for you.
- **Consumer Super:** If your code puts T values into a parameter, use `? super T` when appropriate. The collection consumes T values from you.

This is a design guideline, not a statement that the collection is physically read-only or write-only. The compiler enforces which operations are type-safe.

### 8. Connection to Java 8 functional interfaces and Streams

#### 8.1 `Consumer<? super T>`

A Consumer receives a value and does something with it. It consumes values of type T:

```java
interface Consumer<T> {
    void accept(T value);
}
```

Stream's `forEach` is declared approximately as:

```java
void forEach(Consumer<? super T> action);
```

If the stream contains Dogs, a `Consumer<Animal>` can process each Dog, because every Dog is an Animal.

```java
List<Dog> dogs = Arrays.asList(new Dog(), new Dog());
Consumer<Animal> action = animal -> animal.eat();

dogs.stream().forEach(action); // Valid
```

#### 8.2 `Function<? super T, ? extends R>`

A Function takes an input and returns an output:

```java
interface Function<T, R> {
    R apply(T value);
}
```

Stream's `map` is declared approximately as:

```java
<R> Stream<R> map(Function<? super T, ? extends R> mapper);
```

Read the two wildcard positions separately:

- `? super T`: the function can accept T or a supertype of T as its input.
- `? extends R`: the function can return R or a subtype of R as its output.

Example:

```java
class Labrador extends Dog { }

List<Dog> dogs = Arrays.asList(new Dog(), new Dog());

Function<Animal, Labrador> mapper = animal -> new Labrador();

List<Dog> result = dogs.stream()
        .map(mapper)
        .collect(Collectors.toList());
```

Why is this valid?

1. The stream supplies Dog values. A function that accepts Animal can accept a Dog, so `Function<Animal, Labrador>` is a valid mapper input.
2. The function returns Labrador. Labrador extends Dog, so the result can be used as a Dog.

### 9. Interview-ready summary

Remember these guarantees:

```java
List<? extends Animal> // Read as Animal; cannot safely add a Dog/Cat/Animal.
List<? super Dog>      // Can add Dog (and subclasses); read only as Object.
```

The key distinction:

- `extends` gives a safe upper bound on what comes out of the list.
- `super` gives a safe lower bound on what can go into the list.

**Do not conclude that `? super Dog` means every existing element is a Dog.** It only guarantees that the list's element type can accept a Dog. Its existing elements might be Cats (if the list is `List<Animal>`) or Strings (if it is `List<Object>`).

#### Quick self-check

1. Why is `animals.add(new Dog())` not allowed for `List<? extends Animal>`?
2. Why is `dogList.add(new Dog())` allowed for `List<? super Dog>`?
3. Why can `dogList.get(0)` be assigned to `Object`, but not to `Animal`?
4. Which wildcard would you choose for a method that only reads Animal values from a list?
5. Which wildcard would you choose for a method that inserts Dogs into a list?

**Answers:** (1) The actual list might be `List<Cat>`. (2) Every permitted actual list type (`List<Dog>`, `List<Animal>`, `List<Object>`) can accept a Dog. (3) The actual list might be `List<Object>` and contain a non-Animal value. (4) `? extends Animal`. (5) `? super Dog`.

---

## 1.2 Learning convention: Lambda first, method reference second

For every Java 8 Stream or functional-interface example, learn the **lambda expression (`->`) first**. Once the lambda is clear, compare it with the equivalent **method reference (`::`)**. A method reference is shorthand for a lambda that simply calls an existing method or constructor; it is not a different execution model.

### 1.2.1 Instance method of a particular object

```java
List<String> names = Arrays.asList("gautam", "amit");

// 1. Lambda expression first
names.forEach(name -> System.out.println(name));

// 2. Equivalent method reference
// Lambda form first: value -> System.out.println(value)
names.forEach(System.out::println);
```

Here, `name -> System.out.println(name)` means: take each name and pass it to `System.out.println`. The method reference `System.out::println` expresses the same operation.

### 1.2.2 Instance method of an arbitrary object of a particular type

```java
List<String> names = Arrays.asList("gautam", "amit");

// 1. Lambda expression first
List<String> upper1 = names.stream()
        .map(name -> name.toUpperCase())
        .collect(Collectors.toList());

// 2. Equivalent method reference
List<String> upper2 = names.stream()
// Lambda form first: value -> value.toUpperCase()
        .map(String::toUpperCase)
        .collect(Collectors.toList());
```

`name -> name.toUpperCase()` calls `toUpperCase()` on the current String. `String::toUpperCase` is shorthand for that same call.

### 1.2.3 Static method reference

```java
List<String> values = Arrays.asList("10", "20", "30");

// 1. Lambda expression first
List<Integer> numbers1 = values.stream()
        .map(value -> Integer.parseInt(value))
        .collect(Collectors.toList());

// 2. Equivalent method reference
List<Integer> numbers2 = values.stream()
// Lambda form first: value -> Integer.parseInt(value)
        .map(Integer::parseInt)
        .collect(Collectors.toList());
```

`Integer.parseInt(value)` is a static method call, so the method reference uses the class name: `Integer::parseInt`.

### 1.2.4 Constructor reference

```java
List<String> names = Arrays.asList("Gautam", "Amit");

// 1. Lambda expression first
List<StringBuilder> builders1 = names.stream()
        .map(name -> new StringBuilder(name))
        .collect(Collectors.toList());

// 2. Equivalent constructor reference
List<StringBuilder> builders2 = names.stream()
// Lambda form first: () -> new StringBuilder()
        .map(StringBuilder::new)
        .collect(Collectors.toList());
```

`StringBuilder::new` means “call the matching StringBuilder constructor with the input argument.”

### 1.2.5 Employee getter examples

Assume `Employee` has `getName()`, `getSalary()`, `getAge()`, and `isActive()` methods.

```java
// 1. Lambda expressions first
employees.stream().map(employee -> employee.getName());
employees.stream().mapToInt(employee -> employee.getAge());
employees.stream().filter(employee -> employee.isActive());

// 2. Equivalent method references
// Lambda form first: employee -> employee.getName()
employees.stream().map(Employee::getName);
// Lambda form first: employee -> employee.getAge()
employees.stream().mapToInt(Employee::getAge);
// Lambda form first: employee -> employee.isActive()
employees.stream().filter(Employee::isActive);
```

### 1.2.6 Comparator examples

```java
// 1. Lambda expression first
Comparator<Employee> bySalary1 =
        (first, second) -> Double.compare(first.getSalary(), second.getSalary());

// 2. Method-reference-based comparator
Comparator<Employee> bySalary2 =
        Comparator.comparingDouble(employee -> employee.getSalary());

// 3. Shorter equivalent using a method reference
Comparator<Employee> bySalary3 =
// Lambda form first: employee -> employee.getSalary()
        Comparator.comparingDouble(Employee::getSalary);
```

The third version is shorthand for the lambda used by `comparingDouble`. The two-argument comparator lambda in the first version is a different, explicit way to express the comparison.

### 1.2.7 Important: not every lambda has a direct method-reference equivalent

A lambda can contain multiple statements, calculations, conditions, or combine several method calls. A method reference can only stand in for a compatible method or constructor invocation.

```java
// Lambda: custom logic
employees.forEach(employee -> {
    String name = employee.getName().toUpperCase();
    System.out.println("Employee: " + name);
});
```

There is no single direct method reference for this whole block because it performs multiple operations.

### 1.2.8 How to convert a lambda into a method reference

1. Read the lambda from left to right: identify its input parameter.
2. Find the method being called on that parameter, or the static method/constructor being invoked.
3. Check whether the lambda does anything else besides that invocation.
4. If it only forwards its input to that method/constructor, check whether a method reference has the matching functional-interface signature.
5. Write the lambda first in your notes, then the method reference below it.

**Interview reminder:** `->` is the lambda syntax; `::` is method-reference syntax. Understand the lambda first. Treat the method reference as a shorter way to express the same compatible method call.

**Recommended reading order:** understand `? extends` and `? super` below before studying the Stream signatures. Stream APIs use these bounds repeatedly: `? extends` commonly describes values produced by a function, while `? super` commonly describes values consumed by a function, predicate, or consumer.

## 2. Intermediate operations

Intermediate operations return another stream. They are lazy: they
generally run only when a terminal operation starts consuming the
pipeline.

Assume:

``` java
Stream<Employee> employees = employeeList.stream();
```

### 2.1 `filter()`

``` java
Stream<T> filter(Predicate<? super T> predicate);
```

**Input:** condition `T -> boolean`\
**Output:** stream containing only elements for which the condition is
true.\
**Generic meaning:** `T` remains the same; filtering does not change the
element type.

``` java
Stream<Employee> highPaid = employees.filter(e -> e.getSalary() > 100_000);
```

Variants:

``` java
// Lambda form first: employee -> employee.isActive()
.filter(Employee::isActive)
.filter(e -> e.getAge() >= 18 && e.getSalary() > 50_000)
// Lambda form first: value -> value != null
.filter(Objects::nonNull)
```

### 2.2 `map()`

``` java
<R> Stream<R> map(Function<? super T, ? extends R> mapper);
```

**Input:** function `T -> R`\
**Output:** `Stream<R>`\
**Generic meaning:** transforms each element; input and output types may
differ.

``` java
// Lambda form first: employee -> employee.getName()
Stream<String> names = employees.map(Employee::getName);
// Lambda form first: employee -> employee.getAge()
Stream<Integer> ages = employees.map(Employee::getAge);
```

Variants:

``` java
.map(e -> e.getName().toUpperCase())       // Employee -> String
// Lambda form first: employee -> employee.getSalary()
.map(Employee::getSalary)                  // Employee -> Double
.map(e -> new EmployeeDto(e.getId(), e.getName())) // Employee -> DTO
```

### 2.3 `mapToInt()`, `mapToLong()`, `mapToDouble()`

``` java
IntStream mapToInt(ToIntFunction<? super T> mapper);
LongStream mapToLong(ToLongFunction<? super T> mapper);
DoubleStream mapToDouble(ToDoubleFunction<? super T> mapper);
```

These convert an object stream into a primitive stream, avoiding
wrapper-object handling for numeric stream operations.

``` java
// Lambda form first: employee -> employee.getAge()
int totalAge = employees.mapToInt(Employee::getAge).sum();
// Lambda form first: employee -> employee.getId()
long totalIds = employees.mapToLong(Employee::getId).sum();
// Lambda form first: employee -> employee.getSalary()
double averageSalary = employees.mapToDouble(Employee::getSalary).average().orElse(0);
```

### 2.4 `flatMap()`

``` java
<R> Stream<R> flatMap(
    Function<? super T, ? extends Stream<? extends R>> mapper);
```

**Input:** each `T` is mapped to a stream of `R`.\
**Output:** all inner streams are flattened into one `Stream<R>`.

``` java
Stream<String> allSkills = employees
    .flatMap(e -> e.getSkills().stream());
```

Type example: `Stream<Employee>` → mapper returns `Stream<String>` →
result is `Stream<String>`.

### 2.5 `flatMapToInt()`, `flatMapToLong()`, `flatMapToDouble()`

``` java
IntStream flatMapToInt(
    Function<? super T, ? extends IntStream> mapper);
LongStream flatMapToLong(
    Function<? super T, ? extends LongStream> mapper);
DoubleStream flatMapToDouble(
    Function<? super T, ? extends DoubleStream> mapper);
```

``` java
int totalMarks = students
    .flatMapToInt(s -> Arrays.stream(s.getMarks()))
    .sum();
```

### 2.6 `distinct()`

``` java
Stream<T> distinct();
```

Removes duplicate elements according to `equals()` and `hashCode()`. The
element type remains `T`.

``` java
Stream<Integer> unique = numbers.stream().distinct();
```

For custom classes, define equality consistently if logical rather than
object-identity uniqueness is required.

### 2.7 `sorted()`

``` java
Stream<T> sorted();
Stream<T> sorted(Comparator<? super T> comparator);
```

Sorts by natural order or a supplied comparator. The result remains
`Stream<T>`.

``` java
Stream<Integer> ascending = numbers.stream().sorted();
Stream<Employee> bySalary = employees.sorted(
// Lambda form first: employee -> employee.getSalary()
    Comparator.comparingDouble(Employee::getSalary));
Stream<Employee> descending = employees.sorted(
// Lambda form first: employee -> employee.getSalary()
    Comparator.comparingDouble(Employee::getSalary).reversed());
```

### 2.8 `peek()`

``` java
Stream<T> peek(Consumer<? super T> action);
```

Runs an action as elements pass through the pipeline; returns the same
element type. Primarily useful for debugging/inspection, not business
side effects.

``` java
List<String> names = employees
    .peek(e -> System.out.println("Before map: " + e.getId()))
// Lambda form first: employee -> employee.getName()
    .map(Employee::getName)
    .collect(Collectors.toList());
```

### 2.9 `limit()` and `skip()`

``` java
Stream<T> limit(long maxSize);
Stream<T> skip(long n);
```

Both preserve `T`. `limit` keeps at most the first `maxSize` elements;
`skip` discards the first `n`.

``` java
List<Employee> firstFive = employees.limit(5).collect(Collectors.toList());
List<Employee> afterTen = employees.skip(10).collect(Collectors.toList());
```

## 3. Terminal operations

Terminal operations trigger stream processing and produce a non-stream
result or a side effect. A stream cannot be reused after a terminal
operation.

### 3.1 `forEach()` and `forEachOrdered()`

``` java
void forEach(Consumer<? super T> action);
void forEachOrdered(Consumer<? super T> action);
```

Accept a `T`, return `void`. `forEachOrdered` preserves encounter order
when one exists, including on a parallel stream.

``` java
employees.forEach(e -> System.out.println(e.getName()));
// Lambda form first: value -> System.out.println(value)
employees.forEachOrdered(System.out::println);
```

### 3.2 `toArray()`

``` java
Object[] toArray();
<A> A[] toArray(IntFunction<A[]> generator);
```

The first overload returns `Object[]`. The generic overload creates a
correctly typed array.

``` java
// Lambda form first: employee -> employee.getName()
Object[] objects = employees.map(Employee::getName).toArray();
// Lambda form first: employee -> employee.getName()
// Lambda form first: size -> new String[size]
String[] names = employees.map(Employee::getName).toArray(String[]::new);
```

Here `<A>` is the array component type, so `A[]` can be `String[]`.

### 3.3 `reduce()` --- three overloads

``` java
Optional<T> reduce(BinaryOperator<T> accumulator);

T reduce(T identity, BinaryOperator<T> accumulator);

<U> U reduce(
    U identity,
    BiFunction<U, ? super T, U> accumulator,
    BinaryOperator<U> combiner);
```

**Overload 1 --- no identity:** combines values and returns
`Optional<T>` because the stream may be empty.

``` java
// Lambda form first: (left, right) -> left + right
Optional<Integer> total = numbers.stream().reduce(Integer::sum);
```

**Overload 2 --- identity:** starts with an identity value and returns
`T`.

``` java
// Lambda form first: (left, right) -> left + right
int total = numbers.stream().reduce(0, Integer::sum);
```

**Overload 3 --- result type can differ from input type:** `<U>` is the
accumulation/result type. The accumulator receives current `U` plus one
input `T`, and returns `U`; the combiner merges two partial `U` results.

``` java
Integer totalAge = employees.stream().reduce(
    0,
    (sum, employee) -> sum + employee.getAge(),
// Lambda form first: (left, right) -> left + right
    Integer::sum
);
```

For parallel reductions, the identity, accumulator and combiner must
obey the required associative/identity rules. Prefer
`mapToInt(...).sum()` for simple numeric sums.

### 3.4 `collect()` --- two overloads

``` java
<R, A> R collect(Collector<? super T, A, R> collector);

<R> R collect(
    Supplier<R> supplier,
    BiConsumer<R, ? super T> accumulator,
    BiConsumer<R, R> combiner);
```

**Collector overload:** `T` is the input element, `A` is the
intermediate mutable container, and `R` is the final result.

``` java
List<String> names = employees.stream()
// Lambda form first: employee -> employee.getName()
    .map(Employee::getName)
    .collect(Collectors.toList());
```

**Three-function overload:** - `Supplier<R>` creates an empty result
container. - `BiConsumer<R, ? super T>` adds one stream element to it. -
`BiConsumer<R, R>` combines partial containers, especially for parallel
processing.

``` java
StringBuilder joined = employees.stream().collect(
// Lambda form first: () -> new StringBuilder()
    StringBuilder::new,
    (builder, employee) -> builder.append(employee.getName()).append(","),
// Lambda form first: (left, right) -> left.append(right)
    StringBuilder::append
);
```

### 3.5 `min()` and `max()`

``` java
Optional<T> min(Comparator<? super T> comparator);
Optional<T> max(Comparator<? super T> comparator);
```

Return `Optional<T>` because the stream may be empty.

``` java
Optional<Employee> highest = employees.max(
// Lambda form first: employee -> employee.getSalary()
    Comparator.comparingDouble(Employee::getSalary));
```

### 3.6 `count()`

``` java
long count();
```

Returns the number of elements as `long`.

``` java
// Lambda form first: employee -> employee.isActive()
long activeCount = employees.filter(Employee::isActive).count();
```

### 3.7 Matching operations

``` java
boolean anyMatch(Predicate<? super T> predicate);
boolean allMatch(Predicate<? super T> predicate);
boolean noneMatch(Predicate<? super T> predicate);
```

-   `anyMatch`: at least one element matches.
-   `allMatch`: every element matches; true for an empty stream.
-   `noneMatch`: no element matches; true for an empty stream.

``` java
boolean hasSenior = employees.anyMatch(e -> e.getAge() >= 60);
// Lambda form first: employee -> employee.isActive()
boolean everyoneActive = employees.allMatch(Employee::isActive);
boolean noNegativeSalary = employees.noneMatch(e -> e.getSalary() < 0);
```

These are short-circuiting terminal operations: they may stop once the
answer is known.

### 3.8 Find operations

``` java
Optional<T> findFirst();
Optional<T> findAny();
```

Both return an `Optional<T>`. `findFirst` returns the first element in
encounter order where that order exists. `findAny` may return any
element and is useful when order is not important, particularly with
parallel streams.

``` java
// Lambda form first: employee -> employee.isActive()
Optional<Employee> firstActive = employees.filter(Employee::isActive).findFirst();
// Lambda form first: employee -> employee.isActive()
Optional<Employee> anyActive = employees.filter(Employee::isActive).findAny();
```

## 4. `Collectors` --- generic definitions and overloads

`Collectors` is a utility class containing factory methods that create
`Collector` objects. These collectors are passed to
`Stream.collect(...)`.

### 4.1 `toList()`, `toSet()`, `toCollection()`

``` java
<T> Collector<T, ?, List<T>> toList();
<T> Collector<T, ?, Set<T>> toSet();
<T, C extends Collection<T>> Collector<T, ?, C>
    toCollection(Supplier<C> collectionFactory);
```

-   `T`: stream element type.
-   `?`: collector's internal accumulation type is intentionally hidden
    from the caller.
-   `C`: concrete collection type requested from the supplier.

``` java
List<Employee> list = employees.collect(Collectors.toList());
// Lambda form first: employee -> employee.getDepartment()
Set<String> departments = employees.map(Employee::getDepartment)
    .collect(Collectors.toSet());
LinkedList<Employee> linked = employees.collect(
// Lambda form first: () -> new LinkedList<>()
    Collectors.toCollection(LinkedList::new));
```

Do not assume `toList()` or `toSet()` promises a particular concrete
implementation or mutability contract.

### 4.2 `toMap()` --- four-argument shapes (three overloads)

``` java
<T, K, U> Collector<T, ?, Map<K, U>> toMap(
    Function<? super T, ? extends K> keyMapper,
    Function<? super T, ? extends U> valueMapper);

<T, K, U> Collector<T, ?, Map<K, U>> toMap(
    Function<? super T, ? extends K> keyMapper,
    Function<? super T, ? extends U> valueMapper,
    BinaryOperator<U> mergeFunction);

<T, K, U, M extends Map<K, U>> Collector<T, ?, M> toMap(
    Function<? super T, ? extends K> keyMapper,
    Function<? super T, ? extends U> valueMapper,
    BinaryOperator<U> mergeFunction,
    Supplier<M> mapSupplier);
```

**What each generic means** - `T`: each input stream element,
e.g. `Employee`. - `K`: key type, e.g. `Long` employee ID. - `U`: mapped
value type, e.g. `Employee` or `String`. - `M`: concrete map type
supplied by the fourth overload. - `keyMapper`: `T -> K`. -
`valueMapper`: `T -> U`. - `mergeFunction`: `(U, U) -> U`, resolves
duplicate keys. - `mapSupplier`: creates the map implementation.

**Overload 1 --- no duplicate-key strategy:** throws
`IllegalStateException` if two elements produce the same key.

``` java
Map<Long, Employee> byId = employees.stream()
// Lambda form first: value -> value
// Lambda form first: employee -> employee.getId()
    .collect(Collectors.toMap(Employee::getId, Function.identity()));
```

**Overload 2 --- duplicate-key handling:**

``` java
Map<String, Employee> byEmail = employees.stream()
    .collect(Collectors.toMap(
// Lambda form first: employee -> employee.getEmail()
        Employee::getEmail,
        Function.identity(),
        (existing, replacement) -> replacement
    ));
```

The merge lambda receives the old and new values for the same key.
Return the value that should remain. For example, `(a, b) -> a` keeps
the first; `(a, b) -> b` keeps the later value in the merge encounter
sequence.

**Overload 3 --- choose map implementation:**

``` java
Map<String, Employee> sortedByEmail = employees.stream()
    .collect(Collectors.toMap(
// Lambda form first: employee -> employee.getEmail()
        Employee::getEmail,
        Function.identity(),
        (a, b) -> b,
// Lambda form first: () -> new TreeMap<>()
        TreeMap::new
    ));
```

### 4.3 `toConcurrentMap()`

``` java
<T, K, U> Collector<T, ?, ConcurrentMap<K, U>> toConcurrentMap(
    Function<? super T, ? extends K> keyMapper,
    Function<? super T, ? extends U> valueMapper);

<T, K, U> Collector<T, ?, ConcurrentMap<K, U>> toConcurrentMap(
    Function<? super T, ? extends K> keyMapper,
    Function<? super T, ? extends U> valueMapper,
    BinaryOperator<U> mergeFunction);

<T, K, U, M extends ConcurrentMap<K, U>>
    Collector<T, ?, M> toConcurrentMap(
        Function<? super T, ? extends K> keyMapper,
        Function<? super T, ? extends U> valueMapper,
        BinaryOperator<U> mergeFunction,
        Supplier<M> mapSupplier);
```

Same mapping/duplicate-key concepts as `toMap`, but produces a
concurrent map collector. Use when concurrent collection semantics are
suitable; it is not a blanket guarantee that unrelated side effects are
thread-safe.

### 4.4 `groupingBy()` --- three overloads

``` java
<T, K> Collector<T, ?, Map<K, List<T>>> groupingBy(
    Function<? super T, ? extends K> classifier);

<T, K, A, D> Collector<T, ?, Map<K, D>> groupingBy(
    Function<? super T, ? extends K> classifier,
    Collector<? super T, A, D> downstream);

<T, K, D, A, M extends Map<K, D>>
    Collector<T, ?, M> groupingBy(
        Function<? super T, ? extends K> classifier,
        Supplier<M> mapFactory,
        Collector<? super T, A, D> downstream);
```

**Generic meanings** - `T`: input element, e.g. `Employee`. - `K`: group
key, e.g. department name. - `A`: downstream collector's intermediate
accumulation type. - `D`: downstream collector's final value for each
group. - `M`: map implementation type, e.g. `TreeMap`. - `classifier`:
`T -> K`, decides which group receives an element. - `downstream`:
collects the elements inside each group and produces `D`. -
`mapFactory`: creates the outer map.

**Overload 1 --- group into lists:**

``` java
Map<String, List<Employee>> employeesByDepartment = employees.stream()
// Lambda form first: employee -> employee.getDepartment()
    .collect(Collectors.groupingBy(Employee::getDepartment));
```

Type substitution: `T = Employee`, `K = String`; default downstream is a
list collector, so result is `Map<String, List<Employee>>`.

**Overload 2 --- group and calculate a downstream result:**

``` java
Map<String, Long> countByDepartment = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
        Collectors.counting()
    ));
```

Here downstream collector has `D = Long`; therefore the result is
`Map<String, Long>`.

More downstream variants:

``` java
// Average salary by department
Map<String, Double> averageSalary = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: employee -> employee.getSalary()
        Collectors.averagingDouble(Employee::getSalary)
    ));

// Names in each department
Map<String, List<String>> namesByDepartment = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: employee -> employee.getName()
        Collectors.mapping(Employee::getName, Collectors.toList())
    ));

// Total salary by department
Map<String, Double> totalSalary = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: employee -> employee.getSalary()
        Collectors.summingDouble(Employee::getSalary)
    ));

// Highest-paid employee per department
Map<String, Optional<Employee>> highestPaid = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: employee -> employee.getSalary()
        Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary))
    ));
```

**Overload 3 --- choose outer map and downstream collector:**

``` java
Map<String, Long> sortedCounts = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: () -> new TreeMap<>()
        TreeMap::new,
        Collectors.counting()
    ));
```

The map factory controls the outer map; the downstream collector
controls each group's value.

### 4.5 `groupingByConcurrent()` --- three overloads

``` java
<T, K> Collector<T, ?, ConcurrentMap<K, List<T>>> groupingByConcurrent(
    Function<? super T, ? extends K> classifier);

<T, K, A, D> Collector<T, ?, ConcurrentMap<K, D>> groupingByConcurrent(
    Function<? super T, ? extends K> classifier,
    Collector<? super T, A, D> downstream);

<T, K, A, D, M extends ConcurrentMap<K, D>>
    Collector<T, ?, M> groupingByConcurrent(
        Function<? super T, ? extends K> classifier,
        Supplier<M> mapFactory,
        Collector<? super T, A, D> downstream);
```

Conceptually like `groupingBy`, but uses a concurrent map and is a
concurrent/unordered collector.

``` java
ConcurrentMap<String, List<Employee>> groups = employees.parallelStream()
// Lambda form first: employee -> employee.getDepartment()
    .collect(Collectors.groupingByConcurrent(Employee::getDepartment));

ConcurrentMap<String, Long> counts = employees.parallelStream()
    .collect(Collectors.groupingByConcurrent(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment, Collectors.counting()));
```

### 4.6 `partitioningBy()` --- two overloads

``` java
<T> Collector<T, ?, Map<Boolean, List<T>>> partitioningBy(
    Predicate<? super T> predicate);

<T, D, A> Collector<T, ?, Map<Boolean, D>> partitioningBy(
    Predicate<? super T> predicate,
    Collector<? super T, A, D> downstream);
```

**Generic meanings** - `T`: input element. - `predicate`:
`T -> boolean`. - `A`: downstream intermediate accumulation type. - `D`:
downstream final result type.

Unlike `groupingBy`, partitioning always creates exactly two logical
buckets: `true` and `false`.

**Overload 1 --- lists in the two buckets:**

``` java
Map<Boolean, List<Employee>> salaryPartition = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getSalary() >= 100_000));

List<Employee> aboveThreshold = salaryPartition.get(true);
List<Employee> belowThreshold = salaryPartition.get(false);
```

**Overload 2 --- downstream collector:**

``` java
Map<Boolean, Long> counts = employees.stream()
    .collect(Collectors.partitioningBy(
        e -> e.getSalary() >= 100_000,
        Collectors.counting()
    ));
```

More variants:

``` java
Map<Boolean, Double> averageSalary = employees.stream()
    .collect(Collectors.partitioningBy(
// Lambda form first: employee -> employee.isActive()
        Employee::isActive,
// Lambda form first: employee -> employee.getSalary()
        Collectors.averagingDouble(Employee::getSalary)
    ));

Map<Boolean, Set<String>> departmentNames = employees.stream()
    .collect(Collectors.partitioningBy(
// Lambda form first: employee -> employee.isActive()
        Employee::isActive,
// Lambda form first: employee -> employee.getDepartment()
        Collectors.mapping(Employee::getDepartment, Collectors.toSet())
    ));
```

### 4.7 `mapping()`

``` java
<T, U, A, R> Collector<T, ?, R> mapping(
    Function<? super T, ? extends U> mapper,
    Collector<? super U, A, R> downstream);
```

Maps each incoming `T` to `U`, then feeds `U` into the downstream
collector. Most often used inside `groupingBy` or `partitioningBy`.

``` java
Map<String, List<String>> namesByDepartment = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: employee -> employee.getName()
        Collectors.mapping(Employee::getName, Collectors.toList())
    ));
```

Type flow: `Employee (T)` → `String (U)` → downstream `toList()` →
`List<String> (R)`.

### 4.8 `collectingAndThen()`

``` java
<T, A, R, RR> Collector<T, A, RR> collectingAndThen(
    Collector<T, A, R> downstream,
    Function<R, RR> finisher);
```

Collects using the downstream collector, then transforms its finished
result `R` into `RR`.

``` java
List<String> immutableNames = employees.stream()
// Lambda form first: employee -> employee.getName()
    .map(Employee::getName)
    .collect(Collectors.collectingAndThen(
        Collectors.toList(),
// Lambda form first: list -> Collections.unmodifiableList(list)
        Collections::unmodifiableList
    ));
```

### 4.9 `reducing()` --- three overloads

``` java
<T> Collector<T, ?, Optional<T>> reducing(BinaryOperator<T> op);

<T> Collector<T, ?, T> reducing(
    T identity, BinaryOperator<T> op);

<T, U> Collector<T, ?, U> reducing(
    U identity,
    Function<? super T, ? extends U> mapper,
    BinaryOperator<U> op);
```

-   First: combines `T` values, result is `Optional<T>`.
-   Second: starts with identity `T`, result is `T`.
-   Third: maps each input `T` to `U`, then combines `U` values; result
    is `U`.

``` java
int ageTotal = employees.stream().collect(
// Lambda form first: employee -> employee.getAge()
// Lambda form first: (left, right) -> left + right
    Collectors.reducing(0, Employee::getAge, Integer::sum));
```

For straightforward totals, `summingInt`/`summingDouble` or primitive
streams are usually clearer.

### 4.10 Numeric and summary collectors

``` java
<T> Collector<T, ?, Long> counting();

<T> Collector<T, ?, Integer> summingInt(ToIntFunction<? super T> mapper);
<T> Collector<T, ?, Long> summingLong(ToLongFunction<? super T> mapper);
<T> Collector<T, ?, Double> summingDouble(ToDoubleFunction<? super T> mapper);

<T> Collector<T, ?, Double> averagingInt(ToIntFunction<? super T> mapper);
<T> Collector<T, ?, Double> averagingLong(ToLongFunction<? super T> mapper);
<T> Collector<T, ?, Double> averagingDouble(ToDoubleFunction<? super T> mapper);

<T> Collector<T, ?, IntSummaryStatistics> summarizingInt(
    ToIntFunction<? super T> mapper);
<T> Collector<T, ?, LongSummaryStatistics> summarizingLong(
    ToLongFunction<? super T> mapper);
<T> Collector<T, ?, DoubleSummaryStatistics> summarizingDouble(
    ToDoubleFunction<? super T> mapper);
```

Examples:

``` java
long count = employees.stream().collect(Collectors.counting());
// Lambda form first: employee -> employee.getSalary()
double total = employees.stream().collect(Collectors.summingDouble(Employee::getSalary));
// Lambda form first: employee -> employee.getSalary()
double average = employees.stream().collect(Collectors.averagingDouble(Employee::getSalary));
DoubleSummaryStatistics stats = employees.stream()
// Lambda form first: employee -> employee.getSalary()
    .collect(Collectors.summarizingDouble(Employee::getSalary));
```

### 4.11 `joining()`

``` java
Collector<CharSequence, ?, String> joining();
Collector<CharSequence, ?, String> joining(CharSequence delimiter);
Collector<CharSequence, ?, String> joining(
    CharSequence delimiter, CharSequence prefix, CharSequence suffix);
```

Works on `CharSequence` elements, not arbitrary objects; map objects to
strings first.

``` java
String names = employees.stream()
// Lambda form first: employee -> employee.getName()
    .map(Employee::getName)
    .collect(Collectors.joining(", ", "[", "]"));
```

### 4.12 `minBy()` and `maxBy()`

``` java
<T> Collector<T, ?, Optional<T>> minBy(Comparator<? super T> comparator);
<T> Collector<T, ?, Optional<T>> maxBy(Comparator<? super T> comparator);
```

``` java
Map<String, Optional<Employee>> maxByDepartment = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
// Lambda form first: employee -> employee.getSalary()
        Collectors.maxBy(Comparator.comparingDouble(Employee::getSalary))
    ));
```

### 4.13 Java 8 collector methods at a glance

  ----------------------------------------------------------------------------------------------------
  Collector method                                Input / key generic         Result value
  ----------------------------------------------- --------------------------- ------------------------
  `toList()`                                      `T`                         `List<T>`

  `toSet()`                                       `T`                         `Set<T>`

  `toCollection(factory)`                         `T`,                        `C`
                                                  `C extends Collection<T>`   

  `toMap(key, value)`                             `T -> K`, `T -> U`          `Map<K,U>`

  `toMap(key, value, merge)`                      `T -> K`, `T -> U`,         `Map<K,U>`
                                                  `(U,U)->U`                  

  `toMap(key, value, merge, factory)`             plus `M extends Map<K,U>`   `M`

  `groupingBy(classifier)`                        `T -> K`                    `Map<K,List<T>>`

  `groupingBy(classifier, downstream)`            `T -> K`, downstream result `Map<K,D>`
                                                  `D`                         

  `groupingBy(classifier, factory, downstream)`   plus map type `M`           `M`

  `partitioningBy(predicate)`                     `T -> boolean`              `Map<Boolean,List<T>>`

  `partitioningBy(predicate, downstream)`         `T -> boolean`, downstream  `Map<Boolean,D>`
                                                  result `D`                  

  `mapping(mapper, downstream)`                   `T -> U`                    downstream result `R`

  `collectingAndThen(downstream, finisher)`       downstream `R -> RR`        `RR`

  `reducing(...)`                                 `T` or mapped `U`           `T`, `U`, or
                                                                              `Optional<T>`
  ----------------------------------------------------------------------------------------------------

## 5. `Collector` interface --- what A and R mean

Simplified Java 8 interface shape:

``` java
public interface Collector<T, A, R> {
    Supplier<A> supplier();
    BiConsumer<A, T> accumulator();
    BinaryOperator<A> combiner();
    Function<A, R> finisher();
    Set<Characteristics> characteristics();
}
```

-   `T`: incoming stream element.
-   `A`: mutable intermediate accumulation container.
-   `R`: final result returned from `collect`.
-   `supplier`: creates an empty `A`.
-   `accumulator`: adds one `T` into `A`.
-   `combiner`: merges two partial `A` containers.
-   `finisher`: converts `A` into final `R`.
-   characteristics: describes collector properties such as
    `CONCURRENT`, `UNORDERED`, and `IDENTITY_FINISH`.

Example concept: for `toList()`, `T = Employee`, `A` is an internal
list-like accumulation container, and `R = List<Employee>`.

## 6. Common interview comparisons

  -----------------------------------------------------------------------
  Method                              Main distinction
  ----------------------------------- -----------------------------------
  `map` vs `flatMap`                  `map` maps one item to one result;
                                      `flatMap` maps to streams and
                                      flattens them

  `filter` vs `map`                   `filter` keeps/removes; `map`
                                      transforms

  `reduce` vs `collect`               `reduce` combines values; `collect`
                                      performs mutable accumulation into
                                      a result container

  `groupingBy` vs `partitioningBy`    classifier can create many keys;
                                      predicate creates true/false
                                      buckets

  `toMap` vs `groupingBy`             `toMap` creates one mapped value
                                      per key and needs duplicate-key
                                      handling; `groupingBy` naturally
                                      accumulates multiple elements per
                                      key

  `findFirst` vs `findAny`            encounter-order first vs any
                                      available match

  `forEach` vs `forEachOrdered`       no encounter-order guarantee vs
                                      preserve encounter order when
                                      defined

  `min/max` vs                        stream terminal returns
  `Collectors.minBy/maxBy`            `Optional<T>` directly; collector
                                      can be composed downstream inside
                                      grouping
  -----------------------------------------------------------------------

## 7. Common generic type walkthroughs

### Example A --- `toMap`

``` java
Map<Long, String> employeeNames = employees.stream()
    .collect(Collectors.toMap(
// Lambda form first: employee -> employee.getId()
        Employee::getId,
// Lambda form first: employee -> employee.getName()
        Employee::getName,
        (oldName, newName) -> newName
    ));
```

Substitution: - `T = Employee` - `K = Long` - `U = String` - key mapper:
`Employee -> Long` - value mapper: `Employee -> String` - merge:
`(String, String) -> String` - final type: `Map<Long, String>`

### Example B --- `groupingBy` with `counting`

``` java
Map<String, Long> counts = employees.stream()
    .collect(Collectors.groupingBy(
// Lambda form first: employee -> employee.getDepartment()
        Employee::getDepartment,
        Collectors.counting()
    ));
```

Substitution: - `T = Employee` - `K = String` - downstream `A` =
internal counting accumulator - downstream `D = Long` - final type:
`Map<String, Long>`

### Example C --- `partitioningBy` with `mapping`

``` java
Map<Boolean, Set<String>> namesByActive = employees.stream()
    .collect(Collectors.partitioningBy(
// Lambda form first: employee -> employee.isActive()
        Employee::isActive,
// Lambda form first: employee -> employee.getName()
        Collectors.mapping(Employee::getName, Collectors.toSet())
    ));
```

Substitution: - outer input `T = Employee` - predicate:
`Employee -> boolean` - mapping output `U = String` - downstream result
`D = Set<String>` - final type: `Map<Boolean, Set<String>>`

### Example D --- `collect` with a different result type

``` java
Integer totalAge = employees.stream().collect(
    () -> new int[1],
    (box, employee) -> box[0] += employee.getAge(),
    (left, right) -> left[0] += right[0]
)[0];
```

This illustrates the supplier/accumulator/combiner shape. For ordinary
code, first understand the lambda form
    `mapToInt(employee -> employee.getAge()).sum()`, then compare it
    with `mapToInt(Employee::getAge).sum()`.

## 8. Java 8 version boundary

The following often appear in modern Stream examples but are **not Java
8 APIs**: - `Stream.toList()` --- Java 16. In Java 8 use
`.collect(Collectors.toList())`. - `Stream.ofNullable()` --- Java 9. -
`takeWhile()` and `dropWhile()` --- Java 9. -
`Stream.iterate(seed, predicate, next)` --- Java 9. -
`Optional.stream()` --- Java 9. - `Collectors.filtering()` and
`Collectors.flatMapping()` --- Java 9.

For Java 8 interviews, stick to the signatures in this reference.

## 9. A practical way to decode any Stream generic signature

When you see a method, ask these questions in order:

1.  What is the current stream element type `T`?
2.  Which functional interface does the method accept?
3.  What input does that functional interface receive?
4.  What does its lambda return?
5.  Does the operation preserve `T`, change it to `R`, or aggregate it?
6.  What is the method's final return type?

For example:

``` java
<R> Stream<R> map(Function<? super T, ? extends R> mapper);
```

The lambda receives a `T`, returns an `R`, and the pipeline becomes
`Stream<R>`.

For:

``` java
<T, K, U> Collector<T, ?, Map<K, U>> toMap(
    Function<? super T, ? extends K> keyMapper,
    Function<? super T, ? extends U> valueMapper);
```

Each stream element `T` is transformed twice: once to a key `K`, once to
a value `U`; the collector builds `Map<K,U>`.


---

# 10. Java 8 Coding Interview Practice

This section extends the Stream API reference with commonly asked string,
array, and pattern problems. Examples use Java 8 APIs only.

## 10.1 How to approach a coding interview problem

Before writing code:

1. Clarify the input, expected output, constraints, and whether mutation is allowed.
2. Work through a small example by hand.
3. Identify the core operation: counting, searching, sorting, reversing, grouping, or indexing.
4. Choose a suitable data structure: `Map`, `Set`, array, `StringBuilder`, or stack.
5. Write a straightforward solution first; then optimize if constraints require it.
6. Test empty input, one element, duplicates, negative values, and boundary cases.
7. State time and space complexity.

### Streams versus loops

| Prefer Java 8 Streams when... | Prefer loops when... |
|---|---|
| Filtering and transforming collections | Updating an array in place |
| Grouping or counting values | Two-pointer or sliding-window logic |
| Finding min/max or aggregating values | Index-heavy algorithms |
| Converting one collection into another | Pattern printing |
| The pipeline reads clearly | Early exits or complex state changes are central |

Streams are not automatically faster than loops. Choose the version that is easiest to read, test, and maintain. Avoid stateful side effects inside stream operations.

Common Java 8 imports:

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;
```

---

## 10.2 String coding problems

For the examples below, assume the relevant input is non-null unless null handling is explicitly added.

### 1. Reverse the complete string

**Loop solution**

```java
static String reverse(String s) {
    StringBuilder result = new StringBuilder();
    for (int i = s.length() - 1; i >= 0; i--) {
        result.append(s.charAt(i));
    }
    return result.toString();
}
```

**Java 8 solution**

```java
static String reverseUsingStream(String s) {
    return IntStream.range(0, s.length())
            .map(i -> s.length() - 1 - i)
// Lambda form first: index -> s.charAt(index)
            .mapToObj(s::charAt)
// Lambda form first: value -> String.valueOf(value)
            .map(String::valueOf)
            .collect(Collectors.joining());
}
```

Example: `"hello"` → `"olleh"`.

Complexity: O(n) time and O(n) output space. The `StringBuilder` version is generally simpler and preferred.

### 2. Reverse each word without changing word order

```java
static String reverseEachWord(String sentence) {
    return Arrays.stream(sentence.split(" ", -1))
            .map(word -> new StringBuilder(word).reverse().toString())
            .collect(Collectors.joining(" "));
}
```

Example: `"Java is good"` → `"avaJ si doog"`.

This simple version splits on literal spaces and retains empty tokens caused by repeated spaces. For arbitrary whitespace normalization, use `trim()`/`split("\\s+")` with care because that changes spacing.

### 3. Reverse the order of words

```java
static String reverseWordOrder(String sentence) {
    String[] words = sentence.trim().split("\\s+");
    return IntStream.range(0, words.length)
            .mapToObj(i -> words[words.length - 1 - i])
            .collect(Collectors.joining(" "));
}
```

Example: `"Java is good"` → `"good is Java"`.

For an empty or whitespace-only string, handle it before splitting:

```java
if (sentence == null || sentence.trim().isEmpty()) return "";
```

### 4. Check whether a string is a palindrome

```java
static boolean isPalindrome(String s) {
    String normalized = s.toLowerCase(Locale.ROOT);
    return IntStream.range(0, normalized.length() / 2)
            .allMatch(i -> normalized.charAt(i)
                    == normalized.charAt(normalized.length() - 1 - i));
}
```

Example: `"Level"` → `true`.

This checks case-insensitively but does not remove spaces or punctuation. If the requirement is to ignore them, normalize the input first.

### 5. Check whether two strings are anagrams

Anagrams contain the same characters with the same frequencies.

```java
static boolean areAnagrams(String a, String b) {
    if (a == null || b == null) return false;

    String x = a.replaceAll("\\s+", "").toLowerCase(Locale.ROOT);
    String y = b.replaceAll("\\s+", "").toLowerCase(Locale.ROOT);

    if (x.length() != y.length()) return false;

    Map<Character, Long> countsX = x.chars()
            .mapToObj(c -> (char) c)
            .collect(Collectors.groupingBy(
                    Function.identity(), Collectors.counting()));

    Map<Character, Long> countsY = y.chars()
            .mapToObj(c -> (char) c)
            .collect(Collectors.groupingBy(
                    Function.identity(), Collectors.counting()));

    return countsX.equals(countsY);
}
```

Example: `"listen"` and `"silent"` → `true`.

For ASCII-only input, sorting character arrays is another straightforward O(n log n) approach. Java `String.chars()` operates on UTF-16 code units; it is not a complete Unicode code-point solution for all supplementary characters.

### 6. Character frequency

```java
static Map<Character, Long> characterFrequency(String s) {
    return s.chars()
            .mapToObj(c -> (char) c)
            .collect(Collectors.groupingBy(
                    Function.identity(),
// Lambda form first: () -> new LinkedHashMap<>()
                    LinkedHashMap::new,
                    Collectors.counting()));
}
```

Example: `"banana"` → `{b=1, a=3, n=2}`.

`LinkedHashMap` preserves the order in which characters first appear.

### 7. Find duplicate characters

```java
static Set<Character> duplicateCharacters(String s) {
    Map<Character, Long> frequency = characterFrequency(s);

    return frequency.entrySet().stream()
            .filter(entry -> entry.getValue() > 1)
// Lambda form first: entry -> entry.getKey()
            .map(Map.Entry::getKey)
// Lambda form first: () -> new LinkedHashSet<>()
            .collect(Collectors.toCollection(LinkedHashSet::new));
}
```

Example: `"programming"` → `[r, g, m]` (in first-appearance order).

### 8. Find the first non-repeated character

```java
static Optional<Character> firstNonRepeated(String s) {
    Map<Character, Long> frequency = characterFrequency(s);

    return s.chars()
            .mapToObj(c -> (char) c)
            .filter(ch -> frequency.get(ch) == 1L)
            .findFirst();
}
```

Example: `"swiss"` → `Optional[w]`.

Why this works: the map stores each character's total frequency; the second stream walks the original sequence and returns the first character whose frequency is one.

### 9. Count vowels

```java
static long countVowels(String s) {
    return s.toLowerCase(Locale.ROOT).chars()
            .filter(c -> "aeiou".indexOf(c) >= 0)
            .count();
}
```

### 10. Reverse only the vowels

```java
static String reverseVowels(String s) {
    char[] chars = s.toCharArray();
    List<Character> vowels = new ArrayList<>();

    for (char ch : chars) {
        if ("aeiouAEIOU".indexOf(ch) >= 0) vowels.add(ch);
    }

    int index = vowels.size() - 1;
    for (int i = 0; i < chars.length; i++) {
        if ("aeiouAEIOU".indexOf(chars[i]) >= 0) {
            chars[i] = vowels.get(index--);
        }
    }
    return new String(chars);
}
```

Example: `"online"` → `"enlino"`.

This is intentionally a loop-based solution: the two passes and replacement indices are clearer than forcing the operation into a stream pipeline.

---

## 10.3 Array coding problems

### 1. Reverse an array

**In-place two-pointer solution**

```java
static void reverseArray(int[] arr) {
    int left = 0, right = arr.length - 1;

    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++;
        right--;
    }
}
```

Time: O(n); extra space: O(1).

### 2. Sort an array

```java
static int[] sortArray(int[] arr) {
    return Arrays.stream(arr).sorted().toArray();
}
```

This returns a new sorted array. For in-place sorting:

```java
Arrays.sort(arr);
```

Typical comparison-sort complexity: O(n log n).

### 3. Find the second-highest distinct number

```java
static OptionalInt secondHighest(int[] arr) {
    return Arrays.stream(arr)
            .distinct()
            .boxed()
            .sorted(Comparator.reverseOrder())
            .skip(1)
// Lambda form first: number -> number.intValue()
            .mapToInt(Integer::intValue)
            .findFirst();
}
```

Example: `[10, 5, 10, 8]` → `OptionalInt[8]`.

This sorts the distinct values. An O(n)-time, O(1)-extra-space loop can track the largest and second-largest distinct values when performance matters.

### 4. Find duplicate array elements

```java
static Set<Integer> duplicateNumbers(int[] arr) {
    Set<Integer> seen = new HashSet<>();
    Set<Integer> duplicates = new LinkedHashSet<>();

    for (int value : arr) {
        if (!seen.add(value)) duplicates.add(value);
    }
    return duplicates;
}
```

Example: `[1, 2, 2, 3, 1]` → `[2, 1]`.

### 5. Frequency of each array element

```java
static Map<Integer, Long> arrayFrequency(int[] arr) {
    return Arrays.stream(arr)
            .boxed()
            .collect(Collectors.groupingBy(
                    Function.identity(),
// Lambda form first: () -> new LinkedHashMap<>()
                    LinkedHashMap::new,
                    Collectors.counting()));
}
```

Example: `[1, 2, 2, 3]` → `{1=1, 2=2, 3=1}`.

### 6. Find a missing number from 1 to n

Assumption: the array contains distinct numbers from `1` through `n`, with exactly one missing.

```java
static int missingNumber(int[] arr, int n) {
    long expected = (long) n * (n + 1) / 2;
    long actual = Arrays.stream(arr).asLongStream().sum();
    return (int) (expected - actual);
}
```

Example: `arr = [1, 2, 4, 5]`, `n = 5` → `3`.

Time: O(n); extra space: O(1). The assumptions matter: duplicates or values outside the range invalidate this sum approach.

### 7. Rotate an array to the right by k positions

```java
static void rotateRight(int[] arr, int k) {
    int n = arr.length;
    if (n == 0) return;

    k = ((k % n) + n) % n;
    reverseRange(arr, 0, n - 1);
    reverseRange(arr, 0, k - 1);
    reverseRange(arr, k, n - 1);
}

static void reverseRange(int[] arr, int left, int right) {
    while (left < right) {
        int temp = arr[left];
        arr[left++] = arr[right];
        arr[right--] = temp;
    }
}
```

Example: `[1, 2, 3, 4, 5]`, `k = 2` → `[4, 5, 1, 2, 3]`.

Time: O(n); extra space: O(1). For a left rotation, use `k = ((k % n) + n) % n` and reverse the first `k`, remaining `n-k`, then the whole array.

### 8. Merge two sorted arrays

```java
static int[] mergeSorted(int[] a, int[] b) {
    int[] result = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;

    while (i < a.length && j < b.length) {
        if (a[i] <= b[j]) result[k++] = a[i++];
        else result[k++] = b[j++];
    }

    while (i < a.length) result[k++] = a[i++];
    while (j < b.length) result[k++] = b[j++];

    return result;
}
```

Time: O(n + m); extra space: O(n + m). This assumes both inputs are already sorted.

### 9. Move all zeros to the end

```java
static void moveZerosToEnd(int[] arr) {
    int write = 0;

    for (int value : arr) {
        if (value != 0) arr[write++] = value;
    }

    while (write < arr.length) arr[write++] = 0;
}
```

Example: `[0, 1, 0, 3, 12]` → `[1, 3, 12, 0, 0]`.

The relative order of non-zero values is preserved. Time: O(n); extra space: O(1).

### 10. Find common elements between two arrays

```java
static Set<Integer> commonElements(int[] a, int[] b) {
    Set<Integer> values = Arrays.stream(a).boxed()
            .collect(Collectors.toSet());

    return Arrays.stream(b)
// Lambda form first: value -> values.contains(value)
            .filter(values::contains)
            .boxed()
// Lambda form first: () -> new LinkedHashSet<>()
            .collect(Collectors.toCollection(LinkedHashSet::new));
}
```

Example: `[1, 2, 3, 4]` and `[3, 4, 5]` → `[3, 4]`.

This returns unique common values. If multiplicity matters, use frequency maps or a sorted two-pointer approach.

---

## 10.4 Pattern programming

Pattern questions are primarily loop and indexing exercises. Streams are not recommended here because nested loops make row and column relationships easier to understand.

For the following examples, `n` is the number of rows.

### 1. Star right triangle

For `n = 4`:

```text
*
**
***
****
```

```java
static void starTriangle(int n) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            System.out.print("*");
        }
        System.out.println();
    }
}
```

### 2. Inverted star triangle

```text
****
***
**
*
```

```java
static void invertedTriangle(int n) {
    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= i; j++) {
            System.out.print("*");
        }
        System.out.println();
    }
}
```

### 3. Pyramid

```text
   *
  ***
 *****
*******
```

```java
static void pyramid(int n) {
    for (int i = 1; i <= n; i++) {
        for (int space = 1; space <= n - i; space++) {
            System.out.print(" ");
        }
        for (int star = 1; star <= 2 * i - 1; star++) {
            System.out.print("*");
        }
        System.out.println();
    }
}
```

### 4. Diamond

```text
   *
  ***
 *****
*******
 *****
  ***
   *
```

```java
static void diamond(int n) {
    for (int i = 1; i <= n; i++) {
        printDiamondRow(n, i);
    }
    for (int i = n - 1; i >= 1; i--) {
        printDiamondRow(n, i);
    }
}

static void printDiamondRow(int n, int i) {
    for (int s = 1; s <= n - i; s++) System.out.print(" ");
    for (int j = 1; j <= 2 * i - 1; j++) System.out.print("*");
    System.out.println();
}
```

### 5. Number triangle

```text
1
12
123
1234
```

```java
static void numberTriangle(int n) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            System.out.print(j);
        }
        System.out.println();
    }
}
```

### 6. Floyd's triangle

```text
1
2 3
4 5 6
7 8 9 10
```

```java
static void floydTriangle(int n) {
    int value = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            System.out.print(value++ + " ");
        }
        System.out.println();
    }
}
```

### 7. Zero-one triangle

```text
1
01
101
0101
```

```java
static void zeroOneTriangle(int n) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            System.out.print((i + j) % 2 == 0 ? 1 : 0);
        }
        System.out.println();
    }
}
```

### Pattern problem-solving rule

- Outer loop `i` controls the row.
- Inner loops control spaces, stars, or values in that row.
- For a triangle, the number of printed items often depends on `i`.
- For a pyramid, leading spaces decrease while stars increase by two.
- For Floyd's triangle, keep one counter outside both loops.
- For alternating zero-one patterns, use row/column parity.

---

## 10.5 Generic methods: understand the syntax

A generic method declares its own type parameter before its return type.

```java
static <T> void printArray(T[] arr) {
    for (T value : arr) {
        System.out.println(value);
    }
}
```

- `<T>` declares a method-level type variable.
- `T[]` means the input is an array of that type.
- `void` is the return type.
- The compiler infers `T` from the argument.

Usage:

```java
printArray(new Integer[]{1, 2, 3});
printArray(new String[]{"Java", "Spring", "SQL"});
```

### Generic method returning a value

```java
static <T> T getFirst(List<T> values) {
    if (values == null || values.isEmpty()) {
        throw new IllegalArgumentException("List must not be empty");
    }
    return values.get(0);
}
```

### Generic method with a bounded type

```java
static <T extends Number> double sum(List<T> values) {
    return values.stream()
// Lambda form first: number -> number.doubleValue()
            .mapToDouble(Number::doubleValue)
            .sum();
}
```

`T extends Number` restricts `T` to `Number` or its subclasses, such as `Integer`, `Long`, and `Double`.

### Generic method with two type parameters

```java
static <K, V> void printMap(Map<K, V> map) {
    map.forEach((key, value) ->
            System.out.println(key + " = " + value));
}
```

`K` and `V` represent independent key and value types.

### Generic method with a wildcard

```java
static double total(List<? extends Number> values) {
    return values.stream()
// Lambda form first: number -> number.doubleValue()
            .mapToDouble(Number::doubleValue)
            .sum();
}
```

`? extends Number` allows a list of a specific Number subtype to be passed. A useful rule is PECS: Producer Extends, Consumer Super. Use `? extends T` when reading values as `T`; use `? super T` when adding `T` values to a destination.

---

## 10.6 Interview checklist

### Strings

- [ ] Reverse a string without using `StringBuilder.reverse()`.
- [ ] Reverse each word while preserving word order.
- [ ] Reverse word order while preserving each word.
- [ ] Check palindrome with and without ignoring punctuation.
- [ ] Check anagrams with character frequencies.
- [ ] Count character occurrences.
- [ ] Find duplicate characters.
- [ ] Find the first non-repeated character.
- [ ] Count vowels and reverse vowels only.

### Arrays

- [ ] Reverse an array in place.
- [ ] Sort ascending and descending.
- [ ] Find the second-largest distinct value.
- [ ] Find duplicate values and their frequencies.
- [ ] Find a missing number under stated assumptions.
- [ ] Rotate left and right.
- [ ] Merge two sorted arrays.
- [ ] Move zeros while preserving non-zero order.
- [ ] Find common elements, with and without duplicates.

### Patterns

- [ ] Star triangle and inverted triangle.
- [ ] Pyramid and diamond.
- [ ] Number triangle.
- [ ] Floyd's triangle.
- [ ] Zero-one triangle.

### Explain each solution in an interview

For every problem, be prepared to explain:

1. What is the brute-force approach?
2. What observation leads to the optimized approach?
3. Why did you choose a `Map`, `Set`, array, stream, or loop?
4. What is the time complexity?
5. What is the extra-space complexity?
6. What happens for empty input, duplicates, or boundary values?
7. Can the input be modified, or must the solution preserve it?

**Practice recommendation:** First solve each problem with loops and understand the algorithm. Then write a Java 8 Stream version where it improves clarity. This develops both problem-solving fundamentals and Stream API fluency.

---
