# Java Collections Framework: DSA and Interview Guide

This guide covers the Java Collections Framework (JCF) from everyday usage to implementation trade-offs and senior-level interview topics. Examples use modern Java syntax and APIs available in Java 8 or later unless noted. Exact implementation details can vary by JDK version; the API contract is more stable than internals.

## 1. What the Collections Framework provides

The JCF is a set of interfaces, implementations, and algorithms for representing and processing groups of objects.

- **Interfaces** describe behavior (`List`, `Set`, `Queue`, `Map`).
- **Implementations** provide storage and performance characteristics (`ArrayList`, `HashSet`, `TreeMap`).
- **Algorithms/utilities** provide operations such as sorting, searching, shuffling, and immutable wrappers (`Collections`, `Arrays`).
- Collections hold **objects**, not Java primitives. Use wrapper types such as `Integer`; autoboxing converts between `int` and `Integer`.

Choose a collection based on its required semantics—ordering, uniqueness, key lookup, concurrency—and then consider its complexity and memory cost.

## 2. Type hierarchy

`Map` belongs to the framework but is **not** a subtype of `Collection`: a map associates keys with values, while a collection holds elements.

```mermaid
flowchart TD
    I[Iterable&lt;E&gt;] --> C[Collection&lt;E&gt;]
    C --> L[List&lt;E&gt;]
    C --> S[Set&lt;E&gt;]
    C --> Q[Queue&lt;E&gt;]
    L --> AL[ArrayList]
    L --> LL[LinkedList]
    L --> V[Vector]
    S --> HS[HashSet]
    S --> LHS[LinkedHashSet]
    S --> NS[SortedSet / NavigableSet]
    NS --> TS[TreeSet]
    Q --> PQ[PriorityQueue]
    Q --> D[Deque&lt;E&gt;]
    D --> AD[ArrayDeque]
    D --> LL2[LinkedList]
    M[Map&lt;K,V&gt;] --> HM[HashMap]
    M --> LHM[LinkedHashMap]
    M --> SM[SortedMap / NavigableMap]
    SM --> TM[TreeMap]
    M --> CHM[ConcurrentHashMap]
```

### Interfaces at a glance

| Type | Main contract | Duplicates | Ordering |
|---|---|---:|---|
| `Iterable<E>` | Can produce an iterator | N/A | Defined by implementation |
| `Collection<E>` | General group of elements | Usually allowed | Defined by subtype |
| `List<E>` | Indexed sequence | Allowed | Positional order |
| `Set<E>` | Unique elements | Not allowed by equality/ordering rule | Defined by implementation |
| `Queue<E>` | Usually processes elements in head/tail order | Usually allowed | FIFO or priority-dependent |
| `Deque<E>` | Queue operations at both ends | Allowed | End operations |
| `Map<K,V>` | Key-value associations | Keys unique; values may repeat | Defined by implementation |

`SortedSet`/`NavigableSet` and `SortedMap`/`NavigableMap` add ordering and range/navigation operations to `Set` and `Map`.

### `Iterable` and `Iterator`

`Iterable<E>` is in `java.lang`; it supports enhanced `for` loops through `iterator()`. `Iterator<E>` is in `java.util` and traverses a collection.

Important `Iterator` methods:

| Method | Meaning |
|---|---|
| `boolean hasNext()` | Whether another element is available |
| `E next()` | Return the next element; throws `NoSuchElementException` if exhausted |
| `void remove()` | Remove the last returned element if supported; call at most once after each `next()` |
| `void forEachRemaining(Consumer<? super E> action)` | Process remaining elements |

```java
List<String> names = new ArrayList<>(List.of("Ada", "Linus"));
for (String name : names) {
    System.out.println(name); // compiler uses an Iterator
}

for (Iterator<String> it = names.iterator(); it.hasNext();) {
    if (it.next().isBlank()) {
        it.remove(); // safe iterator-based removal when supported
    }
}
```

Do not structurally modify most collections directly while iterating. Many iterators are **fail-fast** and may throw `ConcurrentModificationException`; this is a best-effort bug detector, not a synchronization mechanism or a correctness guarantee.

## 3. Core API method reference

This section lists the commonly relevant public methods declared by the core interfaces, including inherited/default methods. Unsupported operations may throw `UnsupportedOperationException` for a particular implementation. Implementations may also reject `null`, so check their contracts.

### `Collection<E>` (inherited by `List`, `Set`, and `Queue`)

