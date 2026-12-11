# Software Requirements Specification

**Water Refilling Station Management System**

**Version:** 1.0
**Date:** December 2026
**Prepared by:** Leonard D. Mori, Louise Xavier Lauronillia, and Naz Villamor

## 1. Introduction

### 1.1 Purpose

This document describes the software requirements for the Water Refilling Station Management System, a desktop
application for managing customers, water refill deliveries, payments, supplies and reports in a water refilling
station. It is written for the station owner, developers, testers and reviewers.

### 1.2 Scope

The system lets station staff record customers, record deliveries and the gallons refilled and delivered, collect full
or partial payments, monitor supplies stock and produce reports. An Admin manages the user accounts. The system is
installed with one installer that also creates its database.

**Out of scope:** online ordering, mobile apps, delivery routing, purchasing, accounting and tax, multiple branches,
payroll, and connections to dispensing or printing hardware.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| Refill | Gallons of water filled for a customer |
| Delivery | A record of a refill order, with gallons, price, total and status |
| Pending / Delivered | The two delivery statuses: not yet delivered / delivered to the customer |
| Balance | The part of a delivery total that has not been paid yet |
| Partial payment | A payment smaller than the balance; the rest stays unpaid |
| Low stock | A supply item whose current stock is at or below its minimum stock |
| Hidden customer | A customer marked inactive; kept in the database because of past deliveries |
| Admin / Staff | The two user roles |
| CSV | A plain text file of rows and columns that opens in Excel |

### 1.4 Document Overview

Section 2 describes the product and its users. Section 3 lists the functional requirements for each screen: login,
dashboard, customers, deliveries, payments, supplies, reports, users and installation. Section 4 describes the data the
system stores. Section 5 describes the interfaces and section 6 lists the known limitations.

### 1.5 References

- App repository and installer: https://github.com/leonardmori123-lang/WaterRefillingStation-App
- Documentation repository: https://github.com/leonardmori123-lang/WaterRefillingStation-Docs
- ERD: `../ERD/README.md`
- Wireframes: `../Wireframes/README.md`
- User manual: `../UserManual/User-Manual.md`
- Persona and problem statement: `../Persona-and-Problem/Persona-and-Problem.md`

## 2. Overall Description

### 2.1 Product Perspective

The system is a standalone Windows desktop application. It stores all data in one local SQLite database file and needs
no server or internet connection. It is installed with a single installer that also creates the database. Only one
screen is shown at a time: opening a screen from the dashboard hides the dashboard, and closing that screen brings the
dashboard back with refreshed figures.

### 2.2 Product Functions

- **Login:** secure sign-in for authorized users.
- **Dashboard:** today's key figures and shortcuts to every screen.
- **Customers:** add, edit, search and remove customers.
- **Deliveries:** record and track water deliveries.
- **Payments:** record full and partial payments against deliveries.
- **Supplies:** track stock of supply items and flag low stock.
- **Reports:** view six reports and export them to CSV.
- **Users:** manage user accounts (Admin only).
- **Installation:** install the application and create its database automatically.

### 2.3 User Classes

Users are station staff with basic computer skills. No special training is assumed beyond a short orientation.

| Screen | Admin | Staff |
|---|---|---|
| Login, Dashboard | Yes | Yes |
| Customers, Deliveries, Payments, Supplies, Reports | Yes | Yes |
| Users | Yes | No |

### 2.4 Operating Environment

- Windows 10 or Windows 11 desktop or laptop computer.
- Built with C# and Windows Forms on the .NET Framework 4.8.
- SQLite database file, accessed through the application's own data-access class.
- Screens can be resized. Each screen has a smallest window size, from about 780 x 450 pixels (for example Customers
  and Supplies) up to about 916 x 579 pixels (Dashboard). Reports, Deliveries and Payments need at least 900 x 520.
- About 10 MB of disk space for the application, plus space for the data file.

### 2.5 Design Constraints

