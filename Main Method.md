When you run a Java program, the JVM is not randomly looking for some method.

It has a **fixed contract**:

> “Find a method named `main` with exactly this signature, then start execution from there.”

That’s why we write:

```
public static void main(String[] args)
```

Now let’s break this down deeply — including JVM internals and _why every keyword exists_.

---

# First: What actually happens when you run Java?

Suppose you do:

```
java MyProgram
```

The JVM roughly does this internally:

1. Loads `MyProgram.class`
2. Verifies bytecode
3. Creates Class object in memory
4. Searches for:

```
public static void main(String[] args)
```

using reflection-like internal lookup.

Internally JVM expects something like:

```
method name: mainmodifier: publicmodifier: staticreturn type: voidparameter: String[]
```

If not found:

```
Error: Main method not found
```

because JVM has no entry point.

---

# Why specifically `main`?

Because Java designers defined it as the program entry point.

Like in C:

```
int main()
```

Java chose:

```
public static void main(String[] args)
```

The JVM launcher literally searches for a method named `"main"`.

Not:

```
start()run()execute()
```

unless YOU manually call them from `main`.

---

# Why `public`?

Because JVM is outside your class.

Imagine:
class Test {
    static void main(String[] args) {}
}
This is package-private.

The JVM launcher may not have access.

So Java requires:

```
public
```

meaning:

> “Accessible from anywhere.”

Without public:

```
Error: Main method is not public
```

---

# Why `static`?

This is VERY important internally.

---

## If main was NOT static

Suppose:

```
public void main(String[] args)
```

To call this method, JVM would need:

```
Test obj = new Test();obj.main(args);
```

But wait...

To create object:

```
new Test()
```

constructor may require:

- parameters
- initialization
- dependencies

The JVM cannot assume how to create your object.

So Java designers made main `static`.

---

# What does static actually mean internally?

Static methods belong to the CLASS itself, not objects.

Meaning JVM can call:

```
Test.main(args);
```

without object creation.

Internally class metadata is loaded into Method Area.

Static methods are associated with class metadata.

No heap object required.

---

# Internal Memory View

When class loads:
public class Test {
    static void main(String[] args)
}


JVM creates:

---

## Method Area (Class Metadata)

Contains:

- class info
- constant pool
- bytecode
- static methods
- static variables

So JVM can directly invoke:

```
Test.main()
```

without heap object.

---

# Why `void`?

Because JVM does not expect any value back.

Unlike C:

```
int main()
```

Java launcher does not use return value from main.

So:

```
void
```

means:

> “Program starts here; no value returned.”

---

# Why `String[] args`?

When you run:

```
java Test hello world
```

JVM passes command-line arguments.

Internally:
args[0] = "hello"
args[1] = "world"

# Why array specifically?

Because there can be multiple command-line arguments.

Example:

```
java Test a b c d
```

Need storage for many values.

So:

```
String[]
```

---

# Why String?

Everything from terminal comes as text initially.

Even:

```
java Test 10
```

actually becomes:

```
args[0] = "10"
```

You manually convert:

```
int x = Integer.parseInt(args[0]);
```

---

# Can we change `args` name?

YES.

This works:

```
public static void main(String[] vivek)
```

because JVM checks:

- parameter TYPE
- not parameter NAME

---

# Can we use varargs?

YES.

```
public static void main(String... args)
```

because internally varargs becomes array.

---

# Can we overload main?

YES.

```
public class Test {    public static void main(String[] args) {        main(10);    }    public static void main(int x) {        System.out.println(x);    }}
```

JVM ONLY starts with:

```
main(String[] args)
```

---

# How JVM actually calls main internally

Very simplified internal flow:
load class
↓
find method:
main([Ljava/lang/String;)V
↓
invoke method

# This weird thing:

```
([Ljava/lang/String;)V
```

is JVM bytecode descriptor.

Meaning:

|Symbol|Meaning|
|---|---|
|`[`|array|
|`Ljava/lang/String;`|String object|
|`V`|void|

So JVM literally searches for:

```
main([Ljava/lang/String;)V
```

inside class bytecode.

---

# Bytecode Level

Your code:

```
public static void main(String[] args)
```

becomes bytecode metadata.

JVM constant pool contains entries like:

```
main([Ljava/lang/String;)V
```

The launcher checks this signature exactly.

---

# Why JVM designers chose this design

Because it guarantees:

- fixed entry point
- simple startup
- no object creation required
- predictable execution
- command-line support

---

# Real Internal Sequence

When you run:

```
java Test
```

rough flow:
OS starts JVM process
↓
JVM bootstrap starts
↓
ClassLoader loads Test.class
↓
Bytecode verifier checks safety
↓
JVM searches for:
public static void main(String[])
↓
Creates main thread
↓
Invokes main()
↓
Program execution starts
