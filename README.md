# Programming for AI – Lab 7

**Name:** Aqsa Saleem
**Roll No:** F25_BSAI_0098
**Program:** BS Artificial Intelligence
**Course:** Programming for AI
**File:** `lab 7.ipynb` (Python 3, Jupyter Notebook)

---

## Overview

This lab covers core Object-Oriented Programming concepts in Python: classes and objects, inheritance, the `super()` function, method overriding, and polymorphism.

---

## Task 1: Classes, Objects and Inheritance

### Description
- A base class `student` is created with the attributes `name`, `age` and `courses`, and a `display()` method that prints them.
- Two objects (`s1` and `s2`) are created to show how one class can produce multiple objects.
- A child class `graduate` inherits from `student` and adds a new attribute, `r_t` (research topic).
- `graduate` uses `super().__init__()` to reuse the parent constructor, and `super().display()` inside `display1()` to reuse the parent's display logic before printing the research topic.

### Concepts Used
- Class and object creation
- Constructor (`__init__`)
- Single inheritance
- `super()`

### Sample Output
```
name = aqsa
age = 20
course = p4ai
research topic = ai
```

---

## Task 2: Method Overriding and Polymorphism

### Description
- A base class `cash_payment` has a `pay()` method that prints `pay with cash`.
- A child class `card_payment` inherits from `cash_payment` and overrides `pay()` to print `pay with card`.
- Both classes are stored in a list, and a `for` loop calls `pay()` on each one. The same method name produces different behaviour depending on the class, which demonstrates polymorphism.

### Concepts Used
- Method overriding
- Polymorphism
- Looping over a list of classes

### Output
```
pay with cash
pay with card
```

---

## How to Run

1. Open `lab 7.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the cells from top to bottom (**Kernel → Restart & Run All**).
3. The output of each task appears below its cells.

## Requirements
- Python 3.x
- Jupyter Notebook / JupyterLab (no external libraries needed)# p4ai-lab-task
