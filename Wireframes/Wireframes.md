# Wireframes

Low-fidelity wireframes of the four main screens of the Water Refilling Station Management System: the dashboard and the
three screens used every day (Customers, Deliveries, and Payments). The other screens (Login, Supplies, Reports, and
Users) are described in words at the end of this page.

**Screen flow:** Login, then the Dashboard. From the Dashboard you open any other screen. Closing a screen returns to the
Dashboard, and Logout returns to Login.

## 1. Dashboard

![Dashboard wireframe](01-dashboard.png)

**Purpose:** gives the owner or helper a quick picture of the day right after login, and is the starting point for every other screen.

**Elements**
- **Header:** the app title, the welcome line ("Welcome, name (role)"), a **Users** button (Admin only), and a **Logout** button.
- **Four summary cards:** Gallons delivered today, Pending deliveries, Unpaid balance, and Low-stock items.
- **Five buttons:** Customers, Deliveries, Payments, Supplies, and Reports. Each opens its screen.
- **Pending deliveries (still to go out):** a list with Customer, Date, and Gallons.
- **Low-stock supplies:** a list with Item, In Stock, and Minimum.

## 2. Customers

![Customers wireframe](02-customers.png)

**Purpose:** add and manage the customer records.

**Elements**
- **Left side (form):** Full Name (required), Address (required), Contact (optional).
- **Buttons:** Save (for a new customer), Update and Delete (for the selected customer), and Clear.
- **Right side:** a Search box and a table with the columns Full Name, Address, and Contact.
- Clicking a row loads that customer into the form for editing.

## 3. Deliveries

![Deliveries wireframe](03-deliveries.png)

**Purpose:** record each refill and delivery, with its date, price, and status.

**Elements**
- **Left side (form):** Customer (required), Delivery Date, Gallons Refilled, Gallons Delivered, Price per Gallon, Status (Pending or Delivered), and the Total, which is calculated automatically.
- **Buttons:** Save, Update, Delete, Clear, and Mark as Delivered (for a selected pending delivery).
- **Right side:** a Status filter (All, Pending, Delivered), a Search customer box, and a table with the columns Customer, Date, Refilled, Delivered, Price, Total, Status, and Payment (Paid or Unpaid).

## 4. Payments

![Payments wireframe](04-payments.png)

**Purpose:** record full or partial payments against a delivery and show the balance still owed.

**Elements**
- **Left side (form):** Customer (required), Delivery (unpaid) (required), Payment Date, Amount Due (the balance, read-only), and Amount Paid.
- **Buttons:** Save, Update, Delete, and Clear.
- **Right side:** a Search box and a table with the columns Customer, Delivery Date, Delivery Total, Paid, Payment Date, Balance, Status, and Received By.

## Other screens (described in words)

These screens reuse the same layout as the screens above, so they were not drawn separately.

| Screen | Layout |
|---|---|
| **Login** | A small centered window: the app title, a Username box, a Password box (characters hidden), and a Login button. |
| **Supplies** | Same layout as Customers. Left: Item Name, Unit, Current Stock, Minimum Stock, and the buttons Save, Update, Delete, Clear. Right: a Search box, a "Low stock only" checkbox, and a table (Item, Unit, In Stock, Minimum, Status) where low items show in red. |
| **Reports** | Across the top: a Report dropdown (Deliveries, Daily Summary, Sales by Customer, Payments Received, Unpaid Balances, Supplies Stock), From and To dates, and a Generate button. Below: a results table. At the bottom: a summary line and an Export CSV button. |
| **Users** (Admin only) | Same layout as Customers. Left: Username, Full Name, Role (Admin or Staff), an Active checkbox, Password, Confirm Password, and the buttons Save, Update, Delete, Clear. Right: a table of users (Username, Full Name, Role, Status) where inactive users show in grey. |
