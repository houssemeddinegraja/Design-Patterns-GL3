# Factory Method

Source: [refactoring.guru/design-patterns/factory-method](https://refactoring.guru/design-patterns/factory-method). Simplified and paraphrased, with Java examples.

---

## 1. Intent

Define a **method for creating objects** in a parent class, and let **subclasses decide which class to create**. The code that *uses* the object no longer decides which class it is.

**Vocabulary**
- **Product**: the thing being created (`Transport`, `Truck`, `Ship`...).
- **Creator**: the class that holds the factory method (`Logistics` and its children).
- **Factory method**: the method whose only job is to create and return a product.
- **Coupling**: when a part of the program depends directly on one specific class, so changing that class forces changes in many places.

---

## 2. The problem

**Scenario:** a logistics app. Version 1 only delivers by **truck**, so the code is built around `Truck`. Later, sea companies want **ships** too, then air companies want **planes**.

```java
Truck t = new Truck();   // hardcoded: "I only know about trucks"
t.deliver();
```

Adding `Ship` means editing every place that names `Truck`, and each place needs an `if/else` to pick the transport:

```java
if (type.equals("road")) {
    Truck t = new Truck();
    t.deliver();
} else if (type.equals("sea")) {
    Ship s = new Ship();
    s.deliver();
}
```

Every new transport type means doing this again across the whole app.

**Core issue:** two jobs are tangled together.
- **Using** a transport (`deliver()`).
- **Choosing and creating** which class to use (`new Truck()`).

---

## 3. The solution

1. Give all products a **common interface** (`Transport`). Code that uses transports only talks to this type.
2. Move the `new` into a **factory method** of a creator class.
3. Make the creator **abstract**, and let each **subclass override** the factory method to return its own product.
4. The shared logic calls the factory method but never names a concrete class.

**Liskov Substitution Principle (the idea behind step 1):** code written for the parent type must still work correctly when given a child. Truck and Ship don't behave identically (land vs. sea), but both keep the promise "`deliver()` gets the cargo to its destination".

### Two families

```
Products (what gets created)       Creators (who decides what to create)
        Transport  <interface>             Logistics  <abstract class>
         /    |    \                          /      |       \
     Truck  Ship  Plane          RoadLogistics SeaLogistics AirLogistics
```

The one who decides is a child of the **creator** (`Logistics`), not of the product.

---

## 4. Structure

| Participant | In our example | Role |
|---|---|---|
| **Product** (interface) | `Transport` | Common interface for everything the factory method can create |
| **Concrete Products** | `Truck`, `Ship`, `Plane` | Different implementations of the interface |
| **Creator** (abstract class) | `Logistics` | Declares the factory method, holds the shared logic that uses products |
| **Concrete Creators** | `RoadLogistics`, `SeaLogistics`, `AirLogistics` | Override the factory method to return a specific product |

Note: despite the name, the creator's main job is **not** creating products. It holds core logic that depends on products, and the factory method lets subclasses change which product that logic uses.

---

## 5. Full code (Java, in order)

```java
// STEP 1: the product interface. The rest of the program only talks to this.
interface Transport {
    void deliver();
}

// STEP 2: the concrete products. Each one implements the interface.
class Truck implements Transport {
    public void deliver() { System.out.println("Delivering by land, in a box"); }
}

class Ship implements Transport {
    public void deliver() { System.out.println("Delivering by sea, in a container"); }
}

class Plane implements Transport {
    public void deliver() { System.out.println("Delivering by air, in a crate"); }
}

// STEP 3: the creator. Factory method (no body) + shared logic.
abstract class Logistics {

    // The factory method. Return type is the INTERFACE.
    abstract Transport createTransport();

    // Shared logic: uses a transport, never names a concrete class.
    void planDelivery() {
        Transport t = createTransport();  // asks the child which transport
        t.deliver();
    }
}

// STEP 4: the concrete creators. Each decides only WHICH product.
class RoadLogistics extends Logistics {
    @Override
    Transport createTransport() { return new Truck(); }
}

class SeaLogistics extends Logistics {
    @Override
    Transport createTransport() { return new Ship(); }
}

class AirLogistics extends Logistics {
    @Override
    Transport createTransport() { return new Plane(); }
}

// STEP 5: the client. The road/sea/air decision happens once, here.
public class Main {
    public static void main(String[] args) {
        String config = "sea";   // pretend this comes from a settings file

        Logistics logistics;
        if (config.equals("road")) {
            logistics = new RoadLogistics();
        } else if (config.equals("sea")) {
            logistics = new SeaLogistics();
        } else if (config.equals("plane")) {
            logistics = new AirLogistics();
        } else {
            throw new IllegalArgumentException("Unknown transport: " + config);
        }

        logistics.planDelivery();   // identical call for every transport
    }
}
```

`@Override` is optional but good practice: a misspelled method name becomes a compile error instead of a silent new method.

### Tracing the flow (`config = "sea"`)

1. `logistics.planDelivery()` runs. `SeaLogistics` doesn't define it, so the version inherited from `Logistics` is used.
2. Inside it, `createTransport()` runs. The object is a `SeaLogistics`, so **its** version runs: `return new Ship()`.
3. `t` holds a `Ship`, but the code only sees a `Transport`.
4. `t.deliver()` prints **"Delivering by sea, in a container"**.

The shared code calls a method defined in the parent, but the **child's version is the one that runs**.

---

## 6. Applicability (when to use it)

1. **You don't know ahead of time which exact types your code will work with.** In version 1 nobody knew ships and planes were coming. New types arrive as new subclasses instead of edits to working code.
2. **You want users of your library or framework to plug in their own classes.** The library gives the factory method a default body, and users extend the class and override it.
3. **You want to reuse existing objects** instead of rebuilding them each time (expensive objects like connections or big files). The factory method can cache what it built.

### Example for situation 2: a library's `Dialog`

```java
interface Button { void draw(); }

class PlainButton implements Button {
    public void draw() { System.out.println("Drawing a plain button"); }
}

// Library code you can't edit
class Dialog {
    Button createButton() { return new PlainButton(); }   // default body

    void render() {
        Button b = createButton();
        b.draw();
    }
}

// Your code: extend the library class and override only the factory method
class FancyButton implements Button {
    public void draw() { System.out.println("Drawing a fancy button"); }
}

class FancyDialog extends Dialog {
    @Override
    Button createButton() { return new FancyButton(); }
}

// new Dialog().render();       -> "Drawing a plain button"
// new FancyDialog().render();  -> "Drawing a fancy button"
```

### Example for situation 3: reusing objects

```java
Button createButton() {
    if (cachedButton == null) {
        cachedButton = new FancyButton();   // build only the first time
    }
    return cachedButton;                    // every later call reuses it
}
```

This is the same slot trick as Singleton's `getInstance()`, but it is **not** Singleton: nothing stops other code from calling `new FancyButton()` directly.

---

## 7. How to implement (small refactoring steps)

The app keeps working after each step.

1. **Give all products one interface** (`Truck implements Transport`, and so on).
2. **Add a factory method to the creator**, still returning a truck. It wraps the old `new`:
   ```java
   class Logistics {
       Transport createTransport() { return new Truck(); }
   }
   ```
3. **Replace the creation calls** with the factory method, and type the variable with the **interface**:
   ```java
   Transport t = createTransport();   // was: Truck t = new Truck();
   ```
4. **Add one creator subclass per product type** (`RoadLogistics`, `SeaLogistics`). Each overrides the factory method and takes the matching `new`.
5. *(Optional)* If there are too many product types for a subclass each, keep a temporary parameter in the base method (like `"road"` or `"sea"`) and let subclasses reuse it.
6. **Clean up the base method.** If every subclass supplies its own version, make it **abstract**. If it has a useful default (like `Dialog`), keep the body.

---

## 8. Pros and cons

**Pros**
- **Loose coupling:** the creator and the concrete products don't depend on each other. `planDelivery()` never mentions `Truck`.
- **Single Responsibility Principle:** creation code lives in one place instead of being scattered.
- **Open/Closed Principle:** add new product types without editing code that already works.

**Cons**
- **More classes.** Each new transport costs two: the product (`Plane`) and its creator (`AirLogistics`). The code can get more complicated, and the pattern works best when added to a creator hierarchy that already exists.

**Don't use it when there's no variation to manage.** A 50-line script that only ever delivers by truck pays the cost and gets none of the benefits. Introduce the pattern when the problem shows up (criticism #3 from the intro: don't use a hammer for every nail).

---

## 9. Relations with other patterns

- Many designs **start with Factory Method** (simpler, customizable through subclasses) and evolve toward **Abstract Factory, Prototype or Builder** (more flexible, more complex).
- **Abstract Factory** classes are often built from a set of factory methods.
- Factory Method can be one step inside a **Template Method**. Our `planDelivery()` is exactly that: fixed logic with one step (`createTransport()`) left for the children.
- Factory Method is based on **inheritance** (subclasses decide). **Prototype** is not, and works by cloning objects.

---

## 10. Common mix-ups

- **All creators override the same method.** `RoadLogistics`, `SeaLogistics` and `AirLogistics` don't get differently named methods; they all override `createTransport()`.
- **Interface vs. parent class:** `Truck` and `Ship` aren't strict children of `Transport`, they *implement* it. The logistics classes *extend* `Logistics`. The pattern works the same way.
- **Factory Method is not Adapter.** Adapting one thing so it fits another is a different pattern (structural group). Factory Method moves the "which class do I create?" decision into subclasses.
- **Not Singleton.** Singleton forbids other instances; a factory method that caches is just a convenience.

---

## 11. Summary

- **Intent:** let subclasses decide which class to create, through an overridable factory method.
- **Problem:** the code that uses an object also decides which class to create, so every new type spreads changes everywhere.
- **Solution:** a common product interface, plus a creator whose subclasses override the factory method.
- **Use it when:** future types are unknown, a library should be pluggable, or objects should be reused.
- **Trade-off:** more classes in exchange for loose coupling, Single Responsibility and Open/Closed.
