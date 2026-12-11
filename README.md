<div align="center">

# KAVIYA_CODES💗

### *A folder of C++ codes, built with love — for someone who turned a mix-up into a comeback.*

![Language](https://img.shields.io/badge/Language-C%2B%2B17-ff7eb3?style=for-the-badge&logo=cplusplus&logoColor=white)
![Files](https://img.shields.io/badge/Programs-23-c77dff?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Study%20Notes-4cc9f0?style=for-the-badge)
![Made with](https://img.shields.io/badge/Made%20with-Love-e63946?style=for-the-badge)

<br/>

<img src="./assets/story.svg" alt="A hand-drawn story of how this repo came to be" width="100%"/>

</div>

---

## A Small Note: Not Every Repo Has to Be a Project

This repository is **not a project** — and that's completely okay. 

It's a **study notebook in code form**: lab exercises, practice programs, and concept demos. GitHub is a great place to *build* things, but it's also a great place to *learn* in public, keep notes, and help someone you care about. Not every repo needs a fancy UI, a deployment link, or a startup pitch. Sometimes a repo's whole purpose is helping one person understand inheritance. 

---

## Run Your First Example

Start with **[`TEMPLATES-P1.cpp`](./TEMPLATES-P1.cpp)** — it uses one function template to find the maximum of integers, decimals and characters. Inputs are built in, so it runs instantly.

You'll need **Git** and a C++ compiler such as **GCC**.

```bash
git clone https://github.com/lolsico9t5/KAVIYA_CODES.git
cd KAVIYA_CODES
```

| Platform | Compile | Run |
|---|---|---|
| Linux / macOS | `g++ -std=c++17 TEMPLATES-P1.cpp -o find-max` | `./find-max` |
| Windows (MinGW-w64) | `g++ -std=c++17 TEMPLATES-P1.cpp -o find-max.exe` | `.\find-max.exe` |

**Expected output**

```
Max (int): 20
Max (float): 10.5
Max (char): Z
```

> **Tip:** Each file has its own `main()`, so compile **one file at a time**. If a filename contains `&`, wrap it in quotes:
> `g++ -std=c++17 "STORE&SEARCH.cpp" -o search`

---

## Exercise Index

| Topic | Exercises |
|---|---|
| **Function Templates** | [Find the maximum](./TEMPLATES-P1.cpp) · [Bubble sort](./TEMPLATES-P2.cpp) · [Swap by reference](./TEMPLATES-P3.cpp) |
| **Class Templates** | [Add two matrices](./TEMPLATES-P4.cpp) · [Insert & delete array elements](./TEMPLATES-P5.cpp) |
| **Operator Overloading** | [Add feet & inches](./OPPERATOR-OVL-P1.cpp) · [Compare player scores](./OPPERATOR-OVL-P2.cpp) · [Deposit & withdraw](./OPPERATOR-OVL-P3.cpp) · [Date arithmetic](./OPPERATOR-OVL-P4.cpp) · [Combine arrays of marks](./OVERLOADED-ARRAY.cpp) |
| **Inheritance** | [Student grades](./SINGLE%26MULT-INH-P1.cpp) · [Employee pay](./SINGLE%26MULTI-INH-P2.cpp) · [Refrigerated cargo pricing](./MULTI%26HIER-INH-P1.cpp) · [Teaching-assistant diamond](./UNIVERSITY-SYSTEM.cpp) |
| **Virtual & Friend Functions** | [Road/air/sea shipping](./VIRTUAL%26FRND-FUNC-P1.cpp) · [Scholarship check (friend function)](./VIRTUAL%26FRND-FUNC-P2.cpp) · [Private balance (friend class)](./VIRTUAL%26FRND-FUNC-P3.cpp) |
| **Strings** | [Count & adjust spaces](./STRINGS-P1.cpp) · [Vowels, words & keyword search](./STRINGS-P2.cpp) |
| **Text Files** | [Store & search integers](./STORE%26SEARCH.cpp) · [Store & sort names](./STORE%26SORT.cpp) |
| **Binary Files** | [Save & retrieve employees](./STORE%26RETRIVE.cpp) · [Filter students by CGPA](./STORE-ELIGIBLE.cpp) |

---

## Build Notes

With C++17, **19 of the 23 files** compile as written. Four need a small extra step:

- **`TEMPLATES-P4.cpp` (matrix addition)** — remove the empty `if` block marked *Dummy condition check*. Its condition is a matrix, which C++ can't treat as a Boolean; `m3 = m1.add(m2)` already computes the sum.
- **`SINGLE&MULT-INH-P1.cpp` (student grades)** — contains two versions of `Student`, `Result` and `main()`. Copy either complete version into its own file.
- **`SINGLE&MULTI-INH-P2.cpp` (employee pay)** — compile from `#include <iostream>` onwards; the intro `getData()` snippet calls a member function outside its class.
- **`UNIVERSITY-SYSTEM.cpp`** — a class-design sketch of the diamond problem (`Student` and `Employee` sharing a virtual `Person` base under `TeachingAssistant`). Complete the classes and add a `main()` to run it.

> File-handling programs write to the current folder, and later runs **overwrite** `names.txt`, `integers.txt` and `eligible.dat`.

---

<div align="center">

### To Kaviya

*You started in a different world, landed somewhere unexpected, and made it yours.*
*This folder was meant to help you learn — now you're the one teaching me.*

**Proud of you, always.** 

<sub>Made by <a href="https://github.com/lolsico9t5">lolsico9t5</a></sub>

</div>

