# Singleton (Creational Pattern)

Source: [refactoring.guru/design-patterns/singleton](https://refactoring.guru/design-patterns/singleton), simplified.

---

## 1. Intent

Make sure a class has **only one instance**, and give the whole program **one access point** to it.

**Vocabulary**
- **Class**: a template.
- **Instance**: one object made from that template.
- **Constructor**: the special function that runs on `new`, to set up a new object.

---

## 2. The problem (two problems at once)

1. **Only one instance.** Some things should exist once, like a database connection or a file handle shared by the whole program. But a normal constructor *always* returns a brand-new object, so `new` alone can't give you this behavior.
2. **Reachable from anywhere.** Every part of the program needs to get that one object. A global variable would work, but any code could overwrite it and break the app. We want global-style access *with protection*.

---

## 3. The solution (steps in order)

1. **Add a storage slot**: a private static field that starts empty (`null`) and will hold the one instance.
2. **Add a public static creation method**, usually called `getInstance()`. It belongs to the class (not to an object), and it's the only door to the instance.
3. **Lazy initialization inside it**: if the slot is empty, create the object and save it. Always return what's in the slot.
4. **Make the constructor private**, so only code inside the class can write `new`. Outside code is locked out.
5. **Update the client code**: replace every `new Database()` with `Database.getInstance()`.

Two moves work together:
- **Close the side door** (private constructor).
- **Open one official door** (`getInstance()`).

If either is missing, the pattern leaks: without the private constructor anyone can create a second instance, and without `getInstance()` nobody can get the instance.

---

## 4. Structure

The pattern has one participant: the **Singleton class**.

- It declares a static method, `getInstance()`, that returns the same instance of its own class every time.
- Its constructor is hidden from client code. Calling `getInstance()` is the only way to get the Singleton object.

A rough sketch of the class (my own, based on the page's description, not the page's diagram):

```
+----------------------------------+
| Singleton                        |
+----------------------------------+
| - instance: Singleton            |   <- the storage slot (static)
+----------------------------------+
| - Singleton()                    |   <- private constructor
| + getInstance(): Singleton       |   <- static, the only door
+----------------------------------+
            ^
            |  client code calls Singleton.getInstance()
         Client
```

---

## 5. Applicability (when to use it)

- When a class in your program should have **just one instance available to all clients**, for example a single database object shared by different parts of the program. The pattern disables every way of creating objects of the class except the special creation method, which either creates the object or returns the one that already exists.
- When you need **stricter control over global variables**. Unlike a plain global variable, Singleton guarantees there is exactly one instance, and nothing except the Singleton class itself can replace the cached instance.

**Good to know:** you can adjust this limit later and allow any number of instances. The only code that has to change is the body of `getInstance()`.

---

## 6. Full code (Java)

```java
public class Database {

    // STEP 1: the storage slot.
    // "static"  = belongs to the class itself, not to any object.
    // "private" = outside code can't read or overwrite it.
    // Starts as null (empty) because nothing has been created yet.
    private static Database instance = null;

    // STEP 4: the private constructor.
    // Only code INSIDE this class can write `new Database()`.
    private Database() {
        // Setup code, e.g. actually connecting to the database server.
        System.out.println("Connecting to the database...");
    }

    // STEPS 2 + 3: the single public door, with lazy initialization.
    public static Database getInstance() {
        // First call: slot is empty, so create the object and save it.
        if (instance == null) {
            instance = new Database();   // allowed: we're inside the class
        }
        // Every call (first or later) returns what's in the slot.
        return instance;
    }

    // The "business logic": what the object actually does.
    public void query(String sql) {
        System.out.println("Running: " + sql);
    }
}

// STEP 5: client code always goes through getInstance().
class Application {
    public static void main(String[] args) {
        Database a = Database.getInstance();  // prints "Connecting..." once
        Database b = Database.getInstance();  // no new connection

        // == on objects checks "same object?"
        System.out.println(a == b);           // true: one instance only

        a.query("SELECT * FROM users");

        // Database c = new Database();       // compile error: constructor is private
    }
}
```

---

## 7. Key points that tripped me up

- **No copies.** `getInstance()` hands everyone a *reference to the same object*. A change made through one reference is visible through all of them.
- **"Anyone" means any part of the code**, not human users. Nothing is "checked out", so all callers can use the object at the same time. Whether that is safe depends on how the class is written.
- **`getInstance()` is not a normal getter.** A getter reads a property of an object that already exists. `getInstance()` is how you get the object in the first place, so it must be **static** (called on the class).
- **The singleton can be mutable.** The pattern guarantees *one* object, not that the object can't change. Protecting it from changes is a separate design choice.
- **`==` / `===` on objects** asks "same object?", not "same contents?". `Database.getInstance() == Database.getInstance()` is `true`, while two `new` calls give `false`.
- **Lazy initialization**: the object is only created the first time someone asks for it.

---

## 8. Pros and cons

**Pros**
- You are sure the class has a single instance.
- You get one global access point to it.
- The object is created only when first requested.

**Cons**
- Solves two problems at once (breaks the Single Responsibility Principle).
- Can **mask bad design**, for example when parts of the program know too much about each other.
- Needs special care with **multiple threads**, so two threads don't each create an instance.
- **Hard to unit test**, because the private constructor makes it difficult to swap in a fake version.

---

## 9. Related patterns

- A **Facade** can often be turned into a Singleton, since one facade object is usually enough.
- **Abstract Factory, Builder and Prototype** can all be implemented as Singletons.