- `int size()`, `boolean isEmpty()`
- `boolean contains(Object o)`, `boolean containsAll(Collection<?> c)`
- `Iterator<E> iterator()`, `Object[] toArray()`, `<T> T[] toArray(T[] a)`
- `<T> T[] toArray(IntFunction<T[]> generator)` (Java 11+)
- `boolean add(E e)`, `boolean addAll(Collection<? extends E> c)`
- `boolean remove(Object o)`, `boolean removeAll(Collection<?> c)`, `boolean retainAll(Collection<?> c)`, `void clear()`
- `boolean equals(Object o)`, `int hashCode()`
- `boolean removeIf(Predicate<? super E> filter)`
- `Spliterator<E> spliterator()`
- `Stream<E> stream()`, `Stream<E> parallelStream()`
- `void forEach(Consumer<? super E> action)`

The `add`/`remove` boolean result reports whether the collection changed. A set's `add` returns `false` when an equal element already exists.

### `List<E>`

List-specific methods (in addition to `Collection`):

- `E get(int index)`, `E set(int index, E element)`
- `void add(int index, E element)`, `boolean addAll(int index, Collection<? extends E> c)`
- `E remove(int index)`, `int indexOf(Object o)`, `int lastIndexOf(Object o)`
- `ListIterator<E> listIterator()`, `ListIterator<E> listIterator(int index)`
- `List<E> subList(int fromIndex, int toIndex)` — a backed view, not an independent copy
- `void replaceAll(UnaryOperator<E> operator)`, `void sort(Comparator<? super E> c)`
- `static <E> List<E> of(...)` — unmodifiable list (Java 9+); rejects `null`
- `static <E> List<E> copyOf(Collection<? extends E> c)` — unmodifiable snapshot (Java 10+); rejects `null`

`ListIterator<E>` supports bidirectional and indexed traversal:

- `hasNext()`, `next()`, `nextIndex()`
- `hasPrevious()`, `previous()`, `previousIndex()`
- `remove()`, `set(E e)`, `add(E e)` (subject to iterator state and implementation support)

### `Set<E>`

`Set` declares no additional element-access methods beyond `Collection`. Its defining rule is that it contains no two elements considered equal by its equality semantics. A `TreeSet` instead uses its comparator/natural ordering to determine equivalence; consequently, its comparison should be consistent with `equals` when the `Set` contract is to be preserved.

Factory/copy methods: `Set.of(...)` (Java 9+) returns an unmodifiable set and rejects nulls and duplicates; `Set.copyOf(collection)` (Java 10+) returns an unmodifiable set and rejects nulls.

### `Queue<E>` and `Deque<E>`

`Queue<E>`:

| Throws on failure | Returns a special value on failure | Operation |
|---|---|---|
| `add(e)` | `offer(e)` | Insert |
| `remove()` | `poll()` | Remove and return head |
| `element()` | `peek()` | Inspect head |

Use `offer`, `poll`, and `peek` when a failure/empty result should be represented with `false`/`null`; use throwing forms when failure is exceptional. A queue may prohibit `null`, which allows `null` to indicate an empty result.

`Deque<E>` extends `Queue<E>` and provides:

- Insert: `addFirst(e)`, `addLast(e)`, `offerFirst(e)`, `offerLast(e)`
- Remove: `removeFirst()`, `removeLast()`, `pollFirst()`, `pollLast()`
- Inspect: `getFirst()`, `getLast()`, `peekFirst()`, `peekLast()`
- Occurrence removal: `removeFirstOccurrence(o)`, `removeLastOccurrence(o)`
- Stack aliases: `push(e)` (front insert), `pop()` (front remove)
- Inherited queue aliases: `add(e)`, `offer(e)`, `remove()`, `poll()`, `element()`, `peek()`

### `Map<K,V>`

Core methods:

- Basic access/update: `size()`, `isEmpty()`, `containsKey(Object key)`, `containsValue(Object value)`, `get(Object key)`, `put(K key, V value)`, `remove(Object key)`, `putAll(Map<? extends K, ? extends V> m)`, `clear()`
- Views: `keySet()`, `values()`, `entrySet()` — backed by the map; modifications may reflect both ways, subject to supported operations
- Equality/iteration: `equals(Object o)`, `hashCode()`, `forEach(BiConsumer<? super K, ? super V> action)`
- Java 8 default methods:
  - `getOrDefault(key, defaultValue)`
  - `putIfAbsent(key, value)`
  - `remove(key, value)`, `replace(key, value)`, `replace(key, oldValue, newValue)`
  - `replaceAll(BiFunction<? super K, ? super V, ? extends V> function)`
  - `computeIfAbsent(key, mappingFunction)`, `computeIfPresent(key, remappingFunction)`, `compute(key, remappingFunction)`
  - `merge(key, value, remappingFunction)`
