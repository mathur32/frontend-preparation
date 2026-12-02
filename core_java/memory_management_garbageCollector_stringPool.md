# Java Memory Management, Garbage Collection, and String Pool

## 1. Introduction

Java memory management is largely automatic. The JVM:

1. Loads application classes.
2. Allocates memory for methods and objects.
3. Tracks reachable objects.
4. Reclaims unreachable objects using garbage collection.
5. Coordinates thread stacks, heap generations, native memory, and class metadata.

```mermaid
flowchart TB
    A[Application] --> B[JVM Runtime]
    B --> C[Thread Stack Memory]
    B --> D[Heap Memory]
    B --> E[Metaspace / Native Memory]
    C --> F[Frames, primitives, object references]
    D --> G[Young Generation]
    D --> H[Old Generation]
    D --> I[String Pool]
    E --> J[Class metadata and runtime constants]
```

## 2. JVM Memory Areas

| Memory area | Shared by threads | Stores | Scope/lifetime |
|---|---:|---|---|
| Stack | No; one stack per thread | Primitive values, method frames, local variables, object references | Method invocation; removed by method completion |
| Heap | Yes | Objects, arrays, String Pool | Until unreachable and garbage-collected |
| Metaspace | Yes | Class metadata, method data, runtime class constants | JVM/class-loader lifetime |
| PC register | No | Address of the next JVM instruction | Thread lifetime |
| Native method stack | No | Native method information | Thread/native call lifetime |

### Stack memory

Each thread receives an independent stack. Each method invocation creates a stack frame. A frame normally contains:

- A primitive variable's value.
- A reference to an object in the heap.
- Return address and internal JVM data.
- Method arguments and local variables.

The stack is LIFO: the most recently invoked method is removed first.

```mermaid
flowchart TB
    subgraph MAIN[Stack - main thread]
        direction TB
        F3["Top: memoryManagementTest frame\npersonObj2 -> Heap Person\nstrLiteral2 -> String Pool"]
        F2["main frame\n i = 10\n personObj -> Heap Person\n strLiteral -> String Pool\n memObj -> Heap MemoryManagement"]
        F1["Previously returned frames are removed"]
        F3 --> F2 --> F1
    end
```

### Heap memory

The heap is shared by all application threads. It stores objects and arrays created with `new`, as well as interned/literal strings.

```mermaid
flowchart TB
    H[Heap] --> Y[Young Generation]
    H --> O[Old Generation - Tenured]
    H --> SP[String Pool]
    Y --> E[Eden]
    Y --> S0[Survivor 0]
    Y --> S1[Survivor 1]
```

The exact layout varies by collector and JVM options, but the conceptual model is:

- **Eden:** Newly allocated objects normally begin here.
- **Survivor S0/S1:** Alternating spaces used between young-generation collections.
- **Old generation:** Objects promoted after surviving repeated young-generation collections.
- **String Pool:** Cached/interned strings, historically inside a specialized heap area and represented conceptually as part of heap memory.
- **Metaspace:** Not part of Java heap object storage; it stores class metadata.

## 3. Stack versus Heap

| Stack | Heap |
|---|---|
| Private to a thread | Shared among threads |
| Fast allocation | Slower allocation than stack |
| Fixed size, controlled by JVM/thread settings | Dynamically sized within configured limits |
| Automatically reclaimed when methods return | Reclaimed by garbage collection |
| Stores primitive values and references | Stores objects and arrays |
| Stack overflow is possible | Heap/GC failures are possible |

Exceeding the stack limit throws `StackOverflowError`; usually it is caused by excessive or infinite recursion, not normal object allocation.

```java
public void recurseForever() {
    recurseForever();
}
```

## 4. Complete Memory Management Example

```java
public class Person {
    private final String name;

    public Person(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

public class MemoryManagement {
    public static void main(String[] args) {
        int i = 10;
        Person personObj = new Person("Aman");
        String strLiteral = "24";
        MemoryManagement memObj = new MemoryManagement();

        memObj.memoryManagementTest(personObj);
    }

    private void memoryManagementTest(Person personObj) {
        Person personObj2 = personObj;
        String strLiteral2 = "24";
        String strLiteral3 = new String("24");

        System.out.println(personObj == personObj2); // true
        System.out.println(strLiteral2 == strLiteral3); // false
    }
}
```

