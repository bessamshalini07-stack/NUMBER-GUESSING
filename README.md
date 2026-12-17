# 🔢 Number Guessing Game Using Python

## 📌 Project Description

The Number Guessing Game is a simple and interactive command-line game developed using Python.

In this game, the computer randomly generates a secret number within a specified range. The player must guess the correct number.

After every guess, the program provides hints to help the player:

- If the guessed number is too high, the program displays **"Too High!"**.
- If the guessed number is too low, the program displays **"Too Low!"**.
- If the guessed number matches the secret number, the program displays **"Congratulations! You guessed the correct number!"**.

The game continues until the player guesses the correct number.

This project is useful for beginners to understand Python fundamentals and improve logical thinking and problem-solving skills.

---

## 🎯 Objectives

The main objectives of this project are:

- To understand Python conditional statements.
- To practice loops.
- To learn how to generate random numbers.
- To understand user input and output.
- To improve logical thinking.
- To practice comparison operators.
- To develop problem-solving skills.

---

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Module:** Random
- **Editor:** VS Code

---

## 📖 Game Rules

1. The computer randomly selects a secret number between 1 and 100.
2. The player must guess the secret number.
3. If the guessed number is smaller than the secret number, the program displays "Too Low!".
4. If the guessed number is greater than the secret number, the program displays "Too High!".
5. If the guessed number matches the secret number, the player wins.
6. The game ends when the correct number is guessed.

---

## ⚙️ How the Game Works

The program follows these steps:

### Step 1: Import Random Module

Python's random module is used to generate a random number.

### Step 2: Generate Secret Number

The computer randomly selects a number between 1 and 100.

### Step 3: Get User Input

The player enters a number as their guess.

### Step 4: Compare the Numbers

The program compares the user's guess with the computer's secret number.

It uses conditional statements:

- `if` – Checks whether the guess is correct.
- `elif` – Checks whether the guess is too low or too high.
- `else` – Handles other conditions if required.

### Step 5: Repeat the Game

A `while` loop allows the player to continue guessing until the correct number is entered.

### Step 6: Display the Result

When the player guesses correctly, the program displays a winning message.

---

## 💻 Python Concepts Used

| Python Concept | Purpose |
|---|---|
| `import random` | Imports the random module |
| `random.randint()` | Generates a random integer |
| `input()` | Accepts input from the user |
| `int()` | Converts input into an integer |
| `print()` | Displays messages |
| Variables | Store the secret number and user guess |
| `while` loop | Repeats the guessing process |
| `if` statement | Checks whether the guess is correct |
| `elif` statement | Checks whether the guess is too high or low |
| Comparison operators | Compare the secret number and guess |

---

## ▶️ How to Run the Project

Follow these steps to run the project:

1. Install Python on your computer.
2. Open VS Code.
3. Create a Python file named `number_guessing.py`.
4. Write your Python code.
5. Open the terminal.
6. Execute the following command:

```bash
python number_guessing.py
```

7. Enter your guesses.
8. Continue until you find the correct number.

---

## 🎮 Sample Output

### Example 1: Incorrect Guess

```text
Welcome to Number Guessing Game!

Guess a number between 1 and 100: 30

Too Low!

Guess a number between 1 and 100: 70

Too High!
```

### Example 2: Correct Guess

```text
Guess a number between 1 and 100: 50

Too Low!

Guess a number between 1 and 100: 60

Congratulations!

You guessed the correct number!
```

---

## 🚀 Future Improvements

The project can be improved by adding:

- Limited number of attempts.
- Score calculation.
- Difficulty levels (Easy, Medium, Hard).
- Replay option.
- Input validation.
- Hints for helping the player.
- Tracking the number of guesses.

---

## 📚 What I Learned

Through this project, I learned:

1. How to generate random numbers using Python.
2. How to use `while` loops.
3. How to implement conditional statements.
4. How to accept and process user input.
5. How to compare numbers using operators.
6. How to develop a simple interactive game.
7. How to improve logical thinking and problem-solving skills.

---

## 👩‍💻 Author

**Shalini**

Python Beginner | Aspiring Software Engineer

---

## ⭐ Conclusion

The Number Guessing Game is a beginner-friendly Python project that demonstrates the practical implementation of fundamental programming concepts.

This project helped me understand loops, conditional statements, random number generation, and comparison operators while improving my logical thinking and problem-solving abilities.
