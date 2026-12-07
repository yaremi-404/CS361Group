### Kate and Yaremi 
### Software Engineering 1
### Fall 2026
### Week 10 Project  
-----------
# Overview
The tool library is meant to allow patrons to borrow, and reserve tools the same way one does when reserving/booking a book from the library. The system tracks inventory, loans, waitlists, tool conditions, and patron elegibility.

# Actors 
### Patron
- search tools
- reserve tools
- Check availability
- renew loans
- join waitlists

### Clerk
- Check in/out tools
- Issue library cards
- Inspect tools

### Cataloger
- Perform same duties as Clerk
- Add/Remove/Edit inventory

### Manager
- Perform all Cataloger duties
- Manage Employee accounts and roles
- View reports

# Goals/Non-Goals  
## Goals
- Track tool inventory and availability
- Manage tool loans and returns
- Support wait lists and loan renewals
- Record tool condition after returns
- Support employee role-based permissions

## Non-Goals
- Online payment processing
- Book loan management
- Building a replacement card verification system
- Repair management workflows
- Purchasing or procurement functions
- Multi-location operations at launch

# Constraints  
- Only adult residents with valid library cards may borrow tools.
- Patrons may have a maximum of five active tool loans.
- Returned tools must be inspected before becoming available again.
- Existing card verification must be used.

# Assumptions  
- The library card verification API is reliable and available.
- Patrons already possess library cards before borrowing tools.
- Initial inventory will be imported from an existing spreadsheet.
- Only one lending location will be active during initial deployment.

# Non-Functional Requirements  
## Performance
- Search results should be returned within a few seconds.
- Check-in and check-out transactions should complete quickly for staff.

## Reliability
- Loan and inventory records must be stored accurately.
- Data must persist between system sessions.

## Security
- Employee actions require authenticated accounts.
- Role permissions restrict access to administrative features.

## Maintainability
- The system should support future expansion to multiple locations.
- Components should be modular to simplify updates and maintenance.

## Usability
- Patrons should be able to locate tools with minimal navigation.
- Staff workflows should support efficient check-in and check-out processing.
-----
# Component Diagram and Description  

```mermaid
flowchart LR
    subgraph Clients
        PUI["Patron Web UI"]
        SUI["Staff Web UI<br/>(circulation, cataloging, admin)"]
    end

    subgraph Server["Application Server"]
        API["API Layer<br/>(routing, session and role checks)"]
        AUTH["Auth and Roles"]
        CAT["Catalog and Inventory"]
        CIRC["Circulation"]
        HLD["Holds and Waitlist"]
        INSP["Inspection"]
        ELIG["Eligibility Adapter"]
        NOTE["Notifications"]
        REP["Reporting"]
        IMP["Inventory Import"]
        JOBS["Scheduled Jobs"]
    end

    DB[("Relational Database")]
    CARD["Library Card Verification API<br/>(existing, external)"]
    MAIL["Email Server<br/>(external)"]

    PUI --> API
    SUI --> API
    API --> AUTH
    API --> CAT
    API --> CIRC
    API --> HLD
    API --> INSP
    API --> REP
    API --> IMP
    CIRC --> ELIG
    HLD --> ELIG
    AUTH --> ELIG
    ELIG --> CARD
    CIRC --> HLD
    INSP --> HLD
    HLD --> NOTE
    JOBS --> HLD
    JOBS --> CIRC
    NOTE --> MAIL
    IMP --> CAT
    AUTH --> DB
    CAT --> DB
    CIRC --> DB
    HLD --> DB
    INSP --> DB
    REP --> DB
```
| Component | Responsibility |
|---|---|
| Patron Web UI | Search tools, view availability, place/cancel holds, view and renew loans. |
| Staff Web UI | Check-out, check-in, inspection, patron registration, catalog editing, employee management, reports. Screens shown depend on role. |
| API Layer | Single entry point for both UIs. Validates input, checks the session, and enforces role permissions before calling a service. |
| Auth and Roles | Employee login (username + password hash), patron login (card number, checked through the Eligibility Adapter), sessions, role hierarchy Clerk < Cataloger < Manager. |
| Catalog and Inventory | Tool types, physical tool items, locations, search, availability counts. |
| Circulation | Check-out, check-in, renewals. Enforces the 5-loan limit and eligibility. |
| Holds and Waitlist | Reservations and FIFO waitlists per tool type. Assigns a returned/inspected item to the next patron in line and expires unclaimed holds. |
| Inspection | Records condition after every return. Only a passed inspection releases an item. |
| Eligibility Adapter | The only component that calls the external card verification API. Normalizes its response to `valid`, `adult`, `resident`. Applies timeouts and retries. |
| Notifications | Emails patrons when a hold is ready or about to expire, and when a loan is nearly due. Retries failed sends. |
| Reporting | Read-only queries for managers: loans, overdue items, inventory status, condition history, waitlist demand. |
| Inventory Import | One-time (and repeatable) import of the existing inventory spreadsheet as CSV. |
| Scheduled Jobs | Daily: flag overdue loans, expire unclaimed holds, send due-date reminders. |
| Relational Database | Persistent store for all records. All multi-row changes run in one transaction. |

