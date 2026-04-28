# OOP in Python — Quick Revision

A concise Jupyter Notebook covering all four pillars of Object-Oriented Programming (OOP) in Python, with hands-on examples and practice assignments.

---

## 📒 Notebook

`OOP_in_Python.ipynb`

---

## 📚 Topics Covered

### 1. Classes & Objects
- Defining a class with `class`
- Creating objects (instances)
- Everything in Python is an object (built-in classes like `int`, `str`)

### 2. Constructors & `self`
- `__init__` as the constructor method
- Role of `self` as a reference to the current instance
- Instance attributes (`name`, `rollNo`, `marks`)

### 3. Instance Variables vs Class (Static) Variables
- Class-level variables shared across all instances
- Tracking state at the class level (e.g., counting students)

### 4. Encapsulation
- Public, protected (`_`), and private (`__`) attributes
- Getter and setter methods
- Static methods for class-level data access
- **Assignment:** `SmartAccount` — a bank account class with balance management and a transaction history log

### 5. Inheritance
- **Simple inheritance** — child class extends a single parent
- **Hierarchical inheritance** — multiple child classes share one parent
- **Multilevel inheritance** — chained parent → child → grandchild
- **Multiple inheritance** — child class inherits from two parents
- `super()` usage and **Method Resolution Order (MRO)**
- Public, protected, and private member accessibility rules

### 6. Polymorphism
- **Operator Overloading** — using dunder methods (`__add__`, `__sub__`, `__mul__`, `__truediv__`, `__eq__`, `__ne__`) to define custom behaviour for standard operators
- **Method Overloading** — simulating overloading with default parameters
- **Method Overriding** — child class redefines a parent method

### 7. Abstraction
- `ABC` (Abstract Base Class) and `@abstractmethod` decorator
- Enforcing method implementation in child classes
- Real-world analogy: `Animal` → `Dog` (must implement `sound` and `play`)

---

## 🏋️ Assignments

| # | Topic | Description |
|---|-------|-------------|
| 1 | Operator Overloading | `ComplexNumber` class supporting `+`, `-`, `*`, `/`, `==`, `!=`, and conjugate |
| 2 | Encapsulation | `SmartAccount` class with private balance, getter/setter, and transaction history |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook or JupyterLab

### Run the notebook

```bash
# Clone the repository
git clone https://github.com/Upendra48/OOP-in-Python-quick-revision.git
cd OOP-in-Python-quick-revision

# Launch Jupyter
jupyter notebook OOP_in_Python.ipynb
```

Or open it directly in [Google Colab](https://colab.research.google.com/) by uploading the `.ipynb` file.

---

## 🗂️ Repository Structure

```
OOP-in-Python-quick-revision/
├── OOP_in_Python.ipynb   # Main notebook
└── README.md
```

---

## 🧠 Key Concepts at a Glance

| Concept | One-liner |
|---------|-----------|
| **Encapsulation** | Restrict direct access to internal state |
| **Inheritance** | Child class reuses attributes and methods of a parent class |
| **Polymorphism** | One interface, many forms (override / overload / operator) |
| **Abstraction** | Hide complex details, expose only what is necessary |