- Factories/copies: `Map.of(...)`, `Map.ofEntries(...)`, `Map.entry(k, v)` (Java 9+); `Map.copyOf(map)` (Java 10+). These produce unmodifiable results and reject `null` keys/values.

`get(key) == null` is ambiguous if the map permits null values. Use `containsKey(key)` when the distinction between absent and mapped-to-null matters.

### `SortedSet` / `NavigableSet`

`SortedSet` adds `comparator()`, `first()`, `last()`, `headSet(toElement)`, `tailSet(fromElement)`, and `subSet(fromElement, toElement)`.

`NavigableSet` adds inclusive/exclusive navigation and reverse views:

- `lower(e)`, `floor(e)`, `ceiling(e)`, `higher(e)`
- `pollFirst()`, `pollLast()`
- `descendingSet()`, `descendingIterator()`
- `headSet(to, inclusive)`, `tailSet(from, inclusive)`, `subSet(from, fromInclusive, to, toInclusive)`

Range and descending results are typically backed views.

### `SortedMap` / `NavigableMap`

`SortedMap` adds `comparator()`, `firstKey()`, `lastKey()`, `headMap(toKey)`, `tailMap(fromKey)`, and `subMap(fromKey, toKey)`.

`NavigableMap` adds:

- `lowerEntry(key)`, `floorEntry(key)`, `ceilingEntry(key)`, `higherEntry(key)`
- `lowerKey(key)`, `floorKey(key)`, `ceilingKey(key)`, `higherKey(key)`
- `firstEntry()`, `lastEntry()`, `pollFirstEntry()`, `pollLastEntry()`
- `descendingMap()`, `navigableKeySet()`, `descendingKeySet()`
- Inclusive range overloads: `subMap(from, fromInclusive, to, toInclusive)`, `headMap(to, inclusive)`, `tailMap(from, inclusive)`

## 4. Lists

A `List` is a sequence: it preserves positional order, allows duplicates, and usually permits `null` if the concrete implementation supports it.

### `ArrayList`

Resizable array, usually the default list choice.

- `get`/`set` by index: **O(1)**
- Append: **amortized O(1)**; occasional resize/copy is O(n)
- Insert/remove at an arbitrary index: **O(n)** due to shifting
- Search by value: **O(n)**
- Compact memory and strong cache locality compared with a node-based list
- Not synchronized; concurrent structural modification requires external coordination or a suitable concurrent design

```java
List<Integer> scores = new ArrayList<>();
scores.add(90);
scores.add(75);
scores.add(1, 82);            // insert at index 1
int first = scores.get(0);    // 90
scores.remove(Integer.valueOf(75)); // remove by value, not index
scores.sort(Comparator.naturalOrder());
```

Use `new ArrayList<>(expectedSize)` when a useful capacity estimate is available. `ensureCapacity(n)` and `trimToSize()` are implementation-specific `ArrayList` methods, not part of `List`.

### `LinkedList`

Doubly linked list; implements both `List` and `Deque`.

- Add/remove at either end: **O(1)**
- Add/remove by index: **O(n)** to find the node (then O(1) relinking)
- `get(index)`/search: **O(n)**
- More per-element memory and poorer cache locality than `ArrayList`

An insertion is only constant time when the node/iterator position is already known. `linkedList.add(i, x)` must traverse to index `i`, so it is not generally O(1).

### `Vector` and `Stack`

`Vector` is a legacy synchronized resizable array. Its individual methods are synchronized, but a sequence of operations is not automatically atomic. Prefer `ArrayList` for ordinary single-threaded use; choose a concurrency-aware design for shared concurrent access.

`Stack<E>` extends `Vector` and is also legacy. Prefer `Deque<E>` (commonly `ArrayDeque`) for LIFO behavior.

| Need | Prefer |
|---|---|
| General resizable sequence | `ArrayList` |
| Frequent end operations as a queue/deque | `ArrayDeque` |
| LIFO stack | `ArrayDeque` |
| Thread-safe list with snapshot iteration | `CopyOnWriteArrayList` when writes are rare |
| Synchronized list wrapper | `Collections.synchronizedList(...)`, with synchronized iteration |

## 5. Queues, deques, and priority queues

### `ArrayDeque`

Resizable circular-array deque. It is usually the preferred general-purpose queue/stack implementation when `null` elements are not required.

- Add/remove/peek at either end: **amortized O(1)**
- Search or remove an arbitrary value: **O(n)**
- Prohibits `null`
- Not thread-safe

```java
Deque<String> tasks = new ArrayDeque<>();
tasks.offerLast("compile");
tasks.offerLast("test");
String next = tasks.pollFirst(); // "compile", FIFO queue

Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
stack.push(20);
int top = stack.pop();           // 20, LIFO stack
```

