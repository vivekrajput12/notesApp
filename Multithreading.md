class MyTask implements Runnable {
    public void run() {
        System.out.println("Running task");
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t = new Thread(new MyTask());
        t.start();
    }
}


## 🧵 2. `Thread` class (less preferred)

### ✅ What it is

- A **class representing a thread**
- You override its `run()` method

### 🔹 Syntax

class MyThread extends Thread {
    public void run() {
        System.out.println("Running thread");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t = new MyThread();
        t.start();
    }
}

### ⚠️ Key points

- You are **tying task + thread together**
- Cannot extend any other class (limitation)



[[Join Thread]]
[[Demon and User Thread]]
[[Thread Priority]]
[[Thread syncronization]]