### Step-by-step mapping

1. JVM creates a stack frame for `main`.
2. `i = 10` stores `10` as a primitive in the `main` frame.
3. `new Person(...)` allocates a `Person` object in Eden; `personObj` stores its heap address/reference in the stack.
4. `"24"` is searched in the String Pool. If absent, it is inserted into the pool; `strLiteral` stores the reference.
5. `new MemoryManagement()` creates a heap object; `memObj` stores a reference.
6. `memoryManagementTest(personObj)` pushes a new stack frame on top of `main`.
7. `personObj2 = personObj` copies the reference. It does not copy the object.
8. `"24"` in `memoryManagementTest` reuses the existing pool reference.
9. `new String("24")` creates a separate object in the heap.
10. When `memoryManagementTest` returns, its frame and local references are removed.
11. When `main` returns, the `main` frame is removed.
12. Objects no longer reachable from a thread stack, static field, or another GC root become eligible for collection.

```mermaid
sequenceDiagram
    participant S as Thread Stack
    participant E as Eden / Heap
    participant P as String Pool
    participant GC as Garbage Collector

    S->>S: Push main frame
    S->>E: Allocate Person
    S->>P: Request "24"
    P-->>S: Return existing/new pool reference
    S->>S: Push memoryManagementTest frame
    S->>S: Copy Person reference
    S->>E: new String("24") allocates separate object
    S->>S: Pop memoryManagementTest frame
    S->>S: Pop main frame
    GC->>E: Find and reclaim unreachable objects
```

## 5. References and Reachability

Java provides reachability levels, mostly relevant for caches and memory-sensitive components.

### Strong references

```java
Person person = new Person("Aman");
```

The default reference is strong. The collector does not reclaim the object while a strong path from a GC root exists.

### Weak references

```java
WeakReference<Person> weakPerson =
        new WeakReference<>(new Person("Aman"));

Person person = weakPerson.get();
```

Weakly referenced objects are reclaimed when the GC determines they are not strongly reachable. `get()` may return `null`.

### Soft references

```java
SoftReference<byte[]> cache =
        new SoftReference<>(new byte[1024 * 1024]);
```

Soft references are intended for memory-sensitive caches. The collector should retain softly reachable objects while possible and clear them under memory pressure.

### Phantom references

```java
ReferenceQueue<Person> queue = new ReferenceQueue<>();
PhantomReference<Person> reference =
        new PhantomReference<>(new Person("Aman"), queue);
```

Phantom references indicate final reachability and cannot retrieve the object (`get()` is always `null`). They are mainly used for pre-mortem cleanup planning with a `ReferenceQueue`.

| Reference | Reclaimed normally | Typical use |
|---|---|---|
| Strong | Never while reachable | Normal application objects |
| Soft | Before OutOfMemory conditions when pressure is high | Memory-sensitive cache |
| Weak | On GC cycle | Weak cache, metadata/observer maps |
| Phantom | After finalization/phantom reachability | Post-mortem/resource cleanup coordination |

## 6. String literals and the String Pool

The String Pool caches canonical string values for reuse. It is conceptually inside heap memory.

```mermaid
flowchart LR
    L1["String a = \"24\""]
    L2["String b = \"24\""]
    N["String c = new String(\"24\")"]
    I["String d = new String(\"24\").intern()"]
    P[String Pool: \"24\"]
    H[General Heap: String object c]

    L1 --> P
    L2 --> P
    N --> H
    I --> P
```

```java
String s1 = "24";                 // literal
String s2 = "24";                 // reuses s1's pool object
String s3 = new String("24");     // separately allocated String
String s4 = s3.intern();          // pool canonical reference

System.out.println(s1 == s2);     // true
System.out.println(s1 == s3);     // false
System.out.println(s1 == s4);     // true
System.out.println(s1.equals(s3));// true
```

Use `==` for object identity and `equals()` for string content.