- All database commands use parameters, never text pasted from user input.
- Passwords are stored only as hashes.
- Dates are stored as text in the format yyyy-MM-dd.
- Money is shown in Philippine pesos (₱) with two decimal places.
- The application is a Windows Forms application written in C# for .NET, with an embedded SQLite database that is set
  up automatically and an installer built with Inno Setup (course requirements).

### 2.6 Assumptions and Dependencies

- The station works from one location with one database file.
- Each payment is applied to exactly one delivery.
- The price per gallon is entered with each delivery.
- At least one active Admin account exists when the system is first used. The system creates a starting Admin account
  when the database has no users.
- The database file is backed up regularly by copying it to another storage device.
- The system depends on the System.Data.SQLite library, which is included with the installer.

### 2.7 Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | **Security:** Every screen except Login requires a signed-in user. Only Admins can open the Users screen. |
| NFR-02 | **Usability:** The working screens (Customers, Deliveries, Payments, Supplies and Users) follow the same layout: a form on the left and a searchable table on the right. Errors appear as clear messages that say what to fix. |
| NFR-03 | **Data integrity:** Invalid entries (negative or zero amounts, payments above the balance, duplicate names) are rejected before saving. |
| NFR-04 | **Performance (target):** Screens and reports should load in under 2 seconds for a few thousand records. |
| NFR-05 | **Reliability:** A customer who has deliveries is hidden instead of removed, so past records stay correct. |
| NFR-06 | **Installability:** The system installs and is ready to use with one installer, with no database server and no manual database setup. |
| NFR-07 | **Compatibility:** Exported CSV files open correctly in Microsoft Excel. |

## 3. Functional Requirements

### 3.1 Login

Signs users in and starts a session that records who is using the system.

| ID | Requirement |
|---|---|
| LOG-01 | The system shall show the Login screen first and make other screens available only after a successful login. |
| LOG-02 | The user shall enter a username and a password. If either is blank, the system shall show a message and not continue. |
| LOG-03 | The system shall accept only active users and shall check the entered password against the stored password hash. |
| LOG-04 | If the check fails, the system shall show 'Invalid username or password', clear the password box and return focus to it. The message shall not say which of the two was wrong. |
| LOG-05 | On success, the system shall start a session holding the user's ID, username, full name and role. |
| LOG-06 | Pressing Enter shall activate the Login button. |
| LOG-07 | Logout shall end the session and close the dashboard. |
| LOG-08 | When the database has no users, the system shall create a starting Admin account. |

### 3.2 Dashboard

The home screen shown after login.

| ID | Requirement |
|---|---|
| DSH-01 | The system shall greet the user with their full name and role. |
| DSH-02 | The system shall show the gallons delivered today: the total delivered gallons of deliveries with status Delivered and today's date. |
| DSH-03 | The system shall show the number of Pending deliveries. |
| DSH-04 | The system shall show the total unpaid balance in pesos, adding up all deliveries that still have a balance. |
| DSH-05 | The system shall list Pending deliveries (customer, date, gallons refilled), oldest first. |
| DSH-06 | The system shall list low-stock supplies (item, in stock, minimum) and show how many there are. |
| DSH-07 | The system shall provide buttons for Customers, Deliveries, Payments, Supplies, Reports, Users and Logout. |
| DSH-08 | The Users button shall be visible to Admins only. |
| DSH-09 | When another screen is opened, the dashboard shall be hidden. When that screen closes, the dashboard shall reappear with updated figures. |

### 3.3 Customers

Manages the people and businesses the station delivers to.

| ID | Requirement |
|---|---|
| CUS-01 | The user shall be able to add a customer with a full name (required), an address (required) and a contact number (optional). |
| CUS-02 | The system shall list active customers in a table sorted by name. |
| CUS-03 | The system shall filter the list as the user types in the search box, matching name, address or contact. |
| CUS-04 | Selecting a row shall load it into the form. Save shall be available only for new customers; Update and Delete only for a selected customer. |
| CUS-05 | Update shall save changes to the selected customer after the same checks as adding. |
| CUS-06 | Delete shall ask for confirmation. A customer with no deliveries shall be removed permanently. A customer with deliveries shall be hidden instead, and the system shall tell the user why. |
| CUS-07 | Clear shall empty the form and deselect any row. |