### `PriorityQueue`

Binary heap implementation of `Queue`. The head is the least element according to natural ordering or the supplied comparator; this is **not** a fully sorted collection, and iteration order is unspecified.

- `offer`/`add`, `poll`, `peek`: **O(log n)** for insertion/removal, **O(1)** for peek
- `remove(Object)` and `contains(Object)`: **O(n)**
- `addAll` is generally O(n) or O(n log n) depending on input and implementation path; do not assume sorted iteration
- Not thread-safe; use `PriorityBlockingQueue` for a concurrent priority queue

```java
Queue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(8);
minHeap.offer(2);
minHeap.offer(5);
int smallest = minHeap.poll(); // 2

Queue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
maxHeap.addAll(List.of(8, 2, 5));
int largest = maxHeap.poll(); // 8
```

For custom values, comparator ordering must be consistent and must not depend on mutable fields changed while the element is in the heap.

## 6. Sets

### `HashSet`

Backed by a hash table (implemented using a `HashMap` in standard JDKs).

- `add`, `remove`, `contains`: **O(1) average/expected**, **O(n) worst case** under heavy collisions (with modern implementation details and comparable keys, collision bins can be treeified)
- No iteration-order guarantee
- Typically allows one `null`
- Requires stable, consistent `equals` and `hashCode` behavior for elements

```java
Set<String> seen = new HashSet<>();
seen.add("apple");
boolean newValue = seen.add("apple"); // false
boolean exists = seen.contains("apple");
```

If two objects are equal according to `equals`, they must return the same `hashCode`. Do not mutate fields used by `equals`/`hashCode` while an object is stored in a hash-based collection; lookup/removal can fail afterward.

### `LinkedHashSet`

Hash table plus linked ordering structure. It preserves insertion order while offering expected constant-time basic operations, at a modest memory/performance cost. Re-adding an existing element does not create another element or move it to the end.

### `TreeSet`

Balanced search tree implementation of `NavigableSet`, normally a red-black tree.

- `add`, `remove`, `contains`: **O(log n)**
- Iteration is sorted by natural order or comparator
- Supports range views and nearest-element queries
- Natural ordering requires mutually comparable, non-null values; comparator/null behavior depends on the comparator

```java
NavigableSet<Integer> ordered = new TreeSet<>(List.of(10, 4, 7, 12));
int atMostEight = ordered.floor(8);   // 7
int nextAfterEight = ordered.higher(8); // 10
Set<Integer> range = ordered.subSet(4, true, 10, false); // backed view: 4, 7
```

If `compare(a, b) == 0`, a `TreeSet` treats the values as the same set element even if `a.equals(b)` is false. Comparators should normally be consistent with `equals`.

## 7. Maps

### `HashMap`

General-purpose hash table for key-to-value lookup.

- `get`, `put`, `remove`, `containsKey`: **O(1) average/expected**, **O(n) worst case** in pathological collision conditions
- No iteration-order guarantee
- Allows one `null` key and multiple `null` values
- Not thread-safe
- Resizing and collision handling are implementation details, not ordering guarantees

```java
Map<String, Integer> counts = new HashMap<>();
counts.put("pear", 2);
counts.merge("pear", 1, Integer::sum); // 3
counts.putIfAbsent("plum", 1);
int pears = counts.getOrDefault("pear", 0);

for (Map.Entry<String, Integer> entry : counts.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
```

Use `entrySet()` to traverse keys and values together; repeated `get(key)` after iterating `keySet()` adds lookups.

### `LinkedHashMap`

`HashMap` with predictable encounter order: insertion order by default, or access order when constructed with `accessOrder = true`. Access-order maps are useful as a building block for LRU policies, but a production cache also needs clear capacity, concurrency, expiration, and loading semantics.

### `TreeMap`

Red-black tree implementation of `NavigableMap`.

- `get`, `put`, `remove`, `containsKey`: **O(log n)**
- Keys are maintained in natural/comparator order
- Supports range views, nearest-key queries, and ordered traversal
- Ordering equivalence (`compare(a,b) == 0`) determines whether a key is already present

```java
NavigableMap<Integer, String> events = new TreeMap<>();
events.put(30, "deploy");
events.put(10, "build");
events.put(20, "test");
Map.Entry<Integer, String> prior = events.floorEntry(25); // 20 -> "test"
```

### Concurrent maps and alternatives

