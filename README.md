# Python Random Password Generator

A simple console-based Random Password Generator built using Python.

## 📌 Project Description

This project is a Python-based tool that generates a random password according to the length specified by the user.

The application uses Python's built-in `random` and `string` modules to randomly select letters and numbers and create a password.

## 🎯 Features

- Allows the user to specify password length
- Generates a random password
- Uses uppercase and lowercase letters
- Uses numerical digits
- Uses Python's `random` module
- Uses Python's `string` module
- Simple console-based interface

## 🛠️ Technologies Used

- Python
- Visual Studio Code
- `random` module
- `string` module
- String Manipulation
- Loops

## ⚙️ How to Run

1. Make sure Python is installed on your computer.
2. Download or clone this repository.
3. Open the project folder in VS Code or any Python IDE.
4. Run the following command:

```bash
python password_generator.py

Enter the desired password length when asked.

💻 Sample Output
===== RANDOM PASSWORD GENERATOR =====
Enter password length: 8

Generated Password: aK7mP2xQ

Another example:

===== RANDOM PASSWORD GENERATOR =====
Enter password length: 12

Generated Password: X2mK8qP4zL1a

The generated password may be different each time because the characters are selected randomly.

📚 Learning Outcomes

Through this project, I learned:

How to import Python built-in modules
How to use the random module
How to use the string module
How to work with strings
How to use string.ascii_letters
How to use string.digits
How to select random characters using random.choice()
How to take integer input from the user
How to use loops to generate a password of a specific length

🔑 Core Concept

The main concepts of this project are Library Integration and String Manipulation.

The project uses:

import random
import string

The available characters are created using:

characters = string.ascii_letters + string.digits

A random character is selected using:

random.choice(characters)

📊 Project Status - Completed ✅

📄 Project Information

Project: Python Programming – Project 3
Project Title: Random Password Generator
Application Type: Console-Based Python Application
Programming Language: Python
Core Concepts: Library Integration and String Manipulation
Python Modules: random, string
