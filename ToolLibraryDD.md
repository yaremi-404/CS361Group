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


# Data Model  


# Interfaces


# Invariants 


# Failure Modes