### 3.4 Deliveries

Records each refill order and whether it has been delivered.

| ID | Requirement |
|---|---|
| DEL-01 | The user shall be able to add a delivery by choosing an active customer, a date (default today), gallons refilled, gallons delivered, price per gallon and status (Pending or Delivered). |
| DEL-02 | Gallons refilled shall be more than 0. Gallons delivered shall not be more than gallons refilled. Price per gallon shall be more than 0. |
| DEL-03 | A delivery with status Delivered shall have gallons delivered above 0. |
| DEL-04 | The total shall equal gallons refilled multiplied by price per gallon, plus the quantity multiplied by the unit price of each supply item on the delivery, rounded to two decimals, shown as the user types and saved with the delivery. |
| DEL-05 | The system shall save which logged-in user created the delivery. |
| DEL-06 | The system shall list deliveries (customer, date, refilled, delivered, price, total, status, payment status), newest first. |
| DEL-07 | The user shall be able to search by customer name and filter by status: All, Pending or Delivered. |
| DEL-08 | Selecting a row shall load it for editing. Update shall save changes. If the delivery belongs to a hidden customer, the system shall warn the user to pick a customer first. |
| DEL-09 | Mark as Delivered shall be available for Pending deliveries. It shall set the status to Delivered and the date to today, and copy gallons refilled into gallons delivered if none was entered. |
| DEL-10 | Delete shall ask for confirmation, shall also delete the payments of that delivery, and shall return its supply items to stock. |
| DEL-11 | The payment status of each delivery shall be worked out from the payments recorded for it: Paid when its balance is zero or less, and Unpaid otherwise. |
| DEL-12 | The price per gallon shall start at 25.00 and the user may change it for each delivery. |
| DEL-13 | The user shall be able to add zero, one or many supply items to a delivery, chosen from a drop-down list of active items (items cannot be typed in). Adding the same item again shall raise the quantity on its line. Gallons refilled must still be more than 0. |
| DEL-14 | Each item line shall keep the unit price at the time it was added. A later change to the item's price shall not change saved deliveries. |
| DEL-15 | The quantity of an item shall not be more than the stock available. Saving a delivery shall subtract each quantity from stock; if any item has too little stock, nothing shall be saved and the item shall be named. Update shall return the old quantities and subtract the new ones. |
| DEL-16 | An update shall be blocked if the new total is lower than the amount already paid on that delivery. |

### 3.5 Payments

Collects full or partial payments against deliveries.

| ID | Requirement |
|---|---|
| PAY-01 | To record a payment, the user shall choose a customer and then one of that customer's unpaid deliveries. Deliveries shall be listed oldest first with their date, gallons and balance. |
| PAY-02 | The customer list shall include active customers and hidden customers who have deliveries, so their balances can still be paid. |
| PAY-03 | The system shall show the amount due (the remaining balance) and fill the amount paid with the full balance. The user may enter less for a partial payment. |
| PAY-04 | The amount paid shall be more than 0 and shall not be more than the balance. Otherwise the system shall show a message and not save. |
| PAY-05 | The payment date shall default to today and may be changed. |
| PAY-06 | The system shall save which logged-in user received the payment. |
| PAY-07 | A delivery may receive several payments until its balance reaches zero. |
| PAY-08 | The system shall list payments (customer, delivery date, delivery total, paid, payment date, balance, status, received by), newest first, and allow searching by customer name, delivery date or payment date. |
| PAY-09 | An existing payment may be updated only in amount and date. The customer and delivery cannot change. The allowed maximum is the delivery's balance plus the payment's own amount. |
| PAY-10 | Delete shall ask for confirmation. Deleting a payment shall raise the delivery's balance again. |

