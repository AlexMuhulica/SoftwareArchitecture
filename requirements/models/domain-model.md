# Domain Model: SplitSync

The domain model describes the **real-world concepts** of shared expense splitting and how they relate. It shows what SplitSync is about, not how it is built: there are no technical components, databases or sync mechanisms in this model.

- Source of truth: [`domain-model.mmd`](domain-model.mmd) (Mermaid class diagram, open in [mermaid.live](https://mermaid.live)). The diagram below is a copy for reading on GitHub.
- Exported diagram: [`domain-model.pdf`](domain-model.pdf)

**Derived from:** the PIBA problem statement and scope (RS-03), common cost splitting practice (RS-06), existing apps (RS-01), currency codes (RS-06), stakeholder concerns (SH-04 to SH-07) and the goal model.

## Class diagram

```mermaid
classDiagram
  direction LR

  class User {
    name : String
    email : String [0..1]
  }

  class Group {
    name : String
    currency : CurrencyCode
    createdAt : DateTime
  }

  class Membership {
    role : Role
    joinedAt : DateTime
    leftAt : DateTime [0..1]
    /balance : Decimal
  }

  class Expense {
    description : String
    amount : Decimal
    date : Date
    splitMethod : SplitMethod
  }

  class Share {
    amount : Decimal
    percentage : Decimal [0..1]
  }

  class Settlement {
    amount : Decimal
    date : Date
  }

  class ExpenseChange {
    changedAt : DateTime
    summary : String
  }

  class Role {
    <<enumeration>>
    MEMBER
    ORGANIZER
  }

  class SplitMethod {
    <<enumeration>>
    EQUAL
    PERCENTAGE
    EXACT_AMOUNTS
  }

  User "1" -- "0..*" Membership : has
  Group "1" *-- "1..*" Membership : consists of
  Group "1" *-- "0..*" Expense : contains
  Group "1" *-- "0..*" Settlement : contains
  Expense "0..*" -- "1" Membership : paid by
  Expense "1" *-- "1..*" Share : split into
  Share "0..*" -- "1" Membership : owed by
  Settlement "0..*" -- "1" Membership : paid by
  Settlement "0..*" -- "1" Membership : paid to
  Expense "1" *-- "0..*" ExpenseChange : history
  ExpenseChange "0..*" -- "1" Membership : made by
```

## Modelling choices

- **Membership as its own class:** a user can be in many groups and has a different role and balance in each one. Expenses, shares, settlements and changes therefore refer to a *membership*, not directly to a user.
- **Composition (filled diamond):** memberships, expenses, settlements, shares and expense changes only exist as part of their group or expense. Deleting a group removes them.
- **Plain associations, no arrowheads:** this is a conceptual model, so it does not decide which object "knows" which. Role names (paid by, owed by, paid to, made by) explain each link.
- **One currency per group:** all amounts in a group use the group's currency (ISO 4217 code, RS-06). Multi-currency support is out of scope according to the PIBA (RS-03).
- **Derived balance (`/balance`):** nobody enters a balance. It is calculated from expenses, shares and settlements (see C5).
- **Members who leave stay in the model:** leaving sets `leftAt` instead of deleting the membership, so past expenses and the change history stay correct.
- **Email is optional (`[0..1]`):** casual users (SH-06) may join without an account (goal model, T1.2).
- **Provisional is a state, not a class:** whether an expense is still provisional (see glossary) is a property users need to see (goal model, T3.2). How it is tracked is a design decision for the architecture.

## Constraints

| ID | Constraint |
|---|---|
| C1 | The shares of an expense add up exactly to the expense amount. |
| C2 | If an amount cannot be divided exactly (e.g. 10.00 EUR split three ways), the remaining cent is added to one of the shares so that C1 still holds. |
| C3 | For split method PERCENTAGE, every share has a percentage and all percentages of an expense add up to 100. For the other methods, `percentage` is empty. |
| C4 | The payer of an expense and every member owing a share belong to the same group as the expense. |
| C5 | Balance of a member = expenses they paid − shares they owe + settlements they paid − settlements they received. A positive balance means others owe them money. |
| C6 | The balances of all members of a group add up to zero. (Follows from C1 and C5.) |
| C7 | A settlement is paid by and paid to two **different** members of the same group. |
| C8 | Expense, share and settlement amounts are greater than zero and use the currency of their group. |
| C9 | Every group has at least one active member with the role ORGANIZER. |
| C10 | A member can only leave a group when their balance in that group is zero. |

## Glossary

| Term | Definition |
|---|---|
| **User** | A person using SplitSync. May take part in several groups. |
| **Group** | A set of people who share costs, e.g. a shared flat or a trip. |
| **Member** | A user who belongs to a group. Modelled as a *Membership*. |
| **Organizer** | A member with the role ORGANIZER, who creates the group and manages its members (SH-05). |
| **Casual User** | A member who rarely uses the app and may join via an invite link without an account (SH-06). |
| **Expense** | A cost paid by one member on behalf of the group, e.g. groceries or a hotel bill. |
| **Payer** | The member who paid an expense. |
| **Share** | The part of an expense that one member owes. |
| **Split Method** | The rule used to divide an expense into shares: equally, by percentage, or by exact amounts. |
| **Group Currency** | The single currency used for all amounts in a group, as an ISO 4217 code, e.g. EUR. |
| **Balance** | How much a member is owed (positive) or owes (negative) in a group, calculated from expenses, shares and settlements. |
| **Settlement** | A payment from one member to another to reduce a debt. The money itself is transferred outside SplitSync. |
| **Settling Up** | Paying settlements until all balances in a group are zero. |
| **Provisional Expense** | An expense or change that is recorded on a member's device but not yet confirmed for the whole group, so balances based on it may still change. |
| **Expense Change** | A record of who changed an expense, when, and what was changed. |
| **Conflicting Edits** | Two or more members changing the same expense in different ways before they have seen each other's change. |
| **Offline** | Using SplitSync on a device without an internet connection. |
| **Leaving a Group** | A member stops taking part in a group. Their past expenses and changes remain visible. |
