# Design Documentation

## Class Diagram
```mermaid
classDiagram
    class Account {
        -account_number
        -holder_name
        -balance
        -transactions
        +deposit(amount)
        +withdraw(amount)
        +show_history()
    }
    class Bank {
        -accounts
        +create_account(name)
        +find_account(number)
    }
    Bank "1" --> "*" Account
```

## Design
- **Account** stores account details, balance and transaction history.
- **Bank** creates and finds accounts.
- **Input validation** rejects invalid amounts and withdrawals above the balance.