### 3.6 Supplies

Tracks stock of items such as containers, caps, seals and filters.

| ID | Requirement |
|---|---|
| SUP-01 | The user shall be able to add an item with a name (required), unit (optional, such as pcs or box), price, current stock and minimum stock. Minimum stock shall default to 10. Stock values shall be whole numbers from 0 to 99,999. The price shall be from 0 to 99,999.99. |
| SUP-02 | Item names shall be unique, ignoring upper and lower case. |
| SUP-03 | The system shall list items with item, unit, in stock, minimum and status. The status shall be Low when current stock is at or below minimum, otherwise OK. Low items shall be shown in red. |
| SUP-04 | The user shall be able to search by item or unit and tick 'Low stock only' to see low items only. |
| SUP-05 | Update shall save changes and record the time of the update. |
| SUP-06 | Delete shall ask for confirmation. An item that is used by any delivery shall not be deleted; the system shall say how many deliveries use it and suggest hiding it instead. |
| SUP-07 | Low-stock items shall appear on the dashboard (see DSH-06). |
| SUP-08 | The user shall be able to hide an item (and show it again) and tick 'Show hidden' to list hidden items. A hidden item cannot be added to a delivery and is not counted as low stock. Old deliveries still show it. |

### 3.7 Reports

Shows summaries of station activity and exports them.

| ID | Requirement |
|---|---|
| REP-01 | The user shall choose a report and a From and To date, then click Generate. The dates shall start as the first day of the current month and today. |
| REP-02 | The system shall warn the user if From is later than To and shall not generate the report. |
| REP-03 | The system shall offer the six reports listed below. |
| REP-04 | Under the table, the system shall show totals for the report (for example number of records, gallons delivered, total, paid and balance). |
| REP-05 | If a report has no rows, the system shall show 'No records found.' |
| REP-06 | Export CSV shall save the report currently shown to a file chosen by the user, with column headings, in a format Excel can open. If there is nothing to show, the system shall tell the user there is nothing to export. |
| REP-07 | The Paid amount of a delivery shall be its total minus its balance. |
| REP-08 | The system shall also show the report when the screen opens and when the report type changes. For the reports that do not use dates, the date boxes shall be disabled. |

| Report | Contents | Uses dates |
|---|---|---|
| Deliveries | Each delivery with refilled, delivered, price, the items ordered, total, paid, balance, status and payment status | Delivery date |
| Daily Summary | Per day: number of deliveries, gallons, total, paid and balance | Delivery date |
| Sales by Customer | Same totals per customer, largest total first | Delivery date |
| Payments Received | Each payment with customer, delivery date, amount and who received it | Payment date |
| Unpaid Balances | Per customer: unpaid deliveries, oldest unpaid delivery and balance | No (current) |
| Supplies Stock | All items with price, stock, minimum and status (OK, Low or Hidden); low items in red | No (current) |

### 3.8 Users

Manages who can sign in. Available to Admins only.

| ID | Requirement |
|---|---|
| USR-01 | If a non-Admin opens this screen, the system shall show a message and close it. |
| USR-02 | The Admin shall be able to add a user with a username, full name, role (Admin or Staff, default Staff), an Active setting (default on), and a password. |
| USR-03 | Usernames shall be unique, ignoring upper and lower case. Username and full name are required. |
| USR-04 | Passwords shall be at least 6 characters and shall be typed twice. The two entries shall match. |
| USR-05 | The system shall store only a hash of the password, never the password itself. |
| USR-06 | The system shall list users (username, full name, role, status). Inactive users shall be shown in grey. |
| USR-07 | When editing a user, leaving the password blank shall keep the current password. |
| USR-08 | Inactive users shall not be able to log in. |
| USR-09 | An Admin shall not be able to deactivate their own account, remove their own Admin role or delete their own account. |
| USR-10 | The system shall always keep at least one active Admin: it shall block deactivating, demoting or deleting the last one. |
| USR-11 | Delete shall ask for confirmation, remove the user permanently, and keep the user's past deliveries and payments, which will then no longer show who entered them. The message shall suggest unticking Active as the safer choice. |

