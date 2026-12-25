# Design Documentation

## Class Diagram

```mermaid
classDiagram
    BankAccount <|-- SavingsAccount
    class BankAccount {
        +name
        +account_number
        #_balance
        +transactions
        +balance
        +__init__(name, account_number, balance)
        +display_details()
        +deposit(amount)
        +withdraw(amount)
        +show_history()
    }
    class SavingsAccount {
        +MIN_BALANCE = 500
        +withdraw(amount)
    }
```

## Design

- **BankAccount** stores account details, balance and transaction history.
- **SavingsAccount** inherits from BankAccount and overrides `withdraw()` to keep a minimum balance of 500.
- **Encapsulation:** the balance is stored in `_balance` and read through the `balance` property.
- **get_amount()** repeats the prompt until a number is entered.
- **Menu loop** creates one savings account and handles deposit, withdrawal, history and exit.
- **Validation** rejects an initial balance below 500, non-positive amounts, and withdrawals that leave less than 500.
