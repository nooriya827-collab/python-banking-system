# Design Documentation

## Class Diagram
```mermaid
classDiagram
    class BankAccount {
        +name
        +account_number
        +balance
        +transactions
        +__init__(name, account_number, balance)
        +display_details()
        +deposit(amount)
        +withdraw(amount)
        +show_history()
    }
```

## Design
- **BankAccount** stores account details, balance and transaction history.
- **get_amount()** repeats the prompt until a number is entered.
- **Menu loop** creates one account and handles deposit, withdrawal, history and exit.
- **Validation** rejects a negative initial balance, non-positive amounts and withdrawals above the balance.