Interned strings are useful when many references share the same immutable value, but excessive or dynamic interning can increase heap pressure. Prefer normal literals and standard collections first; call `intern()` only after measuring.

## 7. Heap generations

```mermaid
flowchart LR
    A[New Object] --> E[Eden]
    E -->|Minor GC: survives| S0[Survivor S0]
    S0 -->|Subsequent GC: survives| S1[Survivor S1]
    S1 -->|Age threshold reached| O[Old/Tenured Generation]
    O -->|Major/Full GC| C[Reclaimed unreachable objects]
```

### Minor GC

A minor GC collects young-generation spaces. It is usually frequent and designed to reclaim short-lived objects quickly.

### Major GC

A major GC commonly means collection of the old generation or a collector-specific heap region. The term is not standardized across collectors.

### Full GC

A full GC is an expensive collection involving substantially the whole heap and possibly Metaspace. It can be triggered by memory pressure, explicit `System.gc()`, metadata growth, or collector heuristics.

### Object promotion

An object is promoted to the old generation after surviving enough minor-GC cycles. The actual threshold depends on JVM ergonomics and collector configuration.

## 8. Garbage Collection

### Mark and Sweep

```mermaid
flowchart LR
    R[GC Roots] -->|trace| M[Mark reachable objects]
    M --> U[Identify unreachable objects]
    U --> S[Sweep unreachable objects]
    S --> C[Compact remaining objects if collector requires it]
```

1. **Mark:** Begin at GC roots such as thread stack references and static fields. Traverse references and mark reachable objects.
2. **Sweep:** Reclaim memory occupied by unmarked objects.
3. **Compact:** Move surviving objects together to reduce fragmentation and preserve contiguous free regions.

### Stop-the-world pause

Most GCs perform one or more periods where application threads cannot execute. Modern collectors reduce and distribute pauses, but collection is not completely free.

## 9. Garbage collectors

| Collector | Strength | Trade-off | Typical context |
|---|---|---|---|
| Serial GC | Simple, low memory/CPU overhead | Long pauses in a one-thread collector | Small applications or constrained environments |
| Parallel GC | High throughput using multiple GC threads | May have significant stop-the-world pauses | Batch and throughput-oriented workloads |
| CMS | Concurrent marking/sweep to reduce pauses | Deprecated/removed; fragmentation and CPU complexity | Historical systems |
| G1 GC | Region-based, balanced throughput and predictable pauses | Pause targets are goals, not guarantees | General server default on modern Java |
| ZGC/Shenandoah | Very low pause targets, concurrent work | Additional CPU/memory tuning considerations | Large heaps and latency-sensitive systems |

Enable specific collectors only after workload testing.

```powershell
java -XX:+UseG1GC -Xms2g -Xmx2g -Xlog:gc*:file=gc.log:time,uptime -jar app.jar
```

Example G1 tuning:

```powershell
java -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -Xms4g -Xmx4g -jar app.jar
```

These settings do not guarantee `200 ms` pauses. Heap size, allocation rate, object graph shape, CPU, I/O, and workload matter more than a single flag.

## 10. Memory error types

### `StackOverflowError`

- Caused by deep or infinite method calls.
- Each call adds a stack frame.
- Example: recursion without a correct termination condition.
- Fix: validate a base case, rewrite iterative logic, or reduce call depth.

### `OutOfMemoryError: Java heap space`

- Heap cannot satisfy an allocation.
- Common causes: large live sets, caches, memory leaks, excessive collection, too-small heap.
- Fix: heap dump, leak analysis, object-retention tracing, and GC-log analysis.

### `OutOfMemoryError: Metaspace`

- Too much class metadata for the configured/available native memory.
- Often associated with repeated/redeploying class loaders or generated classes.
- Fix: inspect class-loader leaks and redeployment behavior.

### `OutOfMemoryError: unable to create native thread`

- JVM process or OS cannot create another thread.
- Fix: thread-pool sizing, OS limits, container limits, and native memory usage.

## 11. GC roots

An object is reachable if a tracing GC can reach it from:

