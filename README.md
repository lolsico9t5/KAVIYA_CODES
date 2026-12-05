# Kaviya Codes

A collection of 23 C++ lab files for practicing object-oriented programming, templates, strings, and file handling. Each exercise focuses on a concrete problem, such as adding feet and inches, calculating shipping charges, or finding students who meet a placement cutoff.

## Run your first example

Start with [the maximum-of-two-values exercise](TEMPLATES-P1.cpp). It uses the same function template to compare integers, decimal values, and characters. The inputs are built in, so you can run it immediately and then change a pair of values to see what happens.

You’ll need Git and a C++ compiler such as GCC. First, clone the repository.

```sh
git clone https://github.com/lolsico9t5/KAVIYA_CODES.git
cd KAVIYA_CODES
```

| Platform | Compile | Run |
| --- | --- | --- |
| Linux or macOS | `g++ -std=c++17 TEMPLATES-P1.cpp -o find-max` | `./find-max` |
| Windows PowerShell with MinGW-w64 | `g++ -std=c++17 TEMPLATES-P1.cpp -o find-max.exe` | `.\find-max.exe` |

Expected output

```text
Max (int): 20
Max (float): 10.5
Max (char): Z
```

Compile one exercise at a time because the programs have their own `main()` functions. When a filename contains `&`, wrap it in quotes, as in `g++ -std=c++17 "STORE&SEARCH.cpp" -o search`.

## Exercise index

| Topic | Exercises |
| --- | --- |
| Function templates | [Find the maximum](TEMPLATES-P1.cpp) · [Bubble sort](TEMPLATES-P2.cpp) · [Swap by reference](TEMPLATES-P3.cpp) |
| Class templates | [Add two matrices](TEMPLATES-P4.cpp) · [Insert and delete array elements](TEMPLATES-P5.cpp) |
| Operator overloading | [Add distances in feet and inches](OPPERATOR-OVL-P1.cpp) · [Compare player scores](OPPERATOR-OVL-P2.cpp) · [Deposit and withdraw funds](OPPERATOR-OVL-P3.cpp) · [Perform date arithmetic](OPPERATOR-OVL-P4.cpp) · [Combine arrays of marks](OVERLOADED-ARRAY.cpp) |
| Inheritance | [Calculate student grades](SINGLE&MULT-INH-P1.cpp) · [Calculate employee pay](SINGLE&MULTI-INH-P2.cpp) · [Price refrigerated cargo](MULTI&HIER-INH-P1.cpp) · [Trace the teaching-assistant diamond](UNIVERSITY-SYSTEM.cpp) |
| Virtual functions and friends | [Calculate road, air, and sea shipping costs](VIRTUAL&FRND-FUNC-P1.cpp) · [Check scholarships with a friend function](VIRTUAL&FRND-FUNC-P2.cpp) · [Read a private balance with a friend class](VIRTUAL&FRND-FUNC-P3.cpp) |
| Strings | [Count and adjust spaces](STRINGS-P1.cpp) · [Count vowels and words, then find a keyword](STRINGS-P2.cpp) |
| Text files | [Store and search integers](STORE&SEARCH.cpp) · [Store and sort names](STORE&SORT.cpp) |
| Binary files | [Save and retrieve employee records](STORE&RETRIVE.cpp) · [Filter students by CGPA](STORE-ELIGIBLE.cpp) |

## Build notes

With C++17, 19 of the 23 source files compile individually as written. Four need an extra step.

- **Matrix addition.** In `TEMPLATES-P4.cpp`, remove the empty `if` block marked `Dummy condition check` in your working copy. Its condition evaluates to a matrix, which C++ cannot use as a Boolean. The preceding `m3 = m1.add(m2)` already computes the sum.
- **Student grades.** The file includes two versions of `Student`, `Result`, and `main()`. Copy either complete version into its own file before compiling.
- **Employee pay.** Compile the implementation beginning at `#include <iostream>`. The introductory `getData()` snippet calls a member function outside its class.
- **University system.** Use this file as a class-design exercise. It sketches how `Student` and `Employee` can share a virtual `Person` base when both are parents of `TeachingAssistant`. To run it, complete the class definitions and add a `main()`.

The file-handling exercises write to the current working directory. Later runs overwrite their data files, including `names.txt`, `integers.txt`, and `eligible.dat`.
