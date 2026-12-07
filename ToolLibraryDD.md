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
**Key modeling decisions**

- **Tool type vs. tool item.** A `TOOL_TYPE` is a catalog entry ("Cordless Drill"). A `TOOL_ITEM` is one physical copy with its own barcode. Patrons search and reserve types; staff check out items.
- **Holds cover both reservations and waitlists.** A hold is `WAITING` while the patron is in line and `READY` once a specific item is set aside for them.
- **Loan status is derived.** A loan is active when `returned_at` is null and overdue when it is active and `due_at` has passed. No separate status column to drift out of sync.
- **Loan period and renewal limit live on the tool type**, so they can differ per tool (values pending from client).
- **Nothing with history is hard-deleted.** Items are set to `RETIRED`; employees and tool types are set inactive.

**Tool item status**

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE : added by Cataloger
    AVAILABLE --> ON_LOAN : checked out
    AVAILABLE --> ON_HOLD : assigned to a waiting hold
    ON_HOLD --> ON_LOAN : hold patron checks out
    ON_HOLD --> AVAILABLE : hold expired or cancelled and no one waiting
    ON_LOAN --> PENDING_INSPECTION : checked in
    PENDING_INSPECTION --> AVAILABLE : pass and no one waiting
    PENDING_INSPECTION --> ON_HOLD : pass and someone waiting
    PENDING_INSPECTION --> OUT_OF_SERVICE : fail
    OUT_OF_SERVICE --> PENDING_INSPECTION : returned to service by staff
    AVAILABLE --> RETIRED : removed by Cataloger
    OUT_OF_SERVICE --> RETIRED : removed by Cataloger
    RETIRED --> [*]
```

If a hold expires or is cancelled while others are waiting, the item stays `ON_HOLD` and is reassigned to the next hold in line.

# Interfaces

## Internal REST API

All requests and responses are JSON. Staff endpoints need an employee session; patron endpoints need a patron session. "Min. role" means that role or higher (Clerk < Cataloger < Manager).

**Authentication**

| Method | Path | Caller | Purpose |
|---|---|---|---|
| POST | `/auth/staff/login` | Employee | Username + password. Returns session. |
| POST | `/auth/patron/login` | Patron | Card number (+ PIN if supported by card API). Returns session. |
| POST | `/auth/logout` | Any | End session. |

**Patron**

| Method | Path | Purpose |
|---|---|---|
| GET | `/tools?q=&category=&available=` | Search tool types. Returns name, category, available count, waitlist length. |
| GET | `/tools/{toolTypeId}` | Tool type details and availability. |
| POST | `/holds` `{toolTypeId}` | Reserve a tool. If a copy is available it becomes `READY`; otherwise the patron joins the waitlist (`WAITING`). |
| GET | `/me/holds` | Patron's holds with waitlist position. |
| DELETE | `/holds/{holdId}` | Cancel own hold. |
| GET | `/me/loans` | Active loans and due dates. |
| POST | `/loans/{loanId}/renew` | Renew own loan. Denied if the renewal limit is reached, the loan is overdue, the patron is no longer eligible, or someone is waiting for that tool type and no other copy is available. |

**Staff**

| Method | Path | Min. role | Purpose |
|---|---|---|---|
| POST | `/patrons` `{cardNumber, email, phone}` | Clerk | Register a card holder for tool borrowing (card verified via API). |
| GET | `/patrons/{cardNumber}` | Clerk | Patron account, loans, holds. |
| POST | `/loans` `{cardNumber, itemBarcode}` | Clerk | Check out. Returns loan with `due_at`. |
| POST | `/returns` `{itemBarcode}` | Clerk | Check in. Closes loan; item goes to `PENDING_INSPECTION`. |
| POST | `/loans/{loanId}/renew` | Clerk | Renew on a patron's behalf (same rules). |
| GET | `/inspections/pending` | Clerk | Items awaiting inspection. |
| POST | `/inspections` `{itemBarcode, condition, result, notes}` | Clerk | Record inspection; releases or pulls the item. |
| POST | `/tool-types` | Cataloger | Add tool type. |
| PATCH | `/tool-types/{id}` | Cataloger | Edit tool type, loan period, renewal limit. |
| POST | `/items` `{toolTypeId, barcode, locationId, condition}` | Cataloger | Add physical item. |
| PATCH | `/items/{id}` | Cataloger | Edit item; set `OUT_OF_SERVICE`, `RETIRED`, or return to service. |
| POST | `/imports` (CSV upload) | Cataloger | Import inventory spreadsheet. |
| POST | `/employees` | Manager | Create employee account and role. |
| PATCH | `/employees/{id}` | Manager | Change role, deactivate, reset password. |
| GET | `/reports/{loans, overdue, inventory, condition, demand}` | Manager | Reports with date and location filters. |

**Errors**

Errors return an HTTP status and a machine-readable code:

| HTTP | Code | When |
|---|---|---|
| 400 | `INVALID_INPUT` | Missing or malformed fields. |
| 401 | `NOT_AUTHENTICATED` | No or expired session. |
| 403 | `FORBIDDEN` | Role not allowed, or patron acting on another patron's record. |
| 404 | `NOT_FOUND` | Unknown card, barcode, or ID. |
| 409 | `PATRON_INELIGIBLE` | Card invalid, not adult, or not resident. |
| 409 | `LOAN_LIMIT_REACHED` | Patron already has 5 active loans. |
| 409 | `ITEM_NOT_AVAILABLE` | Item is not `AVAILABLE`, or is `ON_HOLD` for another patron. |
| 409 | `RENEWAL_DENIED` | Any renewal rule fails (reason included). |
| 409 | `DUPLICATE_HOLD` | Patron already has an open hold on this tool type. |
| 503 | `CARD_SERVICE_UNAVAILABLE` | Card verification API timed out or failed. |

## Check-out sequence

```mermaid
sequenceDiagram
    actor Clerk
    participant UI as Staff Web UI
    participant API as Application Server
    participant Card as Card Verification API
    participant DB as Database

    Clerk->>UI: Scan library card and tool barcode
    UI->>API: POST /loans
    API->>Card: verify card number
    Card-->>API: valid, adult, resident
    API->>DB: Begin transaction, lock item row, count active loans
    alt Eligible, under 5 loans, item available or on hold for this patron
        API->>DB: Insert loan, set item ON_LOAN, fulfill hold, write audit log, commit
        API-->>UI: 201 Created with due date
    else Any check fails
        API->>DB: Roll back
        API-->>UI: Error code
    end
    UI-->>Clerk: Show result
