# ERD and Data Dictionary

The database has **6 tables** and 3 views. It is a SQLite database, created automatically by the installer from the script
`WaterRefillingStation/WaterRefillingStation/Database/water_refilling_schema.sql` in the
[App repository](https://github.com/leonardmori123-lang/WaterRefillingStation-App).

## ERD

![ERD](ERD.png)

## Tables (6)

### Users
| Column | Type | Key / rule |
|---|---|---|
| UserID | integer | Primary key, auto-increment |
| Username | text | Required, unique |
| PasswordHash | text | Required (the password is stored hashed, never as plain text) |
| FullName | text | Required |
| Role | text | Required, must be `Admin` or `Staff` |
| IsActive | integer | 1 = active, 0 = inactive (default 1) |
| CreatedAt | text | Date and time created |

### Customers
| Column | Type | Key / rule |
|---|---|---|
| CustomerID | integer | Primary key, auto-increment |
| FullName | text | Required |
| Address | text | Required |
| Contact | text | Optional |
| IsActive | integer | 1 = shown, 0 = hidden (default 1) |
| CreatedAt | text | Date and time created |

### Deliveries
| Column | Type | Key / rule |
|---|---|---|
| DeliveryID | integer | Primary key, auto-increment |
| CustomerID | integer | Foreign key to Customers. A customer with deliveries cannot be deleted (restrict) |
| DeliveryDate | text | Required, stored as yyyy-MM-dd |
| GallonsRefilled | integer | 0 or more |
| GallonsDelivered | integer | 0 or more |
| PricePerGallon | real | 0 or more |
| TotalAmount | real | Gallons refilled times price, plus the delivery items (quantity times unit price), rounded to 2 decimals. Calculated by the app |
| Status | text | `Pending` or `Delivered` (default Pending) |
| Notes | text | Optional. Exists in the table but is not used by the current screens |
| CreatedBy | integer | Foreign key to Users. Set to empty if that user is deleted |
| CreatedAt | text | Date and time created |

### Payments
| Column | Type | Key / rule |
|---|---|---|
| PaymentID | integer | Primary key, auto-increment |
| DeliveryID | integer | Foreign key to Deliveries. Deleting a delivery deletes its payments (cascade) |
| AmountPaid | real | More than 0 |
| PaymentDate | text | Required, stored as yyyy-MM-dd |
| ReceivedBy | integer | Foreign key to Users. Set to empty if that user is deleted |
| CreatedAt | text | Date and time created |

### Supplies
| Column | Type | Key / rule |
|---|---|---|
| SupplyID | integer | Primary key, auto-increment |
| ItemName | text | Required, unique |
| Unit | text | Optional label such as pcs or box |
| CurrentStock | integer | 0 or more |
| MinimumStock | integer | 0 or more (default 10) |
| Price | real | 0 or more (default 0). The price of one unit when it is added to a delivery |
| IsActive | integer | 1 = shown, 0 = hidden (default 1). A hidden item cannot be added to a delivery |
| UpdatedAt | text | Date and time last updated |

### DeliveryItems
Supply items ordered as part of a delivery (for example bottle caps or a dispenser).

| Column | Type | Key / rule |
|---|---|---|
| DeliveryItemID | integer | Primary key, auto-increment |
| DeliveryID | integer | Foreign key to Deliveries. Deleting a delivery deletes its items (cascade) |
| SupplyID | integer | Foreign key to Supplies. An item that a delivery uses cannot be deleted (restrict) |
| Quantity | integer | More than 0 |
| UnitPrice | real | 0 or more. The price when the item was added, so a later price change does not alter old deliveries |

`(DeliveryID, SupplyID)` is unique: the same item appears once per delivery, and adding it again raises the quantity.

## Relationships

| From | To | Cardinality | Meaning |
|---|---|---|---|
| Customers | Deliveries | one to many | A customer has many deliveries; each delivery belongs to one customer |
| Deliveries | Payments | one to many | A delivery can have many payments (partial payments); each payment belongs to one delivery |
| Users | Deliveries | one to many (optional) | Who recorded the delivery (`CreatedBy`) |
| Users | Payments | one to many (optional) | Who received the payment (`ReceivedBy`) |
| Deliveries | DeliveryItems | one to many | A delivery can include many supply items; each line belongs to one delivery |
| Supplies | DeliveryItems | one to many | A supply item can appear in many deliveries; each line refers to one item |

`Deliveries` and `Supplies` therefore have a **many-to-many** relationship, resolved by the `DeliveryItems` table.

## Views (not tables)

These are saved queries. Mention them in your data dictionary, but do not draw them as entities.

- `vw_DeliveryBalance`: each delivery with its customer name, amount paid, balance, and Paid or Unpaid status.
- `vw_CustomerBalance`: each customer with total deliveries, gallons, billed, paid, and balance.
- `vw_LowStock`: supplies whose current stock is at or below the minimum.

## Rules enforced by the database

- `Users.Role` must be `Admin` or `Staff`. `Deliveries.Status` must be `Pending` or `Delivered`.
- Gallons, price, total, and stock numbers cannot be negative. `Payments.AmountPaid` and `DeliveryItems.Quantity` must be more than 0.
- `Users.Username` and `Supplies.ItemName` are unique. An item can appear only once in the same delivery.
- A supply item that a delivery uses cannot be deleted (the app hides it instead).
- Foreign keys are switched on: a customer who has deliveries cannot be deleted (the app hides them instead),
  deleting a delivery deletes its payments and items, and deleting a user keeps their deliveries and payments but clears who entered them.
- Dates are stored as text in the form `yyyy-MM-dd`. Passwords are stored hashed, never as plain text.
