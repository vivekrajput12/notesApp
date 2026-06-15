# 1. Platform Threads

Traditional Java threads.
Thread t = new Thread(() -> {
    task();
});
t.start();
## Mapping

```
1 Java Thread = 1 OS Thread
```

Each Java thread directly uses an operating system thread.

---

# Characteristics of Platform Threads

- Heavyweight
- Expensive to create
- High memory usage
- Managed by OS scheduler
- Context switching is costly
- Limited scalability

---

# Why They Become Expensive

Each OS thread requires:

- stack memory
- kernel resources
- scheduling overhead

So creating thousands/millions becomes difficult.

---

# Blocking Problem

Example:

```
String data = databaseCall();
```

During:

- DB calls
- API calls
- file reading
- network I/O

the OS thread waits/sleeps.

---

# Important Concept

While waiting:

- CPU is NOT executing instructions
- but OS thread is still occupied

So resources are wasted.

---

# Example Timeline (Platform Thread)
Thread:
send DB request
↓
WAITING (2 sec)
↓
receive response
↓
continue execution

During waiting:

- thread cannot do useful work
- OS thread remains blocked

---

# Scalability Problem

If 10,000 requests arrive:
10,000 requests
    →
10,000 OS threads waiting
This causes:

- high memory consumption
- excessive context switching
- performance degradation

---

# Traditional Solution Before Virtual Threads

Use thread pools:
```
ExecutorService pool =    Executors.newFixedThreadPool(100);
```

Purpose:

- limit OS thread count

But introduces:

- queue management
- thread tuning complexity

---

# 2. Virtual Threads (Java 21+)

Introduced by Oracle under Project Loom.

Lightweight JVM-managed threads.

Thread.startVirtualThread(() -> {
    task();
});
or

```
ExecutorService executor =    Executors.newVirtualThreadPerTaskExecutor();
```

# Main Idea

Many Virtual Threads
        ↓
Few OS Threads


JVM schedules virtual threads onto small number of OS threads.

---

# Key Difference

## Platform Thread

```
Java Thread ↔ OS Thread
```

Dedicated mapping.

---

## Virtual Thread
JVM schedules virtual threads onto small number of OS threads.

Key Difference
Platform Thread
Java Thread ↔ OS Thread

Dedicated mapping.

Virtual Thread

Many Virtual Threads
        ↓

 What Happens During Blocking

Suppose virtual thread performs:

```
databaseCall();
```

JVM detects blocking operation.

Then:

1. Virtual thread is paused (parked)
2. Detached from OS thread
3. OS thread becomes free
4. OS thread executes another virtual thread

---

# Mounting / Unmounting

## Mounting

```
Virtual Thread attached to OS Thread
```

Running state.

---

## Unmounting

```
Virtual Thread detached while waiting
```

OS thread released.

---

# Visualization

## Platform Threads

```
OS Thread 1 → waiting DBOS Thread 2 → waiting APIOS Thread 3 → waiting file
```

All blocked.

---

## Virtual Threads
shared across
few OS Threads


# What Happens During Blocking

Suppose virtual thread performs:

```
databaseCall();
```

JVM detects blocking operation.

Then:

1. Virtual thread is paused (parked)
2. Detached from OS thread
3. OS thread becomes free
4. OS thread executes another virtual thread

---

# Mounting / Unmounting

## Mounting

```
Virtual Thread attached to OS Thread
```

Running state.

---

## Unmounting

```
Virtual Thread detached while waiting
```

OS thread released.

---

# Visualization

## Platform Threads

```
OS Thread 1 → waiting DBOS Thread 2 → waiting APIOS Thread 3 → waiting file
```

All blocked.

---

## Virtual Threads

Virtual Thread A → paused
Virtual Thread B → paused
Virtual Thread C → paused

OS Thread 1 → doing useful work
OS Thread 2 → doing useful work

|Feature|Platform Thread|Virtual Thread|
|---|---|---|
|Creation Cost|High|Very Low|
|Memory Usage|Large|Small|
|Max Count|Thousands|Millions|
|Managed By|OS|JVM|
|Blocking Calls|Expensive|Cheap|
|Scalability|Limited|Massive|