```

## External interfaces

| Interface | Direction | Contract |
|---|---|---|
| Library Card Verification API (existing) | Outbound | Input: card number. Output used: card valid, adult, resident. Called at patron registration, login, check-out, renewal, and hold placement. 3-second timeout, one retry. |
| Email server (SMTP) | Outbound | Hold ready, hold expiring, loan due soon. |
| Inventory spreadsheet (CSV) | Inbound | Columns: `barcode, tool_name, category, description, condition`. One row per physical item; rows with the same `tool_name` share a tool type. |

# Invariants

1. A patron has at most **5** active loans (`returned_at` is null).
2. A loan is created only if the card verification API confirms, at check-out time, that the card is valid and the holder is an adult resident.
3. A tool item has at most one active loan. Item status is `ON_LOAN` if and only if it has an active loan.
4. A checked-in item is always `PENDING_INSPECTION`. Only an inspection with result `PASS` moves it to `AVAILABLE` or `ON_HOLD`.
5. An item that is `ON_HOLD` belongs to exactly one `READY` hold, and only that hold's patron can check it out.
6. Waitlists are first in, first out per tool type, ordered by `HOLD.created_at`.
7. A patron has at most one open (`WAITING` or `READY`) hold per tool type.
8. `LOAN.renewal_count` never exceeds `TOOL_TYPE.max_renewals`.
9. `due_at > checked_out_at`, and `returned_at >= checked_out_at` when set.
10. Every employee action comes from an authenticated, active employee whose role allows it.
11. At least one active Manager account always exists.
12. Every tool item belongs to exactly one location and one tool type.
13. Records with loan, hold, or inspection history are never hard-deleted.
14. Every change to a loan, item status, hold, or employee role is committed in the same transaction as its audit log entry.

# Failure Modes

 Failure | Detection | Handling |
|---|---|---|
| Card verification API down or slow | Timeout or error after one retry | Fail closed: check-outs, renewals, new holds, and patron logins are refused with `CARD_SERVICE_UNAVAILABLE`. Search, check-ins, and inspections keep working. Staff UI shows the outage. |
| Database unavailable | Connection errors | Return 503. Transactions guarantee no partial loans or status changes. |
| Two staff check out the same item at once | Row lock on the item / unique active loan per item | First transaction wins; second gets `ITEM_NOT_AVAILABLE`. |
| Two patrons claim the last copy | Same row lock on hold assignment | One gets `READY`, the other is placed on the waitlist. |
| Barcode not found or unreadable | 404 from API | Clerk searches the catalog manually and enters the barcode. |
| Tool returned damaged | Inspection result `FAIL` | Item goes to `OUT_OF_SERVICE`; waiting holds stay in line for the next good copy. Repairs happen outside the system. |
| Tool not returned on time | Daily overdue job | Shown on patron account and overdue report; still counts toward the 5-loan limit; renewal blocked. |
| Hold not picked up | Daily job finds `expires_at` passed | Hold becomes `EXPIRED`; item goes to the next waiting patron or back to `AVAILABLE`. |
| Notification email fails | SMTP error | Retried with backoff and logged. Hold status is still visible in the patron's account. |
| Patron loses eligibility (card expired, moved) | Card check at next check-out, renewal, or hold | New loans, renewals, and new holds are refused. Existing loans stay open until returned. |
| Repeated failed staff logins | Failed attempt counter | Account locked after 5 failures until a Manager unlocks it. All attempts logged. |
| Bad rows in inventory import | Validation pass before writing | Whole import rejected with a per-row error report, so inventory is never half-imported. |
| Item lost or stolen | Staff report / long-overdue loan | Cataloger marks it `RETIRED` with a note; loan history is kept. |

# Open Questions for Client

- What loan period and renewal limit should each tool type have?
- Do `READY` holds count toward the 5-loan limit? Is there a separate hold limit?
- How many days should a `READY` hold be kept before it expires?
- Should overdue loans block new check-outs?
- Does the card verification API support patron PINs for online login?
- Does "issue library cards" mean registering existing cards for tool borrowing, or creating new cards?
- Is email enough for notifications, or is SMS needed?