- `ConcurrentHashMap<K,V>` supports concurrent retrieval and updates. It disallows `null` keys and values. Its iterators are weakly consistent rather than fail-fast snapshots.
- `ConcurrentSkipListMap` and `ConcurrentSkipListSet` provide concurrent sorted maps/sets, generally with O(log n) operations.
- `Collections.synchronizedMap(...)` wraps a map with synchronized individual operations; callers must synchronize on the returned map while iterating its views.
- A `ConcurrentHashMap` operation such as `putIfAbsent` is atomic for that operation. For compound invariants, use suitable atomic map methods or external synchronization; two individually thread-safe calls do not automatically form one transaction.

## 8. Complexity comparison

Typical asymptotic costs; actual runtime depends on data size, allocation, cache locality, comparator/hash cost, and JDK implementation.

| Structure | Lookup/search | Add | Remove | Order |
|---|---:|---:|---:|---|
| `ArrayList` by index | O(1) | Append amortized O(1); middle O(n) | End O(1); middle O(n) | Index/insertion order |
| `LinkedList` | O(n) | Ends O(1); indexed O(n) | Ends O(1); indexed O(n) | Insertion order |
| `ArrayDeque` | O(n) search | Ends amortized O(1) | Ends amortized O(1) | Deque order |
| `PriorityQueue` | Head O(1); contains O(n) | O(log n) | Head O(log n); arbitrary O(n) | Priority at head only |
| `HashSet` / `HashMap` | O(1) average; O(n) worst | O(1) average | O(1) average | Unspecified |
| `LinkedHashSet` / `LinkedHashMap` | O(1) average | O(1) average | O(1) average | Insertion/access order |
| `TreeSet` / `TreeMap` | O(log n) | O(log n) | O(log n) | Sorted |

The table gives common cases, not a substitute for checking each API contract. Hash-table operations depend on a good distribution and correct equality/hash implementations. Resizing can make an individual insertion O(n), even when amortized append/insert cost is constant.

## 9. Sorting, searching, and utility methods

### `Collections`

`Collections` is a utility class for collection algorithms and wrappers. Common static methods:

- Sorting/searching: `sort(list)`, `sort(list, comparator)`, `binarySearch(list, key)`, `binarySearch(list, key, comparator)`
- Rearranging: `reverse(list)`, `shuffle(list)`, `rotate(list, distance)`, `swap(list, i, j)`
- Value operations: `min(collection)`, `max(collection)`, `frequency(collection, value)`, `disjoint(c1, c2)`, `fill(list, value)`, `copy(dest, src)`, `replaceAll(list, oldValue, newValue)`
- Views/wrappers: `unmodifiableList/Set/Map(...)`, `synchronizedList/Set/Map(...)`, `checkedList/Set/Map(...)`, `singleton(...)`, `emptyList/Set/Map()`, `nCopies(n, value)`

`Collections.sort(list)` sorts in place. `binarySearch` requires the list already be sorted using the same ordering; otherwise the result is not meaningful. If not found, it returns a negative insertion-point encoding.

```java
List<Integer> values = new ArrayList<>(List.of(7, 2, 9, 2));
Collections.sort(values);                    // [2, 2, 7, 9]
int index = Collections.binarySearch(values, 7);
Collections.reverse(values);
```

The unmodifiable wrappers are **read-only views**, not necessarily immutable snapshots: changes through another reference to the backing collection may still be visible. Use `List.copyOf`, `Set.copyOf`, or `Map.copyOf` (Java 10+) when an unmodifiable snapshot is intended.

### `Arrays`

Common methods:

- Sort: `Arrays.sort(array)`, comparator overload for object arrays, `Arrays.parallelSort(...)`
- Search: `Arrays.binarySearch(array, key)` (array must already be sorted consistently)
- Compare/hash: `equals`, `deepEquals`, `hashCode`, `deepHashCode`
- Formatting: `toString`, `deepToString`
- Fill/copy: `fill`, `copyOf`, `copyOfRange`
- Views/streams: `asList`, `stream`

`Arrays.asList(array)` returns a **fixed-size list backed by the array**. `set` is supported and updates the array, but adding/removing elements is not supported. For a mutable, resizable copy:

```java
String[] array = {"a", "b"};
List<String> fixed = Arrays.asList(array);
fixed.set(0, "x"); // array[0] is now "x"

List<String> mutable = new ArrayList<>(Arrays.asList(array));
mutable.add("c");
```

Be aware that `Arrays.asList(1, 2, 3)` with primitive `int[]` does not produce a `List<Integer>`; it produces a one-element list containing the array. Use `Integer[]` or stream/boxing conversion when needed.

### Sorting custom objects and comparators

Prefer comparator composition over subtraction, which can overflow for integer fields:

