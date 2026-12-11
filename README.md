# Calculator (Dart console)

A single-file Dart console calculator: it reads two numbers and an operator from the terminal and prints the result.

![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

## What it does

- Asks for the first number, the second number, and an operator (`+`, `-`, `*`, `/`).
- Calls one of four small functions — `add`, `subtract`, `multiply`, `divide` — and prints `num1 op num2 = result`.
- Division by zero throws an exception which is caught and printed, so the program exits cleanly instead of crashing.
- An unknown operator prints "Invalid operator" and exits.

## Run locally

### Requirements

- Dart SDK installed (`dart --version`).

There is no `pubspec.yaml` here — it is one file:

```bash
git clone https://github.com/Mo123elsayed/Calculator.git
cd Calculator
dart main.dart
```

## Author

Mohamed Elsayed — Junior Flutter Developer

- Portfolio: [mo123elsayed.github.io/my-portofolio](https://mo123elsayed.github.io/my-portofolio/)
- Email: muhammed.elsayed.usc@gmail.com
