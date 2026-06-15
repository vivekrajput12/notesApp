
# 🔹 What is Thread Priority?

👉 Thread priority is a **hint to the scheduler** about how important a thread is.

- Higher priority → **more chance** to get CPU
- Lower priority → **less chance**

⚠️ Important:

> It is **NOT guaranteed**—depends on OS & JVM



# 🔹 Priority Range

```
Thread.MIN_PRIORITY = 1Thread.NORM_PRIORITY = 5  // defaultThread.MAX_PRIORITY = 10
```

👉 Every thread has a priority between **1 to 10**

---

# 🔹 How to Set Priority

Thread t = new Thread(() -> {
    System.out.println("Running...");
});

t.setPriority(Thread.MAX_PRIORITY);
t.start();
---

# 🔹 How to Get Priority

```
int p = t.getPriority();
System.out.println(p);

```

---

# 🔹 Default Behavior

- New threads inherit priority from **parent thread**
- Main thread usually has priority **5**

---

# 🔹 Example

Thread t1 = new Thread(() -> System.out.println("Low"));
Thread t2 = new Thread(() -> System.out.println("High"));

t1.setPriority(Thread.MIN_PRIORITY);
t2.setPriority(Thread.MAX_PRIORITY);

t1.start();
t2.start();
👉 Output order is **NOT guaranteed**  
(but `t2` may run earlier)

---

# 🔹 Key Points (Very Important)

- Priority is just a **hint**, not strict scheduling
- OS scheduler has final control
- On some systems → **no noticeable effect**

---

# 🔹 Interview Insight

👉 If asked:  
**“Does MAX_PRIORITY always execute first?”**

Say:

> “No, thread priority is not guaranteed. It depends on OS scheduling.”