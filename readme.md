# Expense Tracker (Python)

A simple command-line Expense Tracker built in Python. This application allows users to record expenses, assign categories, and view a summary of all expenses along with the total amount spent.

## Features

* Add multiple expenses
* Assign a category to each expense
* Prevents negative expense values
* Handles invalid input gracefully
* Displays a detailed expense summary
* Calculates the total amount spent

## Technologies Used

* **Python 3**
* Basic Python Concepts:
  * Variables
  * Loops
  * Conditional Statements
  * Lists
  * Tuples
  * Exception Handling (`try-except`)
  * User Input

## How It Works

1. Run the program.
2. Enter an expense amount.
3. Enter a category for the expense.
4. Repeat until all expenses are entered.
5. Type `quit` to finish.
6. View the final expense summary and total spending.

## Example

```text
--- Expense Tracker ---

Enter Your Expense Or Enter "quit" to Exit: 25
What was this expense for? (e.g., Food, Travel): Food
Added $25.00 for 'Food' | Current Total: $25.00

Enter Your Expense Or Enter "quit" to Exit: 40
What was this expense for? (e.g., Food, Travel): Transport
Added $40.00 for 'Transport' | Current Total: $65.00

Enter Your Expense Or Enter "quit" to Exit: quit


===================================
          SUMMARY RECEIPT          
===================================
• food                : $25.00
• transport           : $400.00
-----------------------------------

By Category:
food                : $25.00
transport           : $400.00
-----------------------------------
FINAL TOTAL SPENT: $425.00
===================================
'''


```
### Error Handling

* **Rejects Negative Values:** Checks if the entered amount is less than zero and prompts the user to enter a valid amount instead of adding it to the list.
* **Detects Invalid Input:** Uses `try-except` blocks to catch non-numeric inputs (like typing words instead of numbers) so the program doesn't crash.
* **Continuous Execution:** Gracefully handles errors and continues running until the user explicitly types `quit`.

## Learning Objectives

This project demonstrates core programming concepts, including:

* Working with user input to make interactive scripts.
* Data validation to ensure the data entered matches what the program expects.
* Exception handling to gracefully catch and manage run-time errors.
* Managing collections by storing data dynamically using lists and tuples.
* Loop control by utilizing `while` loops, `break`, and `continue` statements.
* Building a simple CLI (Command Line Interface) application that formats string output for readability.

```