```java
record Employee(String name, int level, long id) {}

List<Employee> team = new ArrayList<>();
team.sort(Comparator.comparingInt(Employee::level)
        .thenComparing(Employee::name)
        .thenComparingLong(Employee::id));

Comparator<Employee> byLevelDescending =
        Comparator.comparingInt(Employee::level).reversed();
```

A comparator should be transitive, antisymmetric in sign, and consistent in its results. Do not change comparison-relevant state while elements are stored in a `TreeSet`, `TreeMap`, or `PriorityQueue`.

## 10. Correct equality and hashing

For hash-based collections, `hashCode` selects a bucket and `equals` identifies an equal key/element within candidate entries. The required contract is:

1. If `a.equals(b)` is true, `a.hashCode() == b.hashCode()` must also be true.
2. Equal objects must remain equal while used as collection keys/elements.
3. Unequal objects may share a hash code; collisions are allowed.

```java
record Point(int x, int y) {} // record supplies value-based equals/hashCode

Set<Point> points = new HashSet<>();
points.add(new Point(1, 2));
boolean contains = points.contains(new Point(1, 2)); // true
```

When implementing a value class manually, override `equals` and `hashCode` together, include the same logical fields, and preserve the `equals` contract (`reflexive`, `symmetric`, `transitive`, consistent, and false for `null`).

## 11. Mutability, views, and safe iteration

- `subList`, `keySet`, `values`, `entrySet`, `descendingSet`, and range-map results are generally **backed views**. Mutating a view can mutate its backing structure. Structural changes to the backing collection outside the view may invalidate it.
- `List.of`, `Set.of`, `Map.of`, and `copyOf` results are unmodifiable; their mutation methods throw `UnsupportedOperationException`.
- `Arrays.asList` is fixed-size but element-replaceable.
- `Collections.unmodifiableList(source)` is a read-only wrapper over `source`, not a defensive copy.
- Use an iterator's `remove()` or `removeIf` rather than removing directly from a collection in an enhanced `for` loop.
- Fail-fast behavior is best effort. It does not make a collection thread-safe.

```java
List<String> names = new ArrayList<>(List.of("A", "", "B"));
names.removeIf(String::isEmpty);
```

## 12. Choosing a collection: practical guide

| Requirement | Usual starting choice |
|---|---|
| Ordered, index access, many reads | `ArrayList` |
| Unique values, no order requirement | `HashSet` |
| Unique values in insertion order | `LinkedHashSet` |
| Unique values in sorted order or range queries | `TreeSet` |
| Key lookup, no order requirement | `HashMap` |
| Key lookup in insertion/access order | `LinkedHashMap` |
| Sorted keys/range queries | `TreeMap` |
| FIFO queue or stack | `ArrayDeque` |
| Repeated minimum/maximum extraction | `PriorityQueue` |
| Concurrent key/value access | `ConcurrentHashMap` |
| Concurrent sorted keys | `ConcurrentSkipListMap` |
| Many reads, rare list writes, snapshot iteration | `CopyOnWriteArrayList` |

Do not pick `LinkedList` solely because an algorithm says “frequent insertion”: if each insertion first requires an index traversal, the total can still be O(n) per insertion. For graph adjacency lists, `ArrayList` is usually a good default; for a BFS queue, `ArrayDeque` is usually a good default.

## 13. Common interview questions and answers (3–15 years)

### 3–5 years: fundamentals and coding choices

**Q1. What is the difference between `Collection` and `Collections`?**  
`Collection` is a root interface for groups of elements. `Collections` is a utility class with static algorithms and wrappers such as sorting, shuffling, synchronization, and unmodifiable views.

**Q2. Why is `Map` not a subtype of `Collection`?**  
A `Collection` represents individual elements. A `Map` represents key-value associations and has separate key, value, and entry views. Those views are collections, but the map itself is not.

**Q3. When would you use `ArrayList` vs `LinkedList`?**  
Use `ArrayList` for general-purpose lists, indexed reads, iteration, and append-heavy workloads. `LinkedList` can be useful for end-based deque operations, but `ArrayDeque` is often more memory-efficient. Indexed access on `LinkedList` is O(n).

**Q4. How do you use a collection as a stack or queue?**  
Use `Deque<E> d = new ArrayDeque<>()`. For a stack use `push`, `pop`, `peek`; for FIFO use `offerLast` and `pollFirst` (or queue aliases).

**Q5. How does a `HashSet` detect duplicates?**  
It uses hash codes to locate candidate buckets, then equality checks to find an existing equal element. Correct `equals`/`hashCode` implementations are essential.

**Q6. What is the difference between `==` and `equals` in a `HashMap` lookup?**  
`==` checks reference identity. `HashMap` first uses hash codes and then equality (`equals`, with identity as a fast path) to determine a matching key.

