# Book Shop Management System

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat)
![Interface](https://img.shields.io/badge/interface-console-4D4D4D?style=flat)
![Storage](https://img.shields.io/badge/storage-flat%20files-6A5ACD?style=flat)
![Built in 2021](https://img.shields.io/badge/built%20in-2021-2E8B57?style=flat)

> **Built in 2021 | University project.** A first-year programming project, later cleaned up to remove sample data and hardcoded credentials and to fix memory-safety bugs.

A Windows console application for running an online book shop. Customers register, browse, fill a cart and check out; administrators manage the catalogue, discounts and sales reports. It is written in plain C and stores everything in local files.

## Features

**Customers**
- Register, log in, and update or delete a profile, with input validation
- Browse by category (novels, short stories, translations, children's stories, magazines) or search by title
- Shopping cart with automatic discount tiers
- Distance-based delivery cost and an itemised bill
- Simulated online payment, or cash on delivery

**Administrators**
- Add, update, view and delete books
- Manage discount tiers and customers
- View sales, payments, and paid and unpaid customers

## Design

### Structure chart
![Structure chart](docs/structure-chart.png)

### Search and buy flow
![Search and buy flowchart](docs/flow-search-and-buy.png)

<details>
<summary>More flowcharts</summary>

#### User registration
![User registration flowchart](docs/flow-user-registration.png)

#### Admin: manage books
![Manage books flowchart](docs/flow-admin-books.png)

#### Admin: manage customers
![Manage customers flowchart](docs/flow-admin-customers.png)

</details>

These are the original 2021 design diagrams; the final program differs in some details.

## Tech stack

- C, with the Windows console API (`conio.h`, `windows.h`)
- Binary and text file storage, no database
- Code::Blocks project file included

## Getting started

Requires Windows and a C compiler.

**MinGW GCC**

```sh
gcc main.c -o bookshop.exe
```

**Visual Studio (Developer Command Prompt)**

```bat
cl /D_CRT_SECURE_NO_WARNINGS main.c /Fe:bookshop.exe
```

You can also open `BookShop.cbp` in Code::Blocks.

### Configure the admin login and run

There is no default admin account. Set your own credentials, without spaces, in the same PowerShell window:

```powershell
$env:BOOKSHOP_ADMIN_USER = "your_admin_name"
$env:BOOKSHOP_ADMIN_PASSWORD = "your_admin_password"
.\bookshop.exe
```

Data files are created on first run. Log in as admin to add books and discounts, then register as a customer to buy them.

## Limitations

This is a learning project, not production software:

- Payments are simulated. **Do not enter real card details.** Only the last four digits are saved, and the CVC is not.
- Customer passwords are stored in plain text, and "Find Password" displays them.
- It supports one user at a time.

## Credits

Designed and developed by [Pulasthi Tharaka](https://github.com/PulasthiTharaka) as a first-year university project.
