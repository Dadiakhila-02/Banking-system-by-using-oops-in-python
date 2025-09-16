🏦OOPS BANKING SYSTEM -PYTHON

This project is a Python implementation of a simple banking system using Object-Oriented Programming (OOP).
It supports Savings Accounts and Current Accounts with operations like deposit, withdraw, balance check, interest addition, and overdraft handling.

📌 Features

Create Savings and Current Accounts

Deposit & Withdraw money

Balance checking

Interest calculation (Savings)

Overdraft handling (Current, up to -5000)

Data security using private variables

🛠️ Classes & Concepts

BankAccount (Base Class)

Private balance (__balance)

Methods: deposit(), withdraw(), get_balance()

SavingsAccount (Derived Class)

Inherits from BankAccount

Method: add_interest() (5% interest)

CurrentAccount (Derived Class)

Inherits from BankAccount

Allows overdraft up to -5000

Overrides withdraw()

✨ Concepts Used:
Encapsulation
Inheritance
Polymorphism

✅ Benefits

Reusable code (easy to add Loan, FD, etc.)

Secure balance handling (private variables)

Flexible business rules (interest, overdraft)

Foundation for real-world banking apps📝 How to Use

Clone the repo:

https://github.com/Dadiakhila-02/Banking-system-by-using-oops-in-python/new/main?filename=README.md

Open the notebook:

jupyter notebook OOPS Banking system.ipynb

Run the code cells to test deposits, withdrawals, interest, and overdraft.

Open the PPT (BANKING SYSTEM .pptx) to view the project presentation.

👨‍💻 Author

Dadi Akhila Passionate about OOPS & Real-World Applications.