### 3.9 Installation

| ID | Requirement |
|---|---|
| INS-01 | The system shall be installed with one installer file, with no manual database setup. |
| INS-02 | The installer shall create the database and its tables during installation. |
| INS-03 | The application shall also create the database itself when it starts and the database does not exist. |
| INS-04 | The installer shall install for the current user without asking for administrator rights, and shall let the user choose to install for all users instead. |
| INS-05 | The installer shall check that .NET Framework 4.8 is present and tell the user if it is not. |
| INS-06 | The installer shall create a Start Menu shortcut and, if the user chooses, a desktop shortcut, and shall offer to start the application when it finishes. |
| INS-07 | The installer shall add the application to the Windows list of installed apps so it can be uninstalled. Uninstalling shall remove the application but keep the data file. |
| INS-08 | The installer shall be published under GitHub Releases in the application repository. |

## 4. Data Requirements

### 4.1 Data Store

All data is kept in one SQLite database file, created from the script `water_refilling_schema.sql`. The file is
stored at `%LocalAppData%\WaterRefillingStation\station.db`. The tables are Users, Customers, Deliveries, Payments,
Supplies and DeliveryItems. Three views, vw_DeliveryBalance, vw_CustomerBalance and vw_LowStock, work out balances and low stock. The
ERD is in `../ERD/README.md`.

### 4.2 Relationships

| Parent | Child | Meaning |
|---|---|---|
| Customers | Deliveries | One customer has many deliveries |
| Deliveries | Payments | One delivery has many payments; deleting a delivery deletes its payments |
| Users | Deliveries | One user creates many deliveries (CreatedBy) |
| Users | Payments | One user receives many payments (ReceivedBy) |
| Deliveries | DeliveryItems | One delivery has many item lines; deleting a delivery deletes its item lines |
| Supplies | DeliveryItems | One supply item appears in many item lines; an item that is used cannot be deleted |

### 4.3 Data Dictionary

**Users**

| Field | Description | Rules |
|---|---|---|
| UserID | Unique number | Primary key, assigned automatically |
| Username | Login name | Required, unique, case-insensitive |
| PasswordHash | Hashed password | Required; never the plain password |
| FullName | Person's name | Required |
| Role | Access level | Admin or Staff |
| IsActive | Can sign in | 1 = active, 0 = inactive |

**Customers**

| Field | Description | Rules |
|---|---|---|
| CustomerID | Unique number | Primary key, assigned automatically |
| FullName | Customer name | Required |
| Address | Delivery address | Required |
| Contact | Phone or other contact | Optional |
| IsActive | Visible in lists | 1 = visible, 0 = hidden |

**Deliveries**

| Field | Description | Rules |
|---|---|---|
| DeliveryID | Unique number | Primary key, assigned automatically |
| CustomerID | Customer served | Required; refers to Customers |
| DeliveryDate | Date of delivery | Text, yyyy-MM-dd |
| GallonsRefilled | Gallons filled | Whole number, more than 0 |
| GallonsDelivered | Gallons delivered | Whole number, 0 up to GallonsRefilled |
| PricePerGallon | Price per gallon | More than 0 |
| TotalAmount | Amount billed | GallonsRefilled x PricePerGallon + sum of item quantity x unit price, 2 decimals |
| Status | Delivery status | Pending or Delivered |
| CreatedBy | User who entered it | Optional; refers to Users |

**Payments**

| Field | Description | Rules |
|---|---|---|
| PaymentID | Unique number | Primary key, assigned automatically |
| DeliveryID | Delivery being paid | Required; refers to Deliveries; deleted with the delivery |
| AmountPaid | Amount received | More than 0 and not above the delivery's balance |
| PaymentDate | Date received | Text, yyyy-MM-dd |
| ReceivedBy | User who received it | Optional; refers to Users; cleared if that user is deleted |

