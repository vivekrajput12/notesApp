## Why does HashMap use?

```
index = (n - 1) & hash;
```

instead of

```
index = hash % n;
```

### Reason

- `&` (Bitwise AND) is much cheaper than division (`%`).
- HashMap wants the fastest possible bucket lookup.
- To make this work correctly, capacity (`n`) must be a power of 2.

---

# How Bitwise AND Works

Suppose:
```
n = 16;
```

Then:

```
n - 1 = 15;
```

Binary:

16 = 10000
15 = 01111

Now:

```
hash = 19;
```

Binary:

```
19 = 10011
15 = 01111
```

Apply AND:

```
10011
01111
-----
00011
```

Result:

```
3
```

Which is same as:

```
19 % 16 = 3
```

---

# Why Capacity Must Be Power Of 2

## Good Case

n = 16
n - 1 = 15

Binary:

```
1111
```

All lower bits are set.

Possible outputs:

```
0 to 15
```

Every bucket can be reached.

---

## Bad Case
n = 10
n - 1 = 9
Binary:

```
1001
```

Now:

```
hash & 1001
```

Possible outputs:
0
1
8
9

Only 4 buckets are used.

Buckets:
2
3
4
5
6
7

can never be reached.

This causes:

- Poor distribution
- More collisions
- Reduced performance

---

# Mathematical Property

For powers of 2:

16 = 2^4
32 = 2^5
64 = 2^6

16 - 1 = 15 = 1111
32 - 1 = 31 = 11111
64 - 1 = 63 = 111111

Pattern:

```
2^k - 1 = k consecutive 1s
```

Therefore:

```
hash & (n - 1)
```

extracts the lower k bits perfectly.

All buckets become reachable.

---

# Why Is '&' Faster Than '%'

### AND Operation

```
hash & 15
```

CPU simply compares bits.

Example:

```
10011
01111
-----
00011
```

Very cheap.

Usually 1 CPU instruction.

---

### Modulo Operation

```
hash % 16
```

Requires division.

Division is one of the slowest arithmetic operations in a CPU.

More CPU cycles are needed.

---

# Why Not Just Use %

HashMap designers wanted:

- Faster bucket calculation
- Predictable performance
- Simpler resizing
- Uniform distribution

So they chose:

```
(hash & (n - 1))
```

and made capacity always:
16
32
64
128
256
...

# Hash Mixing

If HashMap uses lower bits only:

```
hash & (n - 1)
```

what if lower bits are poor?

Java solves this using:

```
h ^ (h >>> 16)
```

before bucket calculation.

Example:

static final int hash(Object key) {
    int h;
    return (key == null)
        ? 0
        : (h = key.hashCode()) ^ (h >>> 16);
}

Purpose:

- Mix high bits into low bits
- Better distribution
- Fewer collisions

## 4. Collision Handling

Two keys can produce same bucket.

```
map.put("Vivek",100);map.put("Rahul",200);
```

Both may map to bucket 5.

Before Java 8:

```
bucket[5]Vivek -> Rahul -> null
```

Linked List.

---

## 5. Java 8 Optimization

If collisions become too many:

```
LinkedList length > 8
```

and table size >= 64

HashMap converts list into:

```
Red Black Tree
```




bucket[5]

      50
     /  \
   20    70
This changes lookup from:

```
O(n)
```

to

```
O(log n)
```

## 6. get() Operation

```
map.get("Vivek");
```

Steps:

### Step 1

Calculate hash.

### Step 2

Find bucket index.

### Step 3

Traverse bucket.

```
if(node.hash == hash &&   node.key.equals(key))
```

Return value.

---

## 7. Why equals() and hashCode() Both?

Interview favorite.

Suppose:

Employee e1 = new Employee(1);
Employee e2 = new Employee(1);

HashMap:

1. Uses `hashCode()` to find bucket.
2. Uses `equals()` to find exact key.

Without proper implementation:

```
map.get(e2);
```

may fail even though data exists.

Rule:

```
equal objects => same hashCode
```

---

## 8. Capacity and Load Factor

Default:

```
capacity = 16
loadFactor = 0.75
```

Threshold:

```
16 * 0.75 = 12
```

When size exceeds 12:

```
resize()
```

is triggered.

---

## 9. Resizing

Capacity doubles.

```
16 -> 32
32 -> 64
64 -> 128
```

All entries are redistributed.

This is called **rehashing**.

Costly operation:

```
O(n)
```