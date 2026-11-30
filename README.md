# CENG201 – LAB 6
**Student:** Sudenaz Çakır  
**Student ID:** 230446030

## Contents
- `Exercise1/` – Browser history using two linked-list stacks.
- `Exercise2/` – In-place recursive array reversal.
- `Analysis/` – Exercise analysis answers and homework complexity analysis.

## Compile and run
Run commands from the directory containing the `CENG201_LAB6` folder:

```bash
javac Exercise1/*.java
java Exercise1.BrowserDemo

javac Exercise2/*.java
java Exercise2.ReverseArray
```

## Requirements covered
- Exercise 1 uses a custom linked-list stack; no Java collection Stack is used.
- Browser Back and Forward are implemented with two stacks.
- Visiting a new URL clears the forward stack.
- Exercise 2 reverses the original array recursively, swaps in place, and uses no loop or second array inside `reverseArray`.
- Complexity analysis and homework answers are in `Analysis/Lab6_Analysis_and_Homework.md`.
