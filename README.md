<div align="center">

# 🧠 Brain Of Company API

**A RESTful ASP.NET Core 8 backend for running a company's core operations: employees, payroll, attendance, departments, dependents, inventory, and sales invoices.**

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-100%25-239120?logo=csharp&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0.7-6DB33F)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20Bearer-000000?logo=jsonwebtokens)
![Swagger](https://img.shields.io/badge/Docs-Swagger-85EA2D?logo=swagger&logoColor=black)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Data Model](#-data-model)
- [Business Rules](#-business-rules)
- [Getting Started](#-getting-started)
- [Authentication](#-authentication)
- [API Reference](#-api-reference)
- [Validation](#-validation)
- [Documentation](#-documentation)
- [Roadmap](#-roadmap)
- [Contributors](#-contributors)

---

## 📖 Overview

**Brain Of Company** is the backend "brain" of a business. It gives admins one secured API to:

- Manage the **employee lifecycle**: hiring, updating, soft-deleting (firing), and rehiring.
- Track **daily attendance** and calculate attendance and absence trends.
- Calculate **salaries** from days attended plus a sales-based bonus.
- Organize **departments**, their managers, and the minimum attendance each one requires.
- Link employees to their **dependents** (family members).
- Run **inventory** (categories and products) with stock alerts and best-seller reports.
- Record **sales invoices**, which feed into total sales and employee bonuses.

Every business endpoint is protected with **JWT Bearer authentication**, and only admins can log in.

---

## ✨ Key Features

| Area | What it does |
| --- | --- |
| 🔐 **Admin & Auth** | Admin login that issues a JWT. Passwords are hashed with BCrypt. Admins can be added, updated (old password required) and deleted. |
| 👥 **Employees** | Full CRUD keyed by a 14-digit SSN. Deleting is a soft delete that records the firing date. Re-adding a fired SSN reactivates the employee. |
| 💰 **Payroll** | Salary for one employee and the company-wide salary total from a given start date. |
| 📈 **HR Analytics** | Hiring rate and firing rate grouped by day. |
| 📅 **Attendance** | One record per employee per day. Filter by date, by SSN, by one day or by a date range. Daily attendance and absence rates. |
| 🏢 **Departments** | Name, location, manager SSN and minimum attendance days per month. View the working employees and the manager. Names and manager SSNs must be unique. |
| 👨‍👩‍👧 **Dependents** | Manage dependents and the many-to-many link between employees and dependents. |
| 📦 **Inventory** | Categories and products with real stock and sold quantity. Top-10 best sellers, low-stock alert (20 or fewer units), and product soft delete. |
| 🧾 **Invoices** | Record sales (stock is checked first), filter by date or date range, and calculate total sales for a period. |
| 📘 **Swagger UI** | Interactive API docs with a built-in **Authorize** button for JWT (Development environment). |

---

## 🛠 Tech Stack

| Category | Technology |
| --- | --- |
| Framework | ASP.NET Core Web API on **.NET 8** (`net8.0`) |
| Language | C# (nullable and implicit usings enabled) |
| ORM | Entity Framework Core **8.0.7** (SQL Server provider and Tools) |
| Database | Microsoft SQL Server |
| Authentication | `Microsoft.AspNetCore.Authentication.JwtBearer` **8.0.12** |
| Password hashing | `BCrypt.Net` **0.1.0** |
| API docs | `Swashbuckle.AspNetCore` **6.4.0** (Swagger / OpenAPI) |
| Patterns | N-tier architecture, Generic Repository, Unit of Work, DTOs, custom validation attributes |

---

## 🏗 Architecture

The solution follows an **N-tier (layered) architecture**. Controllers never talk to `DbContext` directly. They go through `IUnitOfWork`, which exposes a repository for each entity and a single `Save()`.

```
┌──────────────────────────────────────────────┐
│  Brain_API  (Presentation layer)             │
│  Controllers · DTOs · Validation · JWT       │
└──────────────────────┬───────────────────────┘
                       │  IUnitOfWork
┌──────────────────────▼───────────────────────┐
│  Brain_DAL  (Data access layer)              │
│  AppDBContext · Repository<T> · UnitOfWork   │
│  EF Core Migrations                          │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│  Brain_Entities  (Domain layer)              │
│  Models · Repository interfaces              │
└──────────────────────┬───────────────────────┘
                       ▼
                 SQL Server
```

**Dependency injection** is set up in `Program.cs`:

- `AppDBContext` uses SQL Server with the `con` connection string.
- `IUnitOfWork → UnitOfWork` (transient).
- `JwtService` (transient).
- CORS policy `MyPolicy` allows any origin, method and header.

---

## 📂 Project Structure

```
Brain_Of_Company/
├── Brain_Of_Company/
│   └── Brain_Of_Company_Solution/
│       ├── Brain_Of_Company_Solution.sln
│       │
│       ├── Brain_API/                       # Presentation layer
│       │   ├── Controllers/
│       │   │   ├── APIBaseController.cs     # Base class that injects IUnitOfWork
│       │   │   ├── AdminController.cs
│       │   │   ├── AttendanceController.cs
│       │   │   ├── CategoryController.cs
│       │   │   ├── DepartmentController.cs
│       │   │   ├── DependentController.cs
│       │   │   ├── EmployeeController.cs
│       │   │   ├── EmployeeDependantController.cs
│       │   │   ├── InvoiceController.cs
│       │   │   └── ProductController.cs
│       │   ├── DTO/                         # Request/response DTOs and validation attributes
│       │   ├── Services/
│       │   │   └── JWTService.cs            # Token generation
│       │   ├── Properties/
│       │   ├── Program.cs                   # DI, auth, CORS, Swagger
│       │   ├── appsettings.json
│       │   └── Brain_API.csproj
│       │
│       ├── Brain_DAL/                       # Data access layer
│       │   ├── Data/                        # AppDBContext
│       │   ├── Migrations/                  # EF Core migrations
│       │   └── Repo/
│       │       ├── Repository.cs            # Generic repository
│       │       └── UnitOfWork.cs
│       │
│       ├── Brain_Entities/                  # Domain layer
│       │   ├── Models/                      # Entity classes
│       │   └── interfaces/                  # IUnitOfWork and repository contracts
│       │
│       └── ConsoleApp1/                     # Helper/utility console app
│
├── Brain_Of_Company.docx                    # SRS (Software Requirements Specification)
└── README.md
```

---

## 🗃 Data Model

| Entity | Key | Main fields | Relationships |
| --- | --- | --- | --- |
| **Employee** | `SSN` (string, 14 digits) | Name, DateOfBirth, DateOfHiring, DateOfFiring?, SalaryPerDay, PercentageOfBonus, Phone, Email, Gender, Country, City, Street, IsDeleted | Belongs to a **Department** (works in), may **manage** one Department, has many **Attendances**, many-to-many **Dependents**, optional **Admin** account |
| **Department** | `Id` | Name, Location, ManagerSSN?, MinimumDaysToAttendancePerMonth | Many working **Employees**, one optional manager (**Employee**) |
| **Attendance** | `Id` | DateOfDay, EmployeeSSN, IsAttended | Belongs to an **Employee** |
| **Dependent** | `Id` | Name | Many-to-many with **Employee** |
| **Dependent_Employee** | (DependentId, EmployeeSSN) | — | Join table between **Employee** and **Dependent** |
| **Admin** | `SSN` | Password (BCrypt hash) | One-to-one with **Employee** |
| **Category** | `Id` | Name | Has many **Products** |
| **Product** | `Id` | Name, Price, DOA (date of arrival), DOD? (date of departure), RealQuantities, SoldQuantities, IsDeleted | Belongs to a **Category**, has many **Invoices** |
| **Invoice** | `Id` | DOS (date of sale), Price, Quantities, IsDeleted | Belongs to a **Product** |

```
Department 1 ──< Employee >── Dependent_Employee ──< Dependent
    │ manager       │ 1
    └───── 1 ───────┤
                    ├──< Attendance
                    └── 1 Admin

Category 1 ──< Product 1 ──< Invoice
```

---

## 📐 Business Rules

### 💰 Salary calculation

`GET /api/Employee/GetSalaryOfEmployee?SSN=...&startDate=...`

```
Salary = (Days attended since startDate × SalaryPerDay)
       + (PercentageOfBonus × Total sales since startDate)
```

- **Days attended** counts the employee's attendance records with `IsAttended = true` on or after `startDate`.
- **Total sales** is `Σ (Invoice.Price × Invoice.Quantities)` across **all** invoices on or after `startDate`.
- `startDate` cannot be in the future.

`GET /api/Employee/GetTotalSalary?startDate=...` applies the same formula to every employee and returns `{ totalSalary, countOfEmployee }`.

### 👥 Employee lifecycle

- **Hiring:** `DateOfHiring` is set automatically to the current date and time.
- **Firing (DELETE):** a soft delete that sets `IsDeleted = true` and `DateOfFiring = now`. It also:
  - removes the employee as manager of any department,
  - deletes their admin account, if they have one,
  - removes all of their dependent links.
- **Rehiring:** adding an SSN that belongs to a fired employee reactivates that record. Dependents must be linked again.
- Fired employees are hidden from employee lists and lookups.

### 📅 Attendance

- Each employee can have **only one attendance record per day**. A second one is rejected.
- `DateOfDay` is set automatically to the time the record is created.
- On update, moving a record to another SSN is blocked if that employee already has a record for the same day.
- SSN-based queries require a 14-character SSN and dates that are not in the future.

### 📦 Inventory & sales

- Product and category names must be unique. A soft-deleted product name can be reused.
- **Low-stock alert:** products with `RealQuantities ≤ 20`.
- **Top selling:** the top 10 products by `SoldQuantities`.
- An invoice is rejected if the requested quantity is larger than the product's available stock.
- Products and invoices are soft-deleted (`IsDeleted`). Categories are hard-deleted.

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/) (LocalDB, Express, Developer or a hosted instance)
- EF Core CLI tools:
  ```bash
  dotnet tool install --global dotnet-ef
  ```

### 1. Clone the repository

```bash
git clone https://github.com/omargomah/Brain_Of_Company.git
cd Brain_Of_Company/Brain_Of_Company/Brain_Of_Company_Solution
```

### 2. Configure `Brain_API/appsettings.json`

> ⚠️ The connection string key **must be `con`**, and the JWT section needs `Key`, `Issuer` **and** `Audience`.

```json
{
  "ConnectionStrings": {
    "con": "Server=YOUR_SERVER;Database=BrainOfCompanyDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True;"
  },
  "Jwt": {
    "Key": "YOUR_LONG_RANDOM_SECRET_KEY_AT_LEAST_32_CHARACTERS",
    "Issuer": "BrainOfCompany",
    "Audience": "BrainOfCompanyClients"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

💡 To keep secrets out of source control, use **User Secrets** for local development:

```bash
cd Brain_API
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:con" "Server=...;Database=...;"
dotnet user-secrets set "Jwt:Key" "your-secret-key"
```

### 3. Create the database

```bash
dotnet ef database update --project Brain_DAL --startup-project Brain_API
```

### 4. Run the API

```bash
dotnet run --project Brain_API
```

Then open Swagger UI at `https://localhost:<port>/swagger`. The port is listed in `Brain_API/Properties/launchSettings.json`.

### 5. Create the first admin

Adding an admin (`POST /api/Admin`) needs a valid token, so the **first admin has to be inserted directly into the database**:

1. Insert an **Employee** row for that person, since an admin is linked to an employee by SSN.
2. Insert an **Admin** row with the same SSN and a **BCrypt hash** of the password, not the plain text.
3. Log in with `POST /api/Admin/Login`.

---

## 🔐 Authentication

1. **Log in**

   ```http
   POST /api/Admin/Login
   Content-Type: application/json

   {
     "ssn": "12345678901234",
     "password": "YourPassword"
   }
   ```

   **Response**

   ```json
   {
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "expiration": "2026-01-01T20:00:00Z"
   }
   ```

2. **Call protected endpoints** by adding this header:

   ```
   Authorization: Bearer <token>
   ```

3. **In Swagger:** click **Authorize** and enter `Bearer <token>`.

Tokens are validated for issuer, audience, lifetime and signing key. The login response reports an expiration **8 hours** after login.

---

## 📡 API Reference

> All routes start with `/api`. 🔒 = requires a JWT.

### 🔑 Admin — `/api/Admin`

| Method | Endpoint | Auth | Description |
| --- | --- | :---: | --- |
| POST | `/Admin/Login` | — | Log in with SSN and password and get a JWT |
| GET | `/Admin/GetAll` | 🔒 | List all admins with their employee details |
| POST | `/Admin` | 🔒 | Add an admin (password is hashed) |
| PUT | `/Admin` | 🔒 | Update SSN and password (old password required) |
| DELETE | `/Admin?SSN=` | 🔒 | Delete an admin |

### 👥 Employee — `/api/Employee` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Employee/GetAllEmployees` | List active employees |
| GET | `/Employee/GetEmployeeBySSN?SSN=` | Full employee details |
| GET | `/Employee/GetDependentsEmployeeBySSN?SSN=` | An employee's dependents |
| GET | `/Employee/GetSalaryOfEmployee?SSN=&startDate=` | Calculate one employee's salary |
| GET | `/Employee/GetTotalSalary?startDate=` | Total payroll and employee count |
| GET | `/Employee/GetRateOfHiring` | Number of hires per day |
| GET | `/Employee/GetRateOfFiring` | Number of firings per day |
| POST | `/Employee` | Add (or rehire) an employee |
| PUT | `/Employee` | Update an employee (SSN can be changed using `OldSSN` and `NewSSN`) |
| DELETE | `/Employee?SSN=` | Soft-delete (fire) an employee |

### 📅 Attendance — `/api/Attendance` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Attendance/GetAll` | All attendance records |
| GET | `/Attendance/GetAttendanceById?id=` | One record with employee info |
| GET | `/Attendance/GetAttendanceByDate?date=` | Records for a date |
| GET | `/Attendance/GetAttendanceByEmployeeSSN?SSN=` | An employee's attendance history |
| GET | `/Attendance/GetAttendanceByEmployeeSSNInSpecificDay?SSN=&Date=` | An employee's record for one day |
| GET | `/Attendance/GetAttendanceByEmployeeSSNInRangeOfDays? SSN=&startDate=&endDate=` | An employee's records in a date range |
| GET | `/Attendance/GetRateOfAttendance` | Number of employees present per day |
| GET | `/Attendance/GetTheAbsenceRate` | Number of employees absent per day |
| POST | `/Attendance` | Record today's attendance |
| PUT | `/Attendance` | Update a record |
| DELETE | `/Attendance?id=` | Delete a record |

### 🏢 Department — `/api/Department` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Department/GetAllDEP` | List departments |
| GET | `/Department/GetOneDEP?id=` | A department with its working employees and manager |
| GET | `/Department/GetDEPManager?id=` | A department's manager |
| POST | `/Department` | Add a department |
| PUT | `/Department` | Update a department (unique name and manager SSN) |
| DELETE | `/Department?id=` | Delete a department |

### 👨‍👩‍👧 Dependent — `/api/Dependent` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Dependent/GetAll` | List dependents |
| GET | `/Dependent/GetOne?id=` | A dependent with linked active employees |
| POST | `/Dependent` | Add a dependent |
| PUT | `/Dependent` | Rename a dependent |
| DELETE | `/Dependent?id=` | Delete a dependent |

### 🔗 Employee ↔ Dependent — `/api/EmployeeDependant` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/EmployeeDependant/GetAll` | All employee–dependent links |
| GET | `/EmployeeDependant/GetByEmployeeSSN?employeeSSN=` | Links for one employee |
| POST | `/EmployeeDependant/AddDependent` | Link a dependent to an employee |
| PUT | `/EmployeeDependant/EditDependent` | Change a link |
| DELETE | `/EmployeeDependant/DeleteDependent?dependentId=&employeeSSN=` | Remove a link |

### 🗂 Category — `/api/Category` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Category/GetAll` | List categories |
| GET | `/Category/GetByName?name=` | Find a category by name |
| GET | `/Category/GetProductByCategory?id=` | Products in a category |
| GET | `/Category/GetProductsCountInCategory?id=` | Number of products in a category |
| POST | `/Category/AddCategory` | Add a category (unique name) |
| PUT | `/Category/EditCategory` | Rename a category |
| DELETE | `/Category/DeleteCategory` | Delete a category by name (request body) |
| DELETE | `/Category/DeleteCategoryById?id=` | Delete a category by id |

### 📦 Product — `/api/Product` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Product/GetAll` | List active products |
| GET | `/Product/GetProductWithCategoryName` | Products with their category names |
| GET | `/Product/GetByName?name=` | Find a product by name |
| GET | `/Product/GetTopSelling` | Top 10 best-selling products |
| GET | `/Product/AlertLowStock` | Products with 20 or fewer units in stock |
| POST | `/Product/AddProduct` | Add a product |
| PUT | `/Product/EditProduct` | Update a product |
| DELETE | `/Product/DeleteProduct` | Soft-delete a product by name (request body) |
| DELETE | `/Product/DeleteProductById?id=` | Soft-delete a product by id |

### 🧾 Invoice — `/api/Invoice` 🔒

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/Invoice/GetAll` | List invoices |
| GET | `/Invoice/GetInvoiceWithProductName` | Invoices with product names |
| GET | `/Invoice/GetByDateOfSale?dos=` | Invoice for an exact sale date and time |
| GET | `/Invoice/GetInvoicesByDateRange?startDate=&endDate=` | Invoices in a date range |
| GET | `/Invoice/CalculateTotalSales?startDate=&endDate=` | Total sales for a period |
| POST | `/Invoice/AddProduct` | Create an invoice (stock is checked first) |
| PUT | `/Invoice/EditInvoice` | Update an invoice |
| DELETE | `/Invoice/DeleteProductById?id=` | Soft-delete an invoice |

> ℹ️ The invoice create and delete routes are currently named `AddProduct` and `DeleteProductById`. They create and delete **invoices**.

### Example: add an employee

```http
POST /api/Employee
Authorization: Bearer <token>
Content-Type: application/json

{
  "ssn": "29801011234567",
  "name": "Ahmed Ali",
  "email": "ahmed@company.com",
  "phone": "01000000000",
  "gender": "Male",
  "dateOfBirth": "1998-01-01",
  "country": "Egypt",
  "city": "Cairo",
  "street": "Tahrir St.",
  "salaryPerDay": 500,
  "percentageOfBonus": 0.01,
  "departmentId": 1
}
```

---

## ✅ Validation

Requests are validated with DataAnnotations and custom attributes in `Brain_API/DTO`:

| Attribute | Purpose |
| --- | --- |
| `CheckSSNISExistValidationAttribute` | Makes sure the SSN belongs to an existing employee |
| `CheckIsUniqueValidationAttribute` | Enforces unique values (for example, department name or manager SSN) |
| `CheckIdOfDepartmentExistValidationAttribute` | Makes sure the referenced department exists |
| `CheckPasswordIsValid` | Enforces the admin password rules |

Invalid requests return **400 Bad Request** with the model-state errors. Lookups that find nothing return **404 Not Found** with a message.

---

## 📚 Documentation

- **SRS:** [`Brain_Of_Company.docx`](./Brain_Of_Company.docx), the Software Requirements Specification for the project.
- **Swagger / OpenAPI:** available at `/swagger` when running in the Development environment.

---

## 🗺 Roadmap

- [ ] Role-based authorization (Admin, HR, Sales)
- [ ] Middleware that blocks soft-deleted employees (started in `SoftDeleteOfEmployeeMiddleWare.cs`)
- [ ] Decrease product stock and increase sold quantity automatically when an invoice is created
- [ ] Per-employee sales attribution for bonuses
- [ ] Pagination and filtering on list endpoints
- [ ] Unit and integration tests
- [ ] Docker and docker-compose setup
- [ ] Database seeding for the first admin

---

## 👨‍💻 Contributors

| | Name | GitHub |
| --- | --- | --- |
| 👤 | **Omar Gomaa** | [@omargomah](https://github.com/omargomah) |
| 👤 | **Sherif Elgendy** | [@Sherifelgendy2027](https://github.com/Sherifelgendy2027) |

---

<div align="center">

⭐ If you find this project useful, consider giving it a star!

</div>
