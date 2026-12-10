<h1 align="center">🔢 Number Toolkit</h1>

<p align="center">
  A simple Python console application for square, square root and random number generation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.6%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Type-CLI%20Project-green" alt="CLI Project">
  <img src="https://img.shields.io/badge/Level-Beginner-orange" alt="Beginner">
</p>

---

## 📌 Overview

Number Toolkit takes a number from the user and shows its square, its square root (when the input is non-negative), and a random integer between 1 and 10.

It combines Python's built-in modules with a lambda function to perform basic operations in a clear and straightforward way. I built it as part of my ongoing Python practice to get comfortable with the `math` and `random` modules, lambda functions and basic input handling.

---

## ✨ Features

- 🔹 Accepts numerical input from the user
- 🔹 Calculates the square using a lambda function
- 🔹 Displays the square root for non-negative numbers
- 🔹 Handles negative numbers gracefully
- 🔹 Generates a random integer between 1 and 10
- 🔹 Handles invalid input without crashing

---

## 🧠 Concepts Covered

- Lambda functions
- User input and output
- Arithmetic operations
- Conditional statements
- Exception handling (`try` / `except` / `else`)
- Python `math` module
- Python `random` module
- Formatted strings (f-strings)

---

## 🛠️ Technologies Used

| Category    | Details              |
|-------------|----------------------|
| Language    | Python 3             |
| Modules     | `math`, `random`     |
| Environment | Command line / Terminal |

---

## 📂 Project Structure

```
number-toolkit-python/
│
├── number_toolkit.py
└── README.md
```

---

## 🚀 How to Run

**1. Clone the repository**

```bash
git clone https://github.com/Rammal-Ahmed/number-toolkit-python.git
```

**2. Move into the project folder**

```bash
cd number-toolkit-python
```

**3. Run the program**

```bash
python number_toolkit.py
```

> Requires Python 3.6 or later. No external libraries needed.

---

## 💻 Sample Output

**Positive number**

```
Enter a number: 25

----- Results -----
Number           : 25
Square           : 625
Square Root      : 5.0000
Random (1 to 10) : 7
-------------------
```

**Negative number**

```
Enter a number: -4

----- Results -----
Number           : -4
Square           : 16
Square Root      : Not available for negative numbers
Random (1 to 10) : 3
-------------------
```

**Invalid input**

```
Enter a number: abc
Invalid input. Please enter a valid number.
```

> 🎲 The random number will be different each time you run the program.

---

## 🎯 Learning Outcome

This project gave me practical experience with lambda functions, mathematical calculations, conditional logic, built-in Python modules and basic input validation.

---

## 👤 Author

**Rammal Ahmed**
Dynamics 365 Developer | UI/UX Designer | Graphic Illustrator
📚 Currently learning AI Data Science and Python Analytics

---

<p align="center">
  🌱 More projects and practical exercises coming soon.
</p>