**Q7. What does `Arrays.asList` return?**  
A fixed-size, array-backed list. `set` works and updates the array; `add` and `remove` do not. Wrap it in `new ArrayList<>(...)` for a resizable copy.

**Q8. Can you iterate a `PriorityQueue` in priority order?**  
Not by its iterator; iteration order is unspecified. Repeatedly `poll()` to retrieve priority order, preferably from a copy if the original queue must be preserved.

### 5–8 years: internals, contracts, and performance

**Q9. Explain how `HashMap` works at a high level.**  
It computes a spread hash from the key's `hashCode`, maps that to a table bin, and checks keys in the bin using hash and equality. Collisions share a bin. The table resizes as its capacity/threshold policy requires; modern JDKs can treeify sufficiently collision-heavy bins under applicable conditions. Exact thresholds and mechanics are implementation details and should be stated with the JDK version if material.

**Q10. Why must `equals` and `hashCode` be overridden together?**  
If equal keys can have different hashes, a lookup may search a different bucket and fail. Unequal keys may share hashes; `equals` resolves those collisions.

**Q11. What happens if a key is mutated after insertion into a `HashMap`?**  
If fields used by `hashCode`/`equals` change, the entry remains in the bucket selected by its old hash while later lookup uses the new hash. The mapping may become effectively unreachable until removed by another means. Prefer immutable keys.

**Q12. What is fail-fast iteration? Is it thread safety?**  
Many standard iterators track structural changes and may throw `ConcurrentModificationException` when they detect unexpected modification. Detection is best effort; it is not synchronization, does not guarantee detection, and provides no thread-safety.

**Q13. What is the difference between `Comparable` and `Comparator`?**  
`Comparable<T>` defines a type's natural order via `compareTo`. `Comparator<T>` supplies an external or alternative ordering, supports composition, and can avoid modifying the domain type.

**Q14. Why can a `TreeSet` lose an object that `equals` considers different?**  
The tree uses its comparator (or natural ordering) to determine uniqueness. If comparison returns zero, the set considers the element already present, even if `equals` says the objects differ. Keep ordering consistent with equality where possible.

**Q15. What is the difference between `poll()` and `remove()` on a queue?**  
Both remove and return the head. `poll()` returns `null` if empty; `remove()` throws `NoSuchElementException`. Similarly, `peek()` returns `null` on empty while `element()` throws.

**Q16. Is `Collections.unmodifiableList(list)` immutable?**  
It prevents mutation through that wrapper, but it is a live view. A caller retaining and mutating the backing list can change what the wrapper shows. Copy first for an independent snapshot.

### 8–12 years: concurrency, API design, and system trade-offs

**Q17. `HashMap` vs `ConcurrentHashMap`?**  
`HashMap` has no concurrent access guarantees. `ConcurrentHashMap` is designed for concurrent retrieval and updates with per-operation concurrency guarantees, disallows null keys/values, and has weakly consistent iteration. Compound invariants still need atomic compound methods or coordination.

**Q18. Why is synchronizing every `Vector` method insufficient for an atomic workflow?**  
Each method call is individually synchronized, but another thread may interleave between calls. For example, “check then add” must be guarded as one critical section or expressed through a suitable atomic operation.

**Q19. When is `CopyOnWriteArrayList` appropriate?**  
When reads and iteration greatly outnumber writes and snapshot-style iteration is useful. Every write copies the backing array, so it is generally unsuitable for write-heavy or very large lists.

**Q20. What are weakly consistent iterators?**  
They can traverse concurrently updated data without generally throwing `ConcurrentModificationException`, but may or may not reflect updates made after iteration begins. They are not a transactional snapshot.

**Q21. How would you implement an LRU cache with standard collections?**  
For a simple single-threaded bounded cache, use an access-order `LinkedHashMap` and override `removeEldestEntry` to enforce capacity. For production use, evaluate concurrency, expiration, metrics, loading, eviction policy, and a dedicated cache library rather than assuming this basic pattern is sufficient.

**Q22. What is the difference between unmodifiable and immutable?**  
Unmodifiable means a particular API surface rejects mutation. Immutable means the observable state cannot change. An unmodifiable wrapper over a mutable backing object is not an immutable snapshot.

**Q23. How do `computeIfAbsent` and `putIfAbsent` differ?**  
`putIfAbsent` provides a value if the key is absent (or mapped to null where supported). `computeIfAbsent` invokes a mapping function to produce a value only when needed and does not install a null result. In concurrent maps, use the map's documented atomicity guarantees; mapping functions should be short and should not recursively modify the same mapping.

