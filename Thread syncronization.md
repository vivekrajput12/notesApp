# What is Synchronization?

Synchronization is a mechanism in Java used to control access to shared resources in a multithreaded environment.

Purpose:

- Prevent race conditions
- Ensure thread safety
- Maintain data consistency

---

# Race Condition

Occurs when multiple threads modify shared data simultaneously.

Example:
class Counter {
    int count = 0;

    void increment() {
        count++;
    }
}

roblem:

```
count++
```

is NOT atomic.

Internally:

```
1. Read value2. Increment3. Write value
```

Two threads can interfere and produce wrong result.

---

# Synchronization Solves

## 1. Mutual Exclusion

Only one thread enters critical section at a time.

## 2. Memory Visibility

Changes made by one thread become visible to others.

---

# Every Object Has a Lock

Every Java object contains an internal monitor lock.

Example:
Object obj = new Object();

Can be used as lock:

```
synchronized(obj) {}
```

# Golden Rule

Synchronization is NOT about methods.

Synchronization is ALWAYS about:

```
LOCK OBJECTS
```

---

# Types of Synchronization

---

# 1. Synchronized Method

class Counter {

    int count = 0;

    synchronized void increment() {
        count++;
    }
}

Equivalent to:
void increment() {

    synchronized(this) {
        count++;
    }

}

Lock used:
this

# 2. Synchronized Block
class Counter {

    int count = 0;

    void increment() {

        synchronized(this) {
            count++;
        }

    }
}


Used for:

- Smaller critical section
- Better performance
- More control

# Why Better Than Synchronized Method?

Method synchronization locks entire method.

Block synchronization locks only required code.

Example:
void increment() {

    System.out.println("Outside lock");

    synchronized(this) {
        count++;
    }

    System.out.println("Outside lock");
}

Only critical section locked.

---

# 3. Static Synchronization

class Counter {

    static int count = 0;

    static synchronized void increment() {
        count++;
    }
}

Lock used:
```
Counter.class
```

Equivalent to:

```
synchronized(Counter.class) {    count++;}
```

# Difference Between Normal and Static Synchronization

## Non-static Synchronization

```
Counter c1 = new Counter();Counter c2 = new Counter();
```

Each object has separate lock.

```
c1 -> lock1c2 -> lock2
```

Threads can run simultaneously on different objects.

---

## Static Synchronization

Uses one class-level lock : Counter.class

Only one thread can execute static synchronized method at a time.

---

# 4. Custom Lock Object
class Counter {

    private final Object lock = new Object();

    int count = 0;

    void increment() {

        synchronized(lock) {
            count++;
        }

    }
}

# Why Use Custom Lock?

Avoid locking entire object using:

```
synchronized(this)
```

Better:

- safer
- cleaner
- professional practice

---

# Understanding This Line

```
private final Object lock = new Object();
```

---

# `Object`

Every object can act as lock.

---

# `new Object()`

Creates lock object in heap memory.

---

# `lock`

Variable name.

---

# `private`

Outside code cannot access lock.

Prevents:

```
synchronized(counter.lock) {}
```

---

# `final`

Reference can never point to another object.

---

# Why final is Important?

Without final:

```
lock = new Object();
```

Possible.

Then threads may synchronize on different objects.

Synchronization breaks.

---

# With final

```
private final Object lock = new Object();
```

Lock object remains permanent.

All threads synchronize on SAME object.

---

# Thread States During Synchronization

When thread tries entering synchronized block:

## If lock free:

- enters critical section

## If lock occupied:

- goes to BLOCKED state

Waits until lock released.

---

# Reentrant Synchronization

Java locks are reentrant.

Same thread can acquire same lock multiple times.

Example:

```
synchronized void methodA() {    methodB();}synchronized void methodB() {}
```

Allowed because same thread owns lock.

---

# Deadlock

Occurs when threads wait forever for each other’s locks.

Example:

```
Thread1 -> lockA -> waiting lockBThread2 -> lockB -> waiting lockA
```

Both blocked forever.

---

# Synchronization vs Volatile

| Feature          | synchronized | volatile |
| ---------------- | ------------ | -------- |
| Mutual Exclusion | ✅            | ❌        |
| Visibility       | ✅            | ✅        |
| Atomicity        | ✅            | ❌        |

# Volatile Example

```
volatile boolean running = true;
```

Ensures visibility only.

NOT safe for:

```
count++
```

---

# Advanced Alternatives


# 1. ReentrantLock

```
ReentrantLock lock = new ReentrantLock();
```

Features:

- tryLock()
- fairness
- interruptible locking

---

# 2. Atomic Classes

```
AtomicInteger count = new AtomicInteger();
```

Thread-safe without explicit synchronization.

# 3. Concurrent Collections

Example:

```
ConcurrentHashMap
```

Used in modern backend systems.

---

# Best Practices

✅ Keep synchronized blocks small  
✅ Prefer custom private locks  
✅ Use final lock objects  
✅ Avoid locking on `this` publicly  
✅ Use try-finally with explicit locks