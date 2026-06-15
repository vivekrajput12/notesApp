## 🔹 `join()` — What it does

- `join()` is used to **wait for a thread to finish execution**.
- It makes the **current thread pause** until the target thread completes.

---

## 🔹 Why we use it

- To ensure **execution order**
- To avoid **race conditions in sequence-dependent tasks**
- Useful when one thread’s result is needed before continuing

---

## 🔹 Syntax

thread.join();              // wait indefinitely
thread.join(ms);           // wait for given milliseconds
thread.join(ms, ns);       // wait with nanoseconds precision

Thread t1 = new Thread(() -> {
    System.out.println("Task running...");
});

t1.start();
t1.join();  // main thread waits here

System.out.println("Task completed");

Task running...
Task completed