- An active stack frame.
- A class static field.
- JNI references.
- JVM internal references.
- Active threads.
- Synchronization monitors, as determined by the JVM.

```mermaid
flowchart TB
    ROOT[GC Roots] --> S[Thread stack reference]
    ROOT --> ST[Static field]
    S --> A[Heap Object A]
    ST --> B[Heap Object B]
    A --> C[Heap Object C]
    D[Unreferenced Object D]
    GC[Garbage Collector] -. not reachable .-> D
    GC -->|trace| C
```

## 12. Production troubleshooting

```powershell
# Capture GC activity
java -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar app.jar

# Export a heap dump on OutOfMemoryError
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=heap.hprof -jar app.jar

# Print detailed JVM memory
jcmd <pid> VM.flags
jcmd <pid> GC.heap_info
jmap -heap <pid>
jstack <pid>
```

Modern JDKs generally use `jcmd` for operational inspection.

### What to inspect

1. Heap occupancy before and after GC.
2. Minor versus major/full GC frequency.
3. GC pause duration and allocation rate.
4. Object types retained in the heap.
5. Dominator paths and GC roots.
6. Thread and class-loader counts.
7. Container memory versus JVM heap settings.
8. Native memory and Metaspace.

Avoid writing `System.gc()` in application code unless a framework or benchmark requires special behavior.

## 13. Interview Questions and Answers

### 3–5 years experience

**Q1. Where are local variables, primitives, and object references stored?**

They are stored in thread stack frames. A primitive contains its value directly, while an object reference points to the object in heap memory.

**Q2. What is the difference between stack and heap?**

The stack is thread-private and method-scoped; the heap is shared and stores objects. Stack frames are popped automatically, while heap objects are reclaimed by GC.

**Q3. Why does `new String("24")` differ from `"24"`?**

The literal is resolved through the String Pool, while `new String("24")` forces allocation of a separate heap object. `intern()` can obtain the canonical pool reference.

**Q4. What is the difference between `==` and `equals()`?**

`==` compares references for objects. `equals()` compares logical content when the class implements it.

**Q5. What is a Minor GC?**

It is a collection focused on the young generation. Short-lived objects in Eden and survivor spaces are identified and reclaimed.

**Q6. What is a StackOverflowError?**

It occurs when the stack space is exhausted, commonly because of infinite or excessively deep recursion.

**Q7. What happens to an object's memory after its method returns?**

The stack frame and references are removed immediately. Heap objects remain until the GC detects that no strong path reaches them.

**Q8. What is a GC root?**

A GC root is a reference that tracing starts from, such as an active stack local or static field.

**Q9. What is the purpose of survivor spaces?**

Survivor spaces let the young-generation collector copy surviving objects and track repeated survival, so stable objects can later be promoted.

**Q10. Is the String Pool a separate memory outside the heap?**

It is conceptually part of heap memory. Internals depend on the JVM implementation and JDK generation.

### 6–10 years experience

**Q11. Explain Mark and Sweep.**

The GC starts from roots, marks reachable objects, sweeps unreachable objects, and optionally compacts memory. Mark identifies live data; sweep releases dead data.

**Q12. When is an object promoted to the old generation?**

After surviving a configured number of young-generation collections or meeting collector-specific promotion rules. The threshold is adjustable through JVM internals.

**Q13. What are weak and soft references?**

Weak references do not prevent collection during GC. Soft references are cleared only under memory pressure. Both are useful for caches and must handle `get()` returning `null`.

**Q14. How would you diagnose a heap leak?**

Capture heap dumps and GC data, identify objects that grow between analyses, use dominator and incoming-reference views, and trace retention back to a GC root.

**Q15. Why can a heap be near a configured maximum yet have no `OutOfMemoryError`?**

Heap usage varies. Live objects may fit, GC may reclaim garbage, and metadata/native memory is separate. `-Xmx` limits heap object storage, not the complete JVM process.

**Q16. What is stop-the-world?**

A GC phase pauses application threads so the collector can safely update or trace object graphs. Different collectors distribute or minimize pause phases differently.

**Q17. G1 or Parallel GC: how do you choose?**

