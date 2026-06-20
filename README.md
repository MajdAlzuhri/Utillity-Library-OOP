# 📌 Utility Helper Class
C++ | Object-Oriented Programming | Helper Functions | Randomization & Data Utilities

---

## 📖 Introduction

This project demonstrates how to build a reusable **Utility Helper Class** in C++ that centralizes commonly used operations into a single place.

Instead of rewriting helper functions throughout multiple projects, this class provides a collection of ready-to-use utilities for random number generation, random strings, key generation, encryption, array manipulation, swapping, and number-to-text conversion.

The goal is not just convenience —
but learning how to design reusable software components that can be shared across many applications.

---

## 🎯 Project Goals

- Create a reusable utility library
- Centralize common helper functions
- Generate random numbers, words, and keys
- Support basic encryption and decryption
- Simplify array manipulation operations
- Convert numbers into English text
- Apply Object-Oriented Programming principles
- Improve code reusability and maintainability

---

## 🧠 Core Concepts Applied

- Object-Oriented Programming (OOP)
- Static Methods
- Enumerations (Enums)
- Random Number Generation
- String Manipulation
- Array Operations
- Function Overloading
- Reusability
- Modular Design
- Utility Class Pattern

---

## 🏗 Class Design Philosophy

This class is designed as a centralized utility toolkit.

✔ All methods are static and can be called directly

✔ No object creation is required

✔ Functions are grouped by responsibility

✔ Common logic is written once and reused everywhere

The design emphasizes:

- Reusability
- Simplicity
- Maintainability
- Separation of Concerns

Instead of scattering helper functions across projects, everything is organized into one reusable class.

---

## 🧩 Implemented Features

### 🔹 Randomization

- Srand
- RandomNumber
- GetRandomCharacter
- GenerateWord
- GenerateKey
- GenerateKeys

---

### 🔹 Array Utilities

- FillArrayWithRandomNumbers
- FillArrayWithRandomWords
- FillArrayWithRandomKeys
- ShuffleArray (Integer Array)
- ShuffleArray (String Array)

---

### 🔹 Swap Operations

- Swap(int)
- Swap(double)
- Swap(bool)
- Swap(char)
- Swap(string)
- Swap(clsDate)

---

### 🔹 Text Utilities

- EncryptText
- DecryptText
- NumberToText
- Tabs

---

### 🔹 Key Generation

Generate keys in the format:

XXXX-XXXX-XXXX-XXXX

Example:

ABCD-EFGH-IJKL-MNOP

---

## 🧪 Example Usage

### Generate Random Number

```cpp
cout << clsUtil::RandomNumber(1, 100);
```

---

### Generate Random Word

```cpp
cout << clsUtil::GenerateWord(clsUtil::CapitalLetter, 8);
```

Output Example:

```text
QWERTYUI
```

---

### Generate Random Key

```cpp
cout << clsUtil::GenerateKey();
```

Output Example:

```text
ABCD-EFGH-IJKL-MNOP
```

---

### Encrypt Text

```cpp
string Text = "Hello";

Text = clsUtil::EncryptText(Text);
```

---

### Decrypt Text

```cpp
Text = clsUtil::DecryptText(Text);
```

---

### Convert Number To Text

```cpp
cout << clsUtil::NumberToText(1250);
```

Output:

```text
One Thousand Two Hundreds Fifty
```

---

## 🧠 What This Project Teaches

By implementing this utility class, you gain understanding of:

- Designing reusable helper libraries
- Random data generation techniques
- Function overloading
- String processing
- Basic encryption concepts
- Utility class architecture
- Writing maintainable code

This shifts your mindset from:

Writing helper functions repeatedly

to

Building reusable software components

---

## ⚖ Utility Class vs Repeated Code

| Aspect | Utility Class | Repeated Functions |
|----------|----------|----------|
| Reusability | High | Low |
| Maintenance | Easy | Difficult |
| Organization | Centralized | Scattered |
| Scalability | High | Limited |
| Readability | Better | Poorer |

A utility class improves project structure and reduces duplication.

---

## 🔄 Architectural Pattern Used

This project follows the Utility Class Pattern:

- Static methods only
- No object instantiation required
- Shared functionality grouped together
- Reusable across multiple projects

### Examples

- GenerateKey() → uses GenerateWord()
- GenerateWord() → uses GetRandomCharacter()
- GetRandomCharacter() → uses RandomNumber()
- ShuffleArray() → uses Swap()

Programming is treated like building reusable toolkits 🧰

---

## 🛠 Technologies

- C++
- Object-Oriented Programming
- Static Methods
- Enumerations (Enums)
- String Manipulation
- Random Number Generation
- Function Overloading
- Modular Software Design
