# Design Patterns for 3rd year SWE at INSAT

# Introduction Notes

Source: [refactoring.guru/design-patterns](https://refactoring.guru/design-patterns), simplified.

---

## 1. What is a design pattern?

A **design pattern** is a reusable *blueprint* for a problem that keeps showing up in software design.

- It is **not** code you can copy and paste.
- It is an **idea** you adapt to your own program.
- A pattern tells you: the **problem** it solves, the **shape** of the solution (which parts exist and how they relate), and some **guidance** on building it. The exact steps and code are up to you.

An accurate mental model is: **a known shape of the result, plus hints to reach it.** You can think of a pattern as a *design plan*, meaning a layout rather than a to-do list.

### Pattern vs. algorithm

| | Algorithm | Design pattern |
|---|---|---|
| Analogy | Cooking recipe | House blueprint |
| What it gives you | Exact steps, in order | The overall shape and the goal |
| Two implementations | Look almost the same | Can look quite different |

> If two developers would write nearly identical code, it's an algorithm (e.g. bubble sort). If their code could differ a lot, it's closer to a pattern.

### How a pattern is described

Most patterns are documented with the same four parts:

1. **Intent**: the problem and the solution in a sentence or two.
2. **Motivation**: why the problem hurts and how the pattern fixes it.
3. **Structure**: a diagram of the classes and how they connect.
4. **Code example**: one concrete implementation in a popular language.

---

## 2. Classification: the three groups

| Group | The question it answers | Think of it as... |
|---|---|---|
| **Creational** | How should objects be *created*, flexibly and reusably? | Making the bricks and doors |
| **Structural** | How do I *assemble* objects and classes into bigger structures? | Putting them together into walls and rooms |
| **Behavioral** | How do objects *share responsibilities and communicate*? | The doorbell that triggers a light |

**Sorting trick:** ask what the pattern is mainly about: creating, assembling, or communicating?

Example: a design where several parts of a program get notified when one piece of data changes is **behavioral** (the parts must communicate). This is the **Observer** pattern.

---

## 3. Why learn patterns?

You can work as a programmer for years without knowing pattern names, and you may already use some without realizing it. Still, learning them gives you:

- **A toolkit** of tried and tested solutions. It also teaches you how to think about solving design problems with object-oriented principles, even for problems you haven't met yet.
- **A shared vocabulary.** A teammate can say "use a Singleton for that" and everyone understands the idea without a long explanation.

---

## 4. Criticism of patterns

Three common complaints:

1. **Patches for weak languages.** When a language lacks enough abstraction, patterns act as a workaround. Example: the Strategy pattern can often be replaced by a simple function (a lambda or callback).
2. **Inefficient solutions.** People treat patterns as dogma and implement them "to the letter" without adapting them to their project.
3. **Unjustified use.** "If all you have is a hammer, everything looks like a nail." Beginners who just learned patterns use them everywhere, even where simpler code would do.

### Telling #2 and #3 apart (the house analogy)

- **#2, wrong execution:** you really need a house, but you build the blueprint exactly as drawn, even though it was made for a flat, sunny lot and yours is a steep, windy slope. The pattern fits the problem, but you didn't adapt it.
- **#3, wrong place:** you already have a house, or you just wanted to hang a shelf, and you pull out architectural blueprints. There was no problem for the pattern to solve.

**Questions to ask yourself before using a pattern:**

- **#3:** Do I actually have the problem this pattern solves? If not, don't use it.
- **#2:** If I do have the problem, am I adapting the pattern to my situation, or copying it blindly?

---

## 5. Key takeaways

- A pattern is a **blueprint**, not a recipe and not copy-paste code.
- Patterns fall into **creational**, **structural** and **behavioral** groups.
- Their value is a **toolkit** plus a **shared vocabulary**.
- Their main risk is **overuse**. Start from the problem, then choose a pattern, never the other way around.
