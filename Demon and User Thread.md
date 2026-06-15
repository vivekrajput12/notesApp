# 🔹 User Thread (Normal Thread)

## 👉 What it is

- A **regular thread** that performs main application tasks
- JVM **waits for all user threads** to finish before exiting

## 👉 Examples

- Main thread
- Worker threads doing business logic

## 👉 Key point

> JVM will NOT exit until all user threads are done

---

# 🔹 Daemon Thread

## 👉 What it is

- A **background service thread**
- Supports user threads (not critical work)

## 👉 Examples

- Garbage Collector (GC)
- Background cleanup tasks

## 👉 Key point

> JVM exits **as soon as all user threads finish**, even if daemon threads are still running

Thread t = new Thread(() -> {
    while (true) {
        System.out.println("Running...");
    }
});

t.setDaemon(true); // make it daemon
t.start();

| Feature  | User Thread | Daemon Thread      |
| -------- | ----------- | ------------------ |
| Purpose  | Main work   | Background support |
| JVM Exit | Waits       | Doesn’t wait       |
| Priority | Important   | Low importance     |
| Example  | App logic   | GC, monitoring     |


# Important Behavior

👉 Scenario:

public static void main(String[] args) {
    Thread t = new Thread(() -> {
        while (true) {
            System.out.println("Daemon running...");
        }
    });
    
    t.setDaemon(true);
    t.start();

    System.out.println("Main ends");
}
✔ Output:

```
Main ends
```

👉 Daemon thread may stop **immediately** after main ends