Every inventory record carries a `location_id`, so adding locations later needs data, not a redesign.

# Data Model  
```mermaid
erDiagram
    LOCATION ||--o{ TOOL_ITEM : stocks
    TOOL_TYPE ||--o{ TOOL_ITEM : "has copies"
    PATRON ||--o{ LOAN : borrows
    TOOL_ITEM ||--o{ LOAN : "loaned in"
    PATRON ||--o{ HOLD : places
    TOOL_TYPE ||--o{ HOLD : "requested in"
    TOOL_ITEM |o--o{ HOLD : "set aside for"
    TOOL_ITEM ||--o{ INSPECTION : "inspected in"
    LOAN |o--o| INSPECTION : "followed by"
    EMPLOYEE ||--o{ LOAN : processes
    EMPLOYEE ||--o{ INSPECTION : performs

    LOCATION {
        int location_id PK
        string name
        string address
        bool active
    }
    TOOL_TYPE {
        int tool_type_id PK
        string name
        string category
        string description
        int loan_period_days
        int max_renewals
        bool active
    }
    TOOL_ITEM {
        int item_id PK
        int tool_type_id FK
        int location_id FK
        string barcode UK
        string condition "GOOD, FAIR, POOR"
        string status "see state diagram"
        datetime added_at
    }
    PATRON {
        int patron_id PK
        string card_number UK
        string name
        string email
        string phone
        datetime last_verified_at
        string status "ACTIVE, SUSPENDED"
    }
    EMPLOYEE {
        int employee_id PK
        string username UK
        string password_hash
        string name
        string role "CLERK, CATALOGER, MANAGER"
        bool active
    }
    LOAN {
        int loan_id PK
        int item_id FK
        int patron_id FK
        int checked_out_by FK
        int checked_in_by FK "null until returned"
        datetime checked_out_at
        datetime due_at
        datetime returned_at "null while active"
        int renewal_count
    }
    HOLD {
        int hold_id PK
        int patron_id FK
        int tool_type_id FK
        int item_id FK "null while WAITING"
        string status "WAITING, READY, FULFILLED, CANCELLED, EXPIRED"
        datetime created_at "sets waitlist order"
        datetime ready_at
        datetime expires_at
    }
    INSPECTION {
        int inspection_id PK
        int item_id FK
        int loan_id FK "null if not after a return"
        int employee_id FK
        datetime inspected_at
        string condition "GOOD, FAIR, POOR"
        string result "PASS, FAIL"
        string notes
    }
    AUDIT_LOG {
        int audit_id PK
        string actor_type "PATRON, EMPLOYEE, SYSTEM"
        int actor_id
        string action
        string entity
        int entity_id
        datetime at
        string details
    }
    
```


# Interfaces


# Invariants 


# Failure Modes
