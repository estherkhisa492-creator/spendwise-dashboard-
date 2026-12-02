
# SpendWise - JavaScript Foundation

## 1. Project Description

SpendWise is a simple budget tracking application that helps users manage their money.

Users can enter their total budget and expenses. The application calculates total expenses, determines the remaining balance, and displays the results on the webpage and in the browser console.

The application uses Kenyan Shillings (KES).

## 2. Project Files

The project contains four main files:

- index.html - Contains the structure of the application.
- style.css - Contains the styling and layout.
- script.js - Contains the JavaScript functionality.
- README.md - Explains the project and the JavaScript concepts used.

## 3. JavaScript Concepts Implemented

The following JavaScript concepts were implemented:

### Variables

Variables store information used by the application.

Examples include:

- totalBudget
- expenses
- totalExpenses
- remainingBalance
- currency

The `let` keyword is used for variables whose values can change.

The `const` keyword is used for values that should not be reassigned.

### Data Types

The application uses different JavaScript data types:

- Strings: Used to store expense names and currency.
- Numbers: Used to store budgets and expense amounts.
- Arrays: Used to store multiple expenses.
- Objects: Used to store individual expense details.

### User Input

The application uses the JavaScript `prompt()` function to collect information from users.

Users provide:

1. Their total budget.
2. The number of expenses.
3. The name of each expense.
4. The amount of each expense.

The `Number()` function converts numerical input into numbers for calculations.

### Budget Calculations

The application performs calculations to determine the user's remaining balance.

The formula used is:

Remaining Balance = Total Budget - Total Expenses

The `reduce()` method is used to calculate the total expenses.

The application also calculates the percentage of the budget used.

### Functions

Functions organize the JavaScript code into reusable sections.

The project includes:

- `formatCurrency()` - Formats amounts into Kenyan Shillings.
- `calculateTotalExpenses()` - Calculates total expenses.
- `calculateRemainingBalance()` - Calculates the remaining budget.
- `collectBudgetInput()` - Collects information from users.
- `displayBudgetResults()` - Displays the calculated results.
- `processBudgetData()` - Processes budget information.

### Conditional Statements

The application uses `if`, `else if`, and `else` statements to determine whether the user is:

- Within budget.
- Over budget.
- Using the entire budget.

### DOM Manipulation

JavaScript uses `document.getElementById()` to access HTML elements and update the information displayed on the webpage.

### Event Listeners

The application uses `addEventListener()` to respond when users click the buttons.

## 4. How Calculations Are Performed

For example:

Total Budget = KES 25,000

Expenses:
- Groceries = KES 6,500
- Transport = KES 2,500
- Internet = KES 3,000

Total Expenses = KES 12,000

Remaining Balance:

25,000 - 12,000 = 13,000

Remaining Balance = KES 13,000

## 5. Displaying Results

The application displays:

- Total budget.
- Total expenses.
- Remaining balance.
- Percentage of budget used.
- Budget status.

Results are also displayed in the browser console using `console.log()`.

## 6. How to Run the Application

1. Download or clone the project repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser.
4. Click the Enter Budget Details button.
5. Enter your budget and expenses.
6. View your calculated results.

You can also click the Try Sample Data button to test the application.

## 7. Testing

The application can be tested by:

- Entering a valid budget.
- Entering multiple expenses.
- Entering zero expenses.
- Entering expenses equal to the budget.
- Entering expenses greater than the budget.
- Testing invalid input.
- Cancelling a prompt.
- Loading the sample data.

## 8. Conclusion

SpendWise demonstrates how JavaScript can transform a static webpage into an interactive application.

The project applies variables, data types, user input, calculations, functions, conditional statements, DOM manipulation, and event listeners to create a simple budgeting tool.