Start with workload requirements. G1 is usually suitable for general low-latency services; Parallel GC favors throughput. Confirm by benchmark and GC-log measurements.

**Q18. What is fragmentation?**

It means free memory is divided into unusable/non-contiguous regions. Compacting collectors reduce fragmentation while copying collectors move live objects to compact regions.

**Q19. Is calling `System.gc()` recommended?**

No, generally not. It requests collection and can introduce pauses. It may also be ignored or transformed depending on JVM configuration.

**Q20. How does an object become unreachable?**

No active reference chain from a GC root reaches it. Cyclic references alone do not keep objects reachable.

### 11–15 years experience

**Q21. How would you design a safe cache under GC pressure?**

Prefer bounded caches, size-based eviction, weak or soft references where appropriate, and explicit metrics. Weak keys/values and soft references alone do not guarantee predictable retention or bounded heap.

**Q22. How do you distinguish leak from churn?**

Compare several heap snapshots at stable workload points. Leaks show retained live objects growing after collection. Churn shows high allocation and GC activity but bounded live size after collection.

**Q23. How do you handle `Metaspace` growth?**

Determine the class-loader that owns the metadata, compare class counts, inspect leaks from redeployment, plugin loading, or dynamic proxies, and raise limits only after finding the retention source.

**Q24. Can garbage collectors reclaim `SoftReference` objects immediately?**

No, typically not based on weak reachability alone. The JVM considers recent usage and memory pressure. Semantics should be treated as policy, not a cache guarantee.

**Q25. How do you reason about container memory?**

Configure `-Xmx` below the container limit, account for Metaspace, threads, JIT code cache, direct buffers, native libraries, and off-heap allocations. Use runtime/container memory limits together.

**Q26. Why can GC logs show high CPU but low heap usage?**

Possible causes include excessive allocation, concurrent GC CPU competition, metadata/native pressure, or collector heuristics. Correlate allocation rate, live set, CPU, and pause metrics.

**Q27. How do you choose GC pause targets?**

Set a measurable latency and throughput objective, run production-like load, observe 95/99th percentile pauses, then tune heap size and collector separately. A small heap may increase GCs; a large heap may increase collection cost.

**Q28. What is a complete GC debugging workflow?**

1. Reproduce and collect GC logs and heap/container metrics.
2. Capture thread dumps for peak lock or thread issues.
3. Capture one or more heap dumps.
4. Identify live-set growth and dominators.
5. Follow retention to roots.
6. Verify fix with sustained-load tests.
7. Monitor heap and GC regressions in production.

**Q29. Why can `equals()` and `hashCode()` affect memory behavior?**

They control collection/eviction structure only indirectly: incorrect contracts cause maps and sets to retain or fail to find values correctly. A hash map may appear to leak because keys are retained in a collection, not because GC is defective.

**Q30. What is the architectural value of immutability in string handling?**

Strings cannot be modified after creation, so JVMs and pools can safely share instances. This reduces defensive copying and enables canonical references, but still requires correct identity versus content handling.

## 14. Best practices

- Avoid holding unnecessary strong references.
- Clear large fields or collections when no longer needed.
- Use bounded caches and explicit eviction.
- Close resources and unregister listeners.
- Keep object graphs shallow when practical.
- Use `equals()` for value comparison.
- Use `intern()` sparingly.
- Tune JVM heap and collector after profiling.
- Separate heap limits from container memory limits.
- Test under sustained load and poor-GC-pressure scenarios.

## 15. Quick revision

| Topic | Key point |
|---|---|
| Stack | Thread-private, LIFO, primitives/references |
| Heap | Shared, objects/arrays, GC-managed |
| Eden | New object allocation area |
| Survivor | Tracks young objects between GCs |
| Old/Tenured | Long-lived objects |
| Metaspace | Class metadata, outside object heap |
| String literal | Pool lookup/reuse |
| `new String()` | Separate heap object |
| Strong | Never intentionally breaks reachability |
| Weak | Cleared during GC |
| Soft | Cleared under memory pressure |
| Phantom | Cleanup coordination |
| Minor GC | Young generation |
| Major/Full GC | Collector-specific old/full heap collection |