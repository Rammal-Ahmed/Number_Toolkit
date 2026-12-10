# Number Toolkit

A small Python command-line project that takes a number from the user and shows its square, its square root, and a random number between 1 and 10.

I built this as part of my Python practice to get comfortable with the `math` and `random` modules, lambda functions, and basic input handling.

## What it does

- Asks the user for a number
- Calculates the square using a lambda function
- Shows the square root, only when the number is non-negative
- Generates a random integer between 1 and 10
- Handles invalid input without crashing

## Concepts practiced

- `math` module (`sqrt`)
- `random` module (`randint`)
- Lambda functions
- `try` / `except` / `else`
- Conditional statements
- Formatted strings (f-strings)

## How to run

```bash
python number_toolkit.py
```

Requires Python 3.6 or later. No external libraries needed.

## Example

```
Enter a number: 10

----- Results -----
Number           : 10
Square           : 100
Square Root      : 3.1623
Random (1 to 10) : 7
-------------------
```

Negative numbers are handled too:

```
Enter a number: -4

----- Results -----
Number           : -4
Square           : 16
Square Root      : Not available for negative numbers
Random (1 to 10) : 3
-------------------
```

## Project structure

```
number-toolkit-python/
├── number_toolkit.py
└── README.md
```

## Author

**Rammal Ahmed**
Dynamics 365 Developer | UI/UX Designer | Graphic Illustrator
Currently learning AI data science and Python analytics.
