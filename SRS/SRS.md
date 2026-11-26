# Software Requirements Specification

**Project:** Water Refilling Station Management System
**Version:** 1.0
**Prepared by:** [Name A]
**Date:** [date]

> Replace every line that starts with "Hint:" with your own writing, then delete the hint.

## 1. Introduction

### 1.1 Purpose
Hint: In 2 to 3 sentences, say what this document is for and who will read it.

### 1.2 Scope
Hint: Say what the system does and does not do. Use the problem statement in `../Persona-and-Problem/Persona-and-Problem.md`.
It does not include online ordering, delivery tracking by GPS, or use over a network.

### 1.3 Definitions and abbreviations
Hint: Define the terms used, for example Admin, Staff, Delivery, Pending, Delivered, Balance, Paid, Unpaid, Low stock, CSV, SQLite, SRS, ERD.

### 1.4 References
- App repository and installer: https://github.com/leonardmori123-lang/WaterRefillingStation-App
- ERD and data dictionary: `../ERD/README.md`
- Persona and problem statement: `../Persona-and-Problem/Persona-and-Problem.md`

## 2. Overall description

### 2.1 Product perspective
Hint: A stand-alone Windows desktop app with a local embedded database. Describe how it replaces the paper notebook.

### 2.2 User classes
| User class | Description | Access |
|---|---|---|
| Admin | Hint: the station owner | Hint: all screens, including Users |
| Staff | Hint: a helper | Hint: all screens except Users |

### 2.3 Operating environment
Hint: Windows 10 or 11, .NET Framework 4.8, SQLite database file stored per Windows user, installed with an Inno Setup installer.

### 2.4 Constraints and assumptions
Hint: List constraints (single computer, no network sync, installer not code-signed) and assumptions (the owner has a Windows PC, basic computer skills).

## 3. Functional requirements

Write each as `FR-XXX-NN: The system shall ...`. The table shows what each module really does. Turn each row into several requirements.

| Module | What it does (facts from the app) |
|---|---|
| Login (LOG) | Admin and Staff log in with a username and password. Passwords are stored hashed. Inactive accounts cannot log in. |
| Dashboard (DSH) | Shows gallons delivered today, pending deliveries, total unpaid balance, and low-stock items, plus lists of pending deliveries and low-stock supplies. Opens the other screens. |
| Customers (CUS) | Add, update, delete, and search customers. Name and address are required. A customer with deliveries is hidden instead of deleted. |
| Deliveries (DEL) | Record gallons refilled and delivered, date, and price. The total is gallons refilled times price. Status is Pending or Delivered, with a Mark as Delivered action. Filter by status and search by customer. |
| Payments (PAY) | Record full or partial payments against a delivery. A payment cannot be more than the balance. Shows balance and Paid or Unpaid. Update and delete payments. |
| Supplies (SUP) | Manage supply items with current and minimum stock. Items at or below the minimum are marked Low. |
| Reports (REP) | Six reports (Deliveries, Daily Summary, Sales by Customer, Payments Received, Unpaid Balances, Supplies Stock), filtered by date where it applies, with CSV export. |
| Users (USR) | Admin only. Create staff or admin accounts, reset passwords, activate or deactivate, and delete. Cannot delete or deactivate yourself, and at least one active Admin must remain. |
| Installation (INS) | One installer installs the app, creates the database automatically, adds shortcuts, and keeps the data when uninstalling. |

### 3.1 Login
Hint: FR-LOG-01 ...

### 3.2 Dashboard
Hint: FR-DSH-01 ...

### 3.3 Customers
Hint: FR-CUS-01 ...

### 3.4 Deliveries
Hint: FR-DEL-01 ...

### 3.5 Payments
Hint: FR-PAY-01 ...

### 3.6 Supplies
Hint: FR-SUP-01 ...

### 3.7 Reports
Hint: FR-REP-01 ...

### 3.8 Users
Hint: FR-USR-01 ...

### 3.9 Installation
Hint: FR-INS-01 ...

## 4. Data requirements
Hint: Summarize the data the system stores (customers, deliveries, payments, supplies, users) and refer to the ERD in `../ERD/README.md`.

## 5. Non-functional requirements

| Category | Requirement |
|---|---|
| Usability | Hint: for example, a delivery can be recorded in under 30 seconds. |
| Security | Hint: passwords are stored hashed, only Admins manage users. |
| Reliability | Hint: data is kept in a local file, and survives uninstall. |
| Performance | Hint: screens load in under 2 seconds with typical data. |
| Portability and installation | Hint: one installer, no manual database setup. |
| Maintainability | Hint: separate forms per screen, a single database helper class. |

## 6. External interface requirements

- **User interface:** Hint: Windows Forms screens (see `../Wireframes/README.md`).
- **Software interfaces:** Hint: SQLite database through System.Data.SQLite.
- **File interfaces:** Hint: CSV export from Reports.
- **Hardware interfaces:** None.

## 7. Appendices
- Persona and problem statement: `../Persona-and-Problem/Persona-and-Problem.md`
- ERD: `../ERD/README.md`
