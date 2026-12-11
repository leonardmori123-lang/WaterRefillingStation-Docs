# User Manual

**Water Refilling Station Management System, version 1.1**

This manual is for station owners (Admin) and helpers (Staff). It explains how to install the system and use every screen.

## Contents

1. [What the system does](#1-what-the-system-does)
2. [Installing](#2-installing)
3. [Logging in and out](#3-logging-in-and-out)
4. [The dashboard](#4-the-dashboard)
5. [Customers](#5-customers)
6. [Deliveries](#6-deliveries)
7. [Payments](#7-payments)
8. [Supplies](#8-supplies)
9. [Reports](#9-reports)
10. [Users (Admin only)](#10-users-admin-only)
11. [A typical day](#11-a-typical-day)
12. [Your data, backup, and uninstalling](#12-your-data-backup-and-uninstalling)
13. [Troubleshooting](#13-troubleshooting)

## 1. What the system does

The system replaces the paper notebook. You record your customers, every refill and delivery, the payments you
receive, and your supplies. The system adds up the totals and balances for you, shows what still needs to be
delivered and who still owes money, and prints reports you can save as CSV files.

| Role | What they can do |
|---|---|
| **Admin** (the owner) | Everything, including creating and managing user accounts |
| **Staff** (a helper) | Everything except the Users screen |

## 2. Installing

**You need:** a Windows 10 or 11 computer with .NET Framework 4.8 (already included in most up-to-date Windows 10 and 11 computers).

1. Download `WaterRefillingStation-Setup-1.1.0.exe` from the
   [latest release](https://github.com/leonardmori123-lang/WaterRefillingStation-App/releases/latest).
2. Double-click the file.
   Windows may show **"Windows protected your PC"** because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. If Setup asks whether to install for all users or only for you, choose **only for me** unless you were told otherwise.
4. Click **Next** through the wizard. You can keep **Create a desktop shortcut** ticked.
5. Wait a few seconds while Setup shows "Setting up the database...". The database is created for you. You do not have to set up anything yourself.
6. Click **Finish**. Leave **Launch Water Refilling Station** ticked to start the app.

You can start the app later from the **Start menu** or the desktop shortcut named **Water Refilling Station**.

## 3. Logging in and out

![Login screen](images/01-login.png)

1. Type your **username** and **password**, then press **Enter** or click **Login**.
2. The first time, use the starting account: username `admin`, password `admin123`.
   **Change this password right away** (see [Users](#10-users-admin-only)).

| Message | What it means |
|---|---|
| Please enter your username and password. | One of the boxes is empty. |
| Invalid username or password. | Check your typing. An account that was deactivated cannot log in either. |

To leave, click **Logout** on the dashboard (it returns to the login screen), or close the window to exit the app.

## 4. The dashboard

![Dashboard](images/02-dashboard.png)

The dashboard opens after you log in. At the top it shows your name and role, a **Logout** button, and (for Admin only) a **Users** button.

**The four cards**

| Card | What it shows |
|---|---|
| Gallons delivered today | Gallons from deliveries marked Delivered with today's date |
| Pending deliveries | How many deliveries have not been delivered yet |
| Unpaid balance | The total amount customers still owe, across all deliveries |
| Low-stock items | How many supplies are at or below their minimum |

**The five buttons** open the screens: **Customers, Deliveries, Payments, Supplies, Reports**.
The dashboard hides while a screen is open. When you close the screen, the dashboard comes back with fresh numbers.

**The two lists** show the pending deliveries (what still has to go out) and the low-stock supplies.

## 5. Customers

![Customers screen](images/03-customers.png)

**Add a customer**
1. Type the **Full Name** and **Address**. Both are required. **Contact** is optional.
2. Click **Save**.

**Change or remove a customer**
1. Click the customer in the table. Their details appear on the left.
2. Change what you need and click **Update**, or click **Delete**.
3. A customer who already has deliveries is **hidden instead of deleted**, so the old records stay correct. You will see a message about it.

**Other buttons and tips**
- **Clear** empties the boxes so you can start again.
- Type in the **Search** box to find a customer by name, address, or contact.

## 6. Deliveries

![Deliveries screen](images/04-deliveries.png)

A delivery is one record of water refilled for a customer.

**Record a delivery**
1. Choose the **Customer**. (If the list is empty, add a customer first.)
2. Check the **Delivery Date**.
3. Enter **Gallons Refilled**. Enter **Gallons Delivered** if the water has already been delivered.
4. Check the **Price per Gallon**. It starts at 25.00 and you can change it.
5. Choose the **Status**: **Pending** (not yet delivered) or **Delivered**.
6. (Optional) Add supply items the customer ordered, such as a bottle cap or a dispenser. See **Adding items to a delivery** below.
7. The **Total** updates by itself: gallons refilled times the price, plus the items.
8. Click **Save**.

**Adding items to a delivery**
1. In **Items for this delivery**, choose an item from the drop-down list. Each entry shows the name, how many are left, and the price. (You cannot type a new item here. Add it first on the **Supplies** screen.)
2. Enter the **Qty** and click **Add**. Adding the same item again raises its quantity.
3. To take an item off, click its line and click **Remove**.
4. The items are saved with the delivery when you click **Save** or **Update**. At that moment the quantities are **taken out of your supplies stock**. If an item does not have enough stock, nothing is saved and the system names the item.
5. The price of an item is fixed when you add it. If you change the item's price later, deliveries already saved keep their old price.

**Mark a pending delivery as delivered**
1. Click the delivery in the table.
2. Click **Mark as Delivered**. The status becomes Delivered, the date becomes today, and if gallons delivered was 0 it is set to the gallons refilled.

**Change or remove a delivery**
- Click it in the table, change what you need, and click **Update**.
- **Delete** removes the delivery **and its payments**, and **puts its items back into stock**. You will be asked to confirm.
- You cannot lower the total below the amount the customer has already paid.

**Finding deliveries:** use the **Status** filter (All, Pending, Delivered) and the **Search customer** box. The **Payment** column shows Paid or Unpaid.

**Rules the system checks**
| Message | Fix |
|---|---|
| Please select a customer. | Choose a customer from the list. |
| Gallons refilled must be more than 0. | Enter at least 1 gallon. |
| Gallons delivered cannot be more than gallons refilled. | Lower the delivered number. |
| Price per gallon must be more than 0. | Enter a price. |
| Enter the gallons delivered, or set the status to Pending. | A Delivered record needs gallons delivered. |
| Not enough stock for (item). | Lower the quantity, or add stock on the **Supplies** screen. |

## 7. Payments

![Payments screen](images/05-payments.png)

A payment is money received for one delivery. Customers can pay in full or in parts.

**Record a payment**
1. Choose the **Customer**.
2. Choose the **Delivery (unpaid)**. Each line shows the date, the gallons, and the balance still owed. The oldest is listed first.
3. **Amount Due** shows the balance. **Amount Paid** starts at the full balance. For a partial payment, type a smaller amount.
4. Check the **Payment Date**, then click **Save**.

When a delivery is fully paid it disappears from the **Delivery (unpaid)** list and shows **Paid** in the table.

**Change or remove a payment**
1. Click the payment in the table. The customer and delivery are locked.
2. Change the amount or date and click **Update**, or click **Delete**. If you delete a payment, the balance goes back up.

**The table** shows the delivery date, the delivery total, the amount paid, the payment date, the balance left, the status, and who received the payment.

| Message | Fix |
|---|---|
| This customer has no unpaid deliveries. | There is nothing to pay for this customer. |
| The payment amount must be more than 0. | Enter an amount. |
| The payment cannot be more than the balance. | Lower the amount to the balance shown. |

## 8. Supplies

![Supplies screen](images/06-supplies.png)

Use this screen to keep track of things you use up, such as gallon caps, seals, or filters.

**Add or change an item**
1. Enter the **Item Name** (required) and an optional **Unit** (a label such as pcs or box).
2. Enter the **Price** of one unit (this is what the customer is charged when the item is added to a delivery).
3. Enter the **Current Stock** and the **Minimum Stock**. When the current stock reaches the minimum or lower, the item is **Low**.
4. Click **Save**. To change or remove an item, click it in the table, then use **Update** or **Delete**.

**Hide an item instead of deleting it**
- An item that has been used in a delivery **cannot be deleted**. The system tells you how many deliveries use it.
- Select the item and click **Hide**. A hidden item cannot be added to new deliveries and is not counted as low stock, but old deliveries still show it. Tick **Show hidden** to see hidden items (shown in grey); select one and click **Show** to bring it back.

**Low stock**
- Low items show in **red** with the status **Low**.
- Tick **Low stock only** to see only those items.
- Low items also appear on the dashboard.

Two items cannot have the same name.

## 9. Reports

![Reports screen](images/07-reports.png)

1. Choose a **Report** from the list.
2. Set the **From** and **To** dates (they start at the first of this month and today). The report updates when you change the report type. Click **Generate** after you change the dates.
3. The **summary line** under the table gives the totals.
4. Click **Export CSV** to save the report. Choose where to save it. The file opens in Excel.

| Report | What it shows |
|---|---|
| Deliveries | Every delivery in the date range, with gallons, price, total, paid, balance, and status |
| Daily Summary | One line per day: number of deliveries, gallons, total, paid so far, and balance |
| Sales by Customer | One line per customer in the range, biggest total first |
| Payments Received | The payments received in the range, with who received them |
| Unpaid Balances | Customers who still owe money, with their oldest unpaid delivery and total balance |
| Supplies Stock | All supplies, with Low items in red |

**Unpaid Balances** and **Supplies Stock** show the situation right now, so the date boxes are switched off for them.
In **Daily Summary** and **Sales by Customer**, "Paid" means paid so far on those deliveries. To see money received on a given day, use **Payments Received**.

## 10. Users (Admin only)

![Users screen](images/08-users.png)

Only an Admin sees the **Users** button on the dashboard.

**Create an account**
1. Enter a **Username** and **Full Name**.
2. Choose the **Role**: **Staff** for a helper, **Admin** for an owner.
3. Enter the **Password** (at least 6 characters) and the same password in **Confirm Password**.
4. Leave **Active** ticked and click **Save**.

**Change an account or reset a password**
1. Click the user in the table.
2. Change the details. To set a new password, type it in both password boxes. **Leave them empty to keep the current password.**
3. Click **Update**.

**Stop someone from logging in:** untick **Active** and click **Update**. Inactive users show in grey in the table. Tick it again to allow them back in.

**Delete an account:** select the user and click **Delete**. This is permanent. Their past deliveries and payments stay, but will no longer show who entered them. Unticking **Active** is usually better.

**Safety rules**
- You cannot delete or deactivate your own account, or remove your own Admin role.
- There must always be at least one active Admin.
- Two users cannot share a username (capital letters do not make it different).

## 11. A typical day

1. A customer calls. Open **Deliveries**, choose the customer, enter the gallons, leave the status **Pending**, and click **Save**.
2. When the helper delivers the water, open **Deliveries**, click the record, and click **Mark as Delivered**.
3. When the customer pays, open **Payments**, choose the customer and the delivery, and click **Save**.
4. At closing time, check the **dashboard** for pending deliveries and the unpaid balance.
5. Once a week, open **Reports**, choose **Daily Summary** for the week, and click **Export CSV**.
6. When supplies run low, update the stock in **Supplies**. Items sold with a delivery are taken out of stock automatically.

## 12. Your data, backup, and uninstalling

- Your data is in one file: `%LocalAppData%\WaterRefillingStation\station.db`.
  (Paste that path into the File Explorer address bar to open it.)
- **Back up** by closing the app and copying `station.db` to a USB drive or another safe place. Do this regularly.
- **Restore** by closing the app and replacing `station.db` with your backup copy.
- Each Windows user account has its own data. The system does not share data between computers.
- **Uninstall** from Windows **Settings > Apps > Installed apps**. Uninstalling removes the app but **keeps your data file**, so a reinstall picks up where you left off.

## 13. Troubleshooting

| Problem | What to do |
|---|---|
| "Windows protected your PC" when installing | Click **More info**, then **Run anyway**. |
| Setup says it needs .NET Framework 4.8 | Install Microsoft .NET Framework 4.8 from microsoft.com, then run Setup again. |
| "The database could not be set up" when starting | Close the app and start it again. If it keeps happening, check that you can create files in your `%LocalAppData%` folder, then ask the person who set up the system. |
| I forgot a Staff password | An Admin opens **Users**, selects the person, types a new password, and clicks **Update**. |
| I forgot the only Admin password | There is no reset screen. As a last resort, close the app, copy `station.db` somewhere safe, then rename the original file. The app creates a new empty database with the starting account `admin` / `admin123`. The old data stays in the renamed file and is not shown in the new database. |
| A customer I deleted is still in old deliveries | Customers with deliveries are hidden, not deleted, so old records stay correct. |
| I made a mistake in a record | Click it in the table and use **Update**, or **Delete** and enter it again. |
| The Deliveries screen says there are no customers | Add a customer in **Customers** first. |
