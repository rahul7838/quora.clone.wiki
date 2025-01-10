## What are the ways to make the code thread safe

I'll explain the different ways to achieve thread safety in Java:

1. **Synchronized Keyword**
```java
// Method level
public synchronized void method() {
    // thread-safe code
}

// Block level
public void method() {
    synchronized(this) {
        // thread-safe code
    }
}
```

2. **Volatile Keyword**
```java
public class Counter {
    private volatile long count = 0;
    
    public void increment() {
        count++; // Atomic read and write
    }
}
```

3. **Atomic Classes**
```java
import java.util.concurrent.atomic.AtomicInteger;

public class Counter {
    private AtomicInteger count = new AtomicInteger(0);
    
    public void increment() {
        count.incrementAndGet(); // Thread-safe increment
    }
    
    public void decrement() {
        count.decrementAndGet();
    }
}
```

4. **Lock Interface Implementations**
```java
import java.util.concurrent.locks.ReentrantLock;

public class Counter {
    private final ReentrantLock lock = new ReentrantLock();
    private int count = 0;
    
    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }
}
```

5. **ReadWriteLock** (for scenarios with multiple readers, few writers)
```java
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class Cache {
    private ReadWriteLock lock = new ReentrantReadWriteLock();
    private Map<String, String> data = new HashMap<>();
    
    public String read(String key) {
        lock.readLock().lock();
        try {
            return data.get(key);
        } finally {
            lock.readLock().unlock();
        }
    }
    
    public void write(String key, String value) {
        lock.writeLock().lock();
        try {
            data.put(key, value);
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

6. **Thread-Safe Collections**
```java
// Synchronized Collections
List<String> synchronizedList = Collections.synchronizedList(new ArrayList<>());
Map<String, String> synchronizedMap = Collections.synchronizedMap(new HashMap<>());

// Concurrent Collections
ConcurrentHashMap<String, String> concurrentMap = new ConcurrentHashMap<>();
CopyOnWriteArrayList<String> copyOnWriteList = new CopyOnWriteArrayList<>();
```

7. **Immutable Objects**
```java
public final class ImmutablePerson {
    private final String name;
    private final int age;
    
    public ImmutablePerson(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public String getName() { return name; }
    public int getAge() { return age; }
}
```

8. **ThreadLocal** (for thread-confined state)
```java
public class ThreadSafeFormatter {
    private static final ThreadLocal<SimpleDateFormat> dateFormatter = 
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
        
    public String format(Date date) {
        return dateFormatter.get().format(date);
    }
}
```

Key considerations when choosing a thread-safety mechanism:

1. **Performance Requirements**
   - Synchronized blocks can impact performance
   - Atomic operations are generally faster than locks
   - ReadWriteLock is better when reads outnumber writes

2. **Granularity Needed**
   - Method-level vs block-level synchronization
   - Object-level vs class-level thread safety

3. **Complexity vs Maintainability**
   - Immutable objects are easiest to maintain
   - Lock-based solutions require careful management
   - Thread-safe collections provide built-in safety

4. **Scalability**
   - ConcurrentHashMap scales better than synchronized HashMap
   - ReadWriteLock better for multiple readers
   - Immutable objects scale perfectly



