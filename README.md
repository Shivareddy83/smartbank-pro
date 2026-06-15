# SmartBank Pro

A professional Banking Management System built using Python, Object-Oriented Programming (OOP), JSON-based data storage, and efficient data structures. SmartBank Pro simulates real-world banking operations including account management, secure authentication, money transfers, transaction tracking, and administrative controls.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OOP](https://img.shields.io/badge/OOP-Implemented-green)
![JSON](https://img.shields.io/badge/Database-JSON-orange)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## Overview

SmartBank Pro is a command-line banking application designed to demonstrate practical software engineering concepts through a real-world project.

The system focuses on:

- Object-Oriented Programming
- Authentication Systems
- File Handling
- JSON Data Storage
- Data Structures & Algorithms
- CRUD Operations
- Modular Software Design

All customer and transaction data is stored permanently using JSON files, allowing the application to retain data between sessions.

---

## Features

### Customer Features

- Create New Account
- Secure PIN Authentication
- Deposit Money
- Withdraw Money
- Transfer Money
- Search Account
- View Account Details
- Transaction History
- Generate Account Statements
- Interest Calculator

### Admin Features

- Admin Login
- View All Accounts
- Search Customers
- Delete Accounts
- Total Customer Statistics
- Total Bank Balance Monitoring
- Account Ranking System
- Report Generation

---

## Data Structures & Algorithms

### Dictionary (HashMap)

```python
accounts = {}
```

Used for:

- Fast Account Search
- Fast Account Creation
- Fast Balance Updates
- Fast Account Deletion

### Time Complexity

| Operation | Complexity |
|------------|------------|
| Search Account | O(1) |
| Create Account | O(1) |
| Update Balance | O(1) |
| Delete Account | O(1) |
| Account Ranking | O(n log n) |

---

## Project Structure

```text
smartbank-pro/
│
├── main.py
├── bank_system.py
├── accounts.json
├── transactions.json
├── README.md
└── requirements.txt
```

---

## Data Storage

### accounts.json

Stores:

- Account Number
- Customer Name
- PIN
- Balance

Example:

```json
{
    "1001": {
        "name": "Shiva",
        "pin": "1234",
        "balance": 5000
    }
}
```

### transactions.json

Stores:

- Deposits
- Withdrawals
- Transfers
- Transaction Logs

Example:

```json
{
    "1001": [
        {
            "type": "Deposit",
            "amount": 1000
        }
    ]
}
```

---

## Technologies Used

- Python 3
- Object-Oriented Programming (OOP)
- JSON
- File Handling
- HashMaps (Dictionary)
- Data Structures & Algorithms
- Command Line Interface (CLI)

---

## Core Concepts Implemented

### Python

- Classes
- Objects
- Constructors
- Methods
- File Handling
- Exception Handling
- Modules

### OOP

- Encapsulation
- Abstraction
- Object Creation
- Instance Variables
- Method Design

### Data Management

- JSON Serialization
- Persistent Storage
- CRUD Operations
- Transaction Tracking

---

## Sample Workflow

### Create Account

```text
Enter Name : Shiva
Create PIN : 1234

Account Created Successfully
Account Number : 1001
```

### Deposit Money

```text
Enter Account Number : 1001
Enter PIN : 1234
Enter Amount : 5000

Deposit Successful
```

### Withdraw Money

```text
Enter Account Number : 1001
Enter PIN : 1234
Enter Amount : 1000

Withdrawal Successful
```

### Transfer Money

```text
From Account : 1001
To Account : 1002
Amount : 500

Transfer Successful
```

---

## Learning Outcomes

This project helped strengthen my understanding of:

- Software Design Principles
- Object-Oriented Programming
- Data Structures
- File Handling
- Authentication Systems
- Persistent Data Storage
- Real-World Project Development
- Git & GitHub Workflow

---

## Future Enhancements

- Password Encryption
- SQLite Database Integration
- Email Notifications
- PDF Account Statements
- GUI Application
- Web Dashboard
- REST API Support
- Cloud Deployment
- Multi-User Banking Environment

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/smartbank-pro.git
```

Navigate to the project:

```bash
cd smartbank-pro
```

Run the application:

```bash
python main.py
```

---

## GitHub Topics

```text
python
oop
json
file-handling
banking-system
dsa
hashmap
cli-application
python-project
portfolio-project
```

---

## Author

### Shiva shankar reddy

Python Developer | AI & Backend Enthusiast | Building Projects and Learning Every Day

GitHub: https://github.com/YOUR_USERNAME

---

## License

This project is developed for educational, learning, and portfolio purposes.

If you found this project useful, consider giving it a ⭐ on GitHub.
