---
tags:
  - programming
  - OOP
  - JavaScript
  - interview-prep
  - computer-science
  - master-note
aliases:
  - Object-Oriented Programming Complete
created: 2026-11-01
updated: 2026-11-01
---

# 🏛️ Ultimate Object-Oriented Programming (OOP) Master Guide

> [!abstract] TL;DR
> OOP is a programming paradigm organizing software design around **data (objects)** rather than functions and logic. It is built on **4 Pillars**: Abstraction, Encapsulation, Inheritance, and Polymorphism.
> - Reusable 
> - Maintain 
> - Scalable 
> - Organized
>

---

## 🧱 1. Core Foundations

### Class vs. Object
- **Class**: A blueprint or template for creating objects (e.g., `Car` blueprint).
- **Object**: An instance of a class with actual data (e.g., `myRedToyota`).

### Constructor & `this`
- **Constructor**: A special method called when an object is instantiated.
- **`this`**: Refers to the object that is executing the current function.

```javascript
class User {
  constructor(name, age) {
    this.name = name; // 'this' binds to the new object
    this.age = age;
  }
  
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
}
const user1 = new User("Alice", 25);
user1.greet(); // Output: Hi, I'm Alice
```

---

## 🏛️ 2. The 4 Pillars of OOP

### 1️⃣ Abstraction
> [!info] Interview Shortcut: **Hide complexity**
- **Definition**: Hiding internal implementation details and exposing only essential features to the user.
- **Analogy**: Driving a car using the steering wheel and pedals without knowing how the engine combustion works internally.
- **JS Example**:
  ```javascript
  class Car {
    start() {
      this.#engine(); // Calls the hidden internal method
      console.log("Car started");
    }

    #engine() {
      console.log("Engine started internally");
    }
  }

  const car = new Car();

  car.start();       // Works: "Engine started internally" \n "Car started"
  // car.#engine();  // Error: Private field '#engine' must be declared in an enclosing class
  ```

### 2️⃣ Encapsulation
> [!info] Interview Shortcut: **Protect data**
- **Definition**: Bundling data (properties) and methods (functions) together, and restricting direct access to some components to protect internal state.
- **Analogy**: A bank account where you can't directly change the balance; you must use `deposit()` or `withdraw()` methods.
- **JS Example**:
  ```javascript
  class BankAccount {
    #balance = 0; // Private field (ES2022)

    constructor(initialBalance) {
      this.#balance = initialBalance;
    }

    deposit(amount) {
      if (amount > 0) this.#balance += amount;
    }

    getBalance() {
      return this.#balance; // Controlled access via getter
    }
  }
  const account = new BankAccount(1000);
  account.deposit(500);
  console.log(account.getBalance()); // 1500
  // account.#balance = 999999; // Error: Cannot set private field
  ```

### 3️⃣ Inheritance
> [!info] Interview Shortcut: **Reuse code**
- **Definition**: A mechanism where a child class acquires the properties and methods of a parent class. Promotes the "DRY" (Don't Repeat Yourself) principle.
- **Analogy**: A `Dog` is an `Animal`. It inherits the ability to `eat()` but can add its own specific `bark()` method.
- **JS Example**:
  ```javascript
  class Animal {
    eat() { console.log("Eating..."); }
  }

  class Dog extends Animal {
    bark() { console.log("Woof!"); }
  }

  const myDog = new Dog();
  myDog.eat(); // Inherited: "Eating..."
  myDog.bark(); // Own method: "Woof!"
  ```

### 4️⃣ Polymorphism
> [!info] Interview Shortcut: **Many forms**
- **Definition**: The ability of different objects to respond to the same method call in their own specific way.
- **Analogy**: The command "speak" results in a dog barking, a cat meowing, and a duck quacking.
- **JS Example**:
  ```javascript
  class Bird {
    speak() { console.log("Chirp"); }
  }
  class Frog {
    speak() { console.log("Ribbit"); }
  }

  const animals = [new Bird(), new Frog()];
  animals.forEach(animal => animal.speak()); 
  // Output: Chirp, then Ribbit
  ```

---

## ⚙️ 3. Advanced OOP Concepts

### Access Modifiers (JS Equivalents)
| Modifier | Concept | JavaScript Implementation |
| :--- | :--- | :--- |
| **Public** | Accessible everywhere | Default (e.g., `this.name = name`) |
| **Private** | Accessible only within the class | Hash prefix (e.g., `#secret = true`) |
| **Protected**| Accessible in class & subclasses | Convention only (e.g., `_protected = true`) |

### Static Methods & Properties
- Belong to the **class itself**, not to instances of the class.
- Used for utility functions or shared state.
```javascript
class MathUtils {
  static PI = 3.14159;
  
  static add(a, b) {
    return a + b;
  }
}
console.log(MathUtils.PI); // 3.14159
console.log(MathUtils.add(5, 3)); // 8
```

### Composition over Inheritance
> [!tip] Pro Design Principle
> Favor **Composition** (has-a relationship) over **Inheritance** (is-a relationship) to avoid deep, fragile class hierarchies.
```javascript
// Instead of class FlyingDog extends Dog, Bird...
class Wings {
  fly() { console.log("Flying!"); }
}
class Dog {
  constructor() {
    this.wings = new Wings(); // Composition
  }
}
const superDog = new Dog();
superDog.wings.fly();
```

---

## 🏗️ 4. SOLID Principles (OOP Next Level)

> [!quote] Mnemonic: **S.O.L.I.D.**
> 1. **S**ingle Responsibility: A class should have only one reason to change.
> 2. **O**pen/Closed: Open for extension, closed for modification.
> 3. **L**iskov Substitution: Subclasses must be substitutable for their base classes.
> 4. **I**nterface Segregation: Many client-specific interfaces are better than one general-purpose interface.
> 5. **D**ependency Inversion: Depend on abstractions, not on concretions.

---

## 🧠 5. Interview Cheat Sheet & Q&A

### Quick Lookup Table
| Pillar | Keyword | Core Purpose |
| :--- | :--- | :--- |
| **Abstraction** | Hide complexity | Show only what's necessary |
| **Encapsulation** | Protect data | Restrict direct access, bundle data/methods |
| **Inheritance** | Reuse code | Establish "is-a" relationships |
| **Polymorphism** | Many forms | Same interface, different behavior |

### Top 3 Interview Questions
**Q1: What is the difference between Abstraction and Encapsulation?**
> [!answer] 
> Abstraction is about *design* (hiding complexity at the design level). Encapsulation is about *implementation* (hiding data at the code level using access modifiers).

**Q2: How do you achieve polymorphism in JavaScript?**
> [!answer] 
> Through method overriding in inherited classes, or by having different classes implement the same method name (duck typing), allowing them to be used interchangeably.

**Q3: Why use private fields (`#`) in JavaScript classes?**
> [!answer] 
> To enforce true encapsulation, preventing external code from accidentally or maliciously modifying internal state, ensuring data integrity through controlled methods (getters/setters).

---

## 🔗 Related Notes
- [[JavaScript ES6+ Features]]
- [[Design Patterns (Singleton, Factory, Observer)]]
- [[System Design Basics]]
- [[Data Structures & Algorithms]]

> [!success] Final Interview Tip
> When asked about OOP, **never just recite definitions**. Always say: *"For example, in JavaScript, we achieve this by..."* and write a 3-line code snippet. It proves you actually know how to build it.
