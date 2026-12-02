# CPP Module 00

> The first C++ module from the 42 Common Core.
> This project introduces the fundamentals of C++98: classes, objects, member functions, namespaces, streams, initialization lists and basic OOP concepts.

---

## 📘 The Book: C00

All my notes for this module are collected in one bilingual book (Arabic + English) that explains every concept from scratch, with working examples, summaries and exercises with answers.

**[Open the book (rendered)](https://htmlpreview.github.io/?https://github.com/RaneemAlhorany/CPP_Module_00/blob/main/C00.html)** · [Source file: `C00.html`](./C00.html)

> Tip: download `C00.html` and open it in any browser to read it offline.

| | |
|---|---|
| Chapters | 18 + glossary + quick reference |
| Code examples | 106, all compiled with `-Wall -Wextra -Werror -std=c++98` |
| Exercises | 20, with answers |
| Languages | Arabic, English, or both side by side (toggle at the top) |

**What's inside:**

1. **Getting started:** language basics, `#include`, standard streams, namespaces, string tools, references, pointers and memory
2. **Object-oriented programming:** classes, constructors, destructor, encapsulation, const and static members, header files
3. **Time and date:** timestamps, `time_t`, `struct tm` and `strftime`
4. **Building:** the Makefile, and a final project that combines everything

---

## About

CPP00 is the first project of the C++ modules at 42 School.

The goal is to move from procedural programming in C to Object-Oriented Programming using C++98.

During this module I learned:

- C++ compilation
- Namespaces
- Classes and Objects
- Member Functions
- Constructors
- Encapsulation
- stdio Streams
- Initialization
- Formatting Output
- C++98 compilation flags

---

## Project Structure

```
CPP_Module_00/
│
├── c00/
│   ├── ex00/          # Megaphone
│   ├── ex01/          # My Awesome PhoneBook
│   └── ex02/          # Account Management System (bonus)
│
├── c00 summary/       # my concept notes (.cpp files + Makefile template)
├── C00.html           # the book built from these notes
└── README.md
```

Each exercise is independent and has its own Makefile.

---

## Compilation

Inside any exercise folder:

```bash
make
```

### Compilation Flags

```bash
-Wall -Wextra -Werror -std=c++98
```

---

## Exercises

| Exercise | Description |
|-----------|-------------|
| ex00 | Megaphone |
| ex01 | My Awesome PhoneBook |
| ex02 (Bonus) | Account Management System |

---

## Concepts Covered

- Classes
- Objects
- Member Functions
- Constructors
- Encapsulation
- Namespaces
- std::string
- std::cin
- std::cout
- std::getline()
- Formatting output with iomanip
- C++98 standard

---

## 📖 Learning Objectives

By completing this module I gained experience with:

- Designing classes
- Separating interface (.hpp) from implementation (.cpp)
- Managing object creation
- Basic Object-Oriented Programming
- Working with streams
- Writing clean C++98 code

---

## ⭐ Bonus

The bonus exercise extends the module by implementing an **Account Management System** that simulates banking operations using static class members.

### Concepts Practiced

- Static attributes
- Static member functions
- Object creation and destruction
- Constructors & Destructors
- Class-wide statistics
- Timestamp generation
- Formatted output
- C++98 coding standards

This exercise strengthened my understanding of how static data and member functions are shared between all instances of a class and how object lifecycle events can be tracked.

---

## 🏫 School

This project is part of the **42 Common Core** curriculum.

---

## 👤 Author

**Dracula**

GitHub: https://github.com/RaneemAlhorany