**Q24. What considerations matter when choosing a collection for a public API?**  
Specify ordering, mutability, null policy, uniqueness/equality semantics, iteration guarantees, concurrency expectations, and whether returned data is a live view or snapshot. Prefer interface types in signatures and avoid exposing mutable internals.

### 12–15 years: design, correctness, and operational depth

**Q25. How would you diagnose unexpectedly slow hash-based lookups?**  
Check key `hashCode`/`equals` cost and correctness, hash distribution/collisions, resizing/allocation, key mutation, collection size and load, contention or synchronization, and profiling evidence. Validate under representative data; do not assume average O(1) means constant wall-clock time.

**Q26. How do comparator consistency and domain invariants affect sorted collections?**  
A comparator defines both order and effective key uniqueness for tree-based maps/sets. If it is inconsistent with `equals`, a sorted set/map can behave differently from hash-based collections and violate caller expectations. Document the order, test transitivity/edge cases, and avoid mutable comparison fields.

**Q27. How do you reason about a compound operation on a concurrent collection?**  
Identify the invariant and its linearization point. Prefer a single atomic method (`putIfAbsent`, `compute`, `merge`, or an atomic reference update) when its semantics fit. If an invariant spans multiple keys or structures, use an explicit lock/transactional design; per-method thread safety is not enough.

**Q28. When are collection views a design advantage, and when are they dangerous?**  
Views such as `subList` or `map.keySet()` avoid copying and can provide efficient live ranges. They also couple lifetime, mutation, and iteration behavior to the backing collection. Use a copy when ownership must be independent or when crossing API/thread boundaries.

**Q29. How would you choose between a heap and a sorted set for top-k or scheduling?**  
A heap provides efficient access to the next priority item and is usually preferable for repeated min/max extraction; arbitrary membership/removal is slower. A tree provides ordered traversal, range queries, and log-time navigation/removal but has higher per-operation and memory overhead. Define tie-breaking and duplicate behavior first.

**Q30. What should a collection-focused code review examine?**  
Complexity at actual call sites (including traversal to an insertion position), ordering/null/mutability assumptions, equality and comparator contracts, iterator invalidation, concurrency and compound atomicity, capacity/allocation, duplicate semantics, and tests for boundary cases and scale.

## 14. DSA patterns using collections

### Frequency counting

```java
Map<Integer, Integer> frequency = new HashMap<>();
for (int value : values) {
    frequency.merge(value, 1, Integer::sum);
}
```

### BFS queue

```java
Deque<Integer> queue = new ArrayDeque<>();
Set<Integer> visited = new HashSet<>();
queue.offerLast(start);
visited.add(start);
while (!queue.isEmpty()) {
    int node = queue.pollFirst();
    for (int neighbor : graph.getOrDefault(node, List.of())) {
        if (visited.add(neighbor)) {
            queue.offerLast(neighbor);
        }
    }
}
```

### Top-k using a bounded min-heap

```java
PriorityQueue<Integer> smallestFirst = new PriorityQueue<>();
for (int value : values) {
    smallestFirst.offer(value);
    if (smallestFirst.size() > k) {
        smallestFirst.poll();
    }
}
```

With the natural-order min-heap above, the retained elements are the largest `k`; its head is the smallest among those retained. Complexity is O(n log k), with O(k) extra space.

### Deduplicate while preserving encounter order

```java
List<Integer> uniqueInOrder =
        new ArrayList<>(new LinkedHashSet<>(values));
```

## 15. Interview checklist

Before selecting or explaining a collection, state:

1. Are duplicates allowed?
2. Is encounter order, sorted order, or no order acceptable?
3. Which operations dominate, and at what scale?
4. Are nulls supported/needed?
5. Are keys/elements immutable with correct equality/hash or comparison?
6. Is the collection shared between threads? Are compound operations atomic?
7. Is the result mutable, a live view, or a snapshot?
8. Does iteration order matter to correctness or tests?

## 16. Quick corrections to common oversimplifications

- `HashSet`/`HashMap` are not guaranteed O(1) for every operation; that is the typical expected case under suitable hashing.
- A `LinkedList` does not make arbitrary indexed insertion O(1); finding the position costs O(n).
- A `PriorityQueue` does not iterate in sorted order.
- `Vector` synchronizes individual methods but is not a universal solution for concurrent compound workflows.
- `Arrays.asList` is fixed-size, not a normal resizable `ArrayList`.
- Fail-fast iteration is not thread safety.
- `Collections.unmodifiableX` is a wrapper, not necessarily a snapshot.
- `Map` is part of the Collections Framework but does not extend `Collection`.