**Supplies**

| Field | Description | Rules |
|---|---|---|
| SupplyID | Unique number | Primary key, assigned automatically |
| ItemName | Item name | Required, unique, case-insensitive |
| Unit | Unit of count | Optional |
| CurrentStock | Quantity on hand | Whole number, 0 to 99,999 |
| MinimumStock | Low-stock level | Whole number, 0 to 99,999; default 10 |
| Price | Price of one unit | 0 to 99,999.99; default 0 |
| IsActive | Can be added to a delivery | 1 = shown, 0 = hidden |
| UpdatedAt | Last change | Date and time in local time |

**DeliveryItems**

| Field | Description | Rules |
|---|---|---|
| DeliveryItemID | Unique number | Primary key, assigned automatically |
| DeliveryID | Delivery the item belongs to | Required; refers to Deliveries; deleted with the delivery |
| SupplyID | Item ordered | Required; refers to Supplies; an item in use cannot be deleted |
| Quantity | How many units | Whole number, more than 0 |
| UnitPrice | Price of one unit when added | 0 or more; does not change when the item's price changes |

`(DeliveryID, SupplyID)` is unique, so each item appears once per delivery.

Each of the other tables also stores the date and time the record was created. Deliveries also has an optional Notes
column that no screen uses yet.

### 4.4 Views

| View | Contents |
|---|---|
| vw_DeliveryBalance | Each delivery with its customer name, date, gallons, price, total, status, Balance (total minus all payments) and PaymentStatus |
| vw_CustomerBalance | Each customer with their number of deliveries, gallons, total billed, total paid and total balance |
| vw_LowStock | Active supplies where CurrentStock is at or below MinimumStock: item name, current stock, minimum stock |

### 4.5 Data Integrity Rules

- A payment cannot exceed the remaining balance of its delivery.
- A delivery's total is always gallons refilled multiplied by price per gallon, plus its supply items (quantity multiplied by unit price).
- Stock never goes below zero: a delivery that asks for more of an item than is in stock is not saved.
- Gallons delivered can never exceed gallons refilled.
- Usernames, and supply item names, are unique ignoring upper and lower case. An item appears once per delivery.
- The system must always have at least one active Admin.
- A customer with deliveries is hidden, not deleted, so history is kept.

### 4.6 Data Formats

- Dates: yyyy-MM-dd in the database; shown to the user in the computer's short date format.
- Money: pesos with two decimals, for example ₱ 1,250.00.
- Gallons and stock: whole numbers.
- CSV exports: text file with a heading row, one report per file.

### 4.7 Backup

Because everything is in one database file, the file should be copied to another device regularly, for example at the
end of each day, to prevent data loss.

## 5. External Interface Requirements

- **User interface:** eight Windows Forms screens (Login, Dashboard, Customers, Deliveries, Payments, Supplies, Reports
  and Users). The layouts of the four main screens are in `../Wireframes/README.md`.
- **Software interfaces:** the SQLite database engine, used through the System.Data.SQLite library; the Windows file
  dialog, used to choose where to save a CSV export.
- **File interfaces:** the SQLite data file and the exported CSV files.
- **Hardware and communication interfaces:** none. The system needs no special hardware, no network and no internet.

## 6. Known Limitations

- The system works on one computer. Several computers cannot share the same data.
- Each Windows user account on the computer has its own database.
- The installer is not code-signed, so Windows shows a warning when it runs.
- A user cannot change their own password. An Admin resets it in the Users screen.
- Individual gallon containers are not tracked. Supply stock goes down only for items added to a delivery; items used by refills themselves (such as a cap for every gallon) are not subtracted automatically.
- Selling supply items without a gallon refill, and a history of restocking, are not supported.
