# Money Tracker

A personal finance tracker for one person's ING bank transactions: importing them, categorising them and seeing where the money goes each month.

## Transactions

**Transaction**:
One booking on the bank account, taken from a row of an ING CSV export.
_Avoid_: Mutation, booking, entry

**Description**:
The text ING gives a **Transaction** to say who or what it was with (the `Naam / Omschrijving` column). It is what **Rules** match against.
_Avoid_: Merchant, name, counterparty

**Counterparty IBAN**:
The account number of the other side of a **Transaction**.
_Avoid_: Counterparty (on its own), Tegenrekening

**Notes**:
The free-text details ING attaches to a **Transaction** (the `Mededelingen` column), such as card number, reference or mandate.
_Avoid_: Bank notes, memo, Mededelingen

**Income**:
Any **Transaction** where money comes into the account. It is defined by the direction of the money, not by its **Category**.
_Avoid_: Credit, bij

**Expense**:
Any **Transaction** where money leaves the account. It is defined by the direction of the money, not by its **Category**.
_Avoid_: Spending, debit, af

## Importing

**Import**:
Adding the **Transactions** from one ING CSV export to the user's data.

**Already imported**:
A row in an **Import** that matches a **Transaction** the user already has, so it is skipped rather than stored twice.
_Avoid_: Duplicate

## Categorisation

**Category**:
The kind of **Expense** or **Income** a **Transaction** is, picked from a fixed list (Food, Transport, Housing, Shopping, Entertainment, Income, Other).

**Rule**:
An instruction that assigns a **Category** to every **Transaction** whose **Description** relates to a pattern in a set way (contains, equals, starts with, ends with).
_Avoid_: Category rule, keyword

**Duplicate rule**:
A **Rule** with the same pattern and operator as another of the user's **Rules**. It is not allowed.

**Suggested rules**:
A ready-made starter set of **Rules** for common Dutch shops, which the user can add in one go.
_Avoid_: Default rules, seed rules

**Rule match**:
A **Category** that a **Rule** assigned.

**Manual override**:
A **Category** the user set by hand. **Rules** never replace it.

**Fallback category**:
The **Category** a **Transaction** gets when no **Rule** matches: Income for **Income**, Other for **Expenses**.
_Avoid_: Default category

**Uncategorised**:
A **Transaction** whose **Category** is a **Fallback category**. This depends on how the **Category** was assigned, not on which one it is: a **Transaction** the user set to Other by hand is not uncategorised.

## Open questions

- A refund counts as **Income** and doesn't lower spending in its **Category**.
- A transfer to the user's own savings account counts as an **Expense**.
