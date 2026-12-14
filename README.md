# FinCentral – Digital Banking Management System

<p align="center">
  <strong>A Smart and User-Friendly Digital Banking Platform</strong>
</p>

<p align="center">
  Built with React.js, JavaScript, and MySQL
</p>

---

## 1. Overview

**FinCentral** is a digital banking management application designed to simplify and organise essential banking activities through a single, user-friendly platform.

The application provides a centralised interface where users can explore banking services, manage account-related information, handle beneficiaries, access card services, perform fund-transfer workflows and view transaction-related information.

Developed as part of the FEE-II and DBMS coursework, FinCentral combines modern frontend development with relational database design to demonstrate the practical implementation of banking operations and database management concepts.

---

## 2. Key Features

### User Authentication and Profile
- User registration and login functionality.
- User profile management.
- Authentication state management.

### Dashboard
- Centralised banking dashboard.
- Easy navigation between banking modules.
- Overview of available banking services.

### Account Management
- Account information and management.
- Banking service details.
- Account-related information management.

### Cards Management
- Card-related information and services.
- Dedicated cards section.

### Beneficiary Management
- Add and manage beneficiaries.
- Organised beneficiary information.

### Fund Transfers
- Fund-transfer functionality and workflow.
- Transaction-related information.

### Loans and Lifestyle
- Dedicated loans section.
- Lifestyle-related banking services.

### Bill Payments
- Bill-payment functionality.
- Organised payment information.

### Fixed and Recurring Deposits
- Fixed Deposit (FD) services.
- Recurring Deposit (RD) services.

### Notifications
- Banking notifications.
- Activity-related updates.

### GST and Administration
- GST-related section.
- Administrative functionality.

---

## 3. Project Screenshots

Explore the FinCentral application interface and its different banking modules.

### 3.1 Login and Registration

<p align="center">
  <img src="https://github.com/user-attachments/assets/4263147d-2085-447d-a0b1-0a715414bf20" alt="FinCentral Login and Registration" width="900"/>
</p>

### 3.2 Dashboard

<p align="center">
  <img src="https://github.com/user-attachments/assets/7fddea20-020e-478d-9ffd-32a8411d2d44" alt="FinCentral Dashboard" width="900"/>
</p>

### 3.3 Cards Management

<p align="center">
  <img src= "https://github.com/user-attachments/assets/2275167e-75c8-45f5-ac64-1248105193b2"alt="Cards Management" width="900"/>
</p>

### 3.4 Beneficiary Management

<p align="center">
  <img src="https://github.com/user-attachments/assets/68864eed-b504-450d-b57a-eb9cb504cb7e" alt="Beneficiary Management" width="900"/>
</p>

### 3.5 Transactions

<p align="center">
  <img src="https://github.com/user-attachments/assets/6553cfb5-3604-49d3-948c-ab5bccef37f9" alt="Transaction Management" width="900"/>
</p>

### 3.6 Bill Payments

<p align="center">
  <img src="https://github.com/user-attachments/assets/1896c43b-ffb4-400a-9bdd-a047cecbf5f0" alt="Bill Payments" width="900"/>
</p>

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| React.js 18 | Building interactive user interfaces |
| JavaScript | Application logic |
| Vite | Development server and build tool |
| React Router DOM v6 | Navigation and routing |
| CSS3 | Styling and responsive layouts |
| Lucide React | Icons and visual elements |
| Context API | Global state management |
| LocalStorage | Demo authentication and data persistence |
| MySQL | Relational database management |
| MySQL Workbench | Database design and SQL operations |

---

## 5. Project Architecture

The project follows a modular React architecture to maintain code organisation, reusability and easier maintenance.

```text
FeeProject-1/
│
├── node_modules/
│
├── screenshots/
│   ├── home.png
│   ├── login.png
│   ├── dashboard.png
│   ├── accounts.png
│   ├── cards.png
│   ├── beneficiaries.png
│   ├── transfers.png
│   ├── transactions.png
│   ├── bill-payments.png
│   └── profile.png
│
├── src/
│   ├── components/
│   │   └── Reusable UI components
│   │
│   ├── context/
│   │   └── Global state management
│   │
│   ├── pages/
│   │   └── Application pages and modules
│   │
│   ├── utils/
│   │   └── Utility functions
│   │
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── toast.css
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
│
└── README.md
```

### Architecture Explanation

- **components:** Contains reusable interface components.
- **context:** Manages shared application state using React Context API.
- **pages:** Contains different application screens and banking modules.
- **utils:** Contains reusable helper functions.
- **App.jsx:** Main application component.
- **main.jsx:** Application entry point.
- **App.css / index.css:** Application styling.
- **vite.config.js:** Vite configuration.

---

## 6. Database Management System

FinCentral also includes a relational database component developed using MySQL Workbench.

**Database Name:** `FinCentralDB`

The database is designed to organise banking-related information using relational tables, primary keys, foreign keys and constraints.

### Main Database Tables

| Table | Description |
|---|---|
| customers | Stores customer information |
| accounts | Maintains bank account details |
| beneficiaries | Stores beneficiary information |
| cards | Maintains card-related records |
| transactions | Stores transaction details |
| fund_transfers | Maintains fund-transfer records |
| bill_payments | Stores bill-payment information |
| deposits | Maintains FD and RD information |
| notifications | Stores customer notifications |

### SQL Concepts Implemented

- Database creation and table management.
- Primary and Foreign Keys.
- Data Integrity Constraints.
- Normalization (1NF, 2NF, 3NF and BCNF).
- SQL Joins and Subqueries.
- GROUP BY and Aggregate Functions.
- Views.
- Stored Procedures.
- Stored Functions.
- Triggers.
- Cursors.
- Transaction Management and ACID Properties.

---

## 7. Application Workflow

1. Users access the FinCentral application.
2. Users register or log in through the authentication interface.
3. After authentication, users access the main dashboard.
4. The dashboard provides navigation to different banking modules.
5. Users can explore account management, cards, beneficiaries and banking services.
6. Fund-transfer and bill-payment modules provide banking operation workflows.
7. Users can explore loan, deposit and lifestyle-related services.
8. Notifications provide updates about application activities.

---

## 8. Installation and Setup

### Prerequisites

Make sure the following are installed:

- Node.js
- npm (Node Package Manager)
- Visual Studio Code
- MySQL Server
- MySQL Workbench (for database operations)

### Step 1: Clone the Repository

```bash
git clone https://github.com/g5-1246/FeeProject.git
```

### Step 2: Navigate to the Project Directory

```bash
cd FeeProject-1
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Development Server

```bash
npm run dev
```

### Step 5: Open the Application

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173/
```

The FinCentral application will now be available in your browser.

---

## 9. Team Contributions

FinCentral was developed collaboratively, with different team members responsible for individual banking modules.

| Team Member | Responsibilities |
|---|---|
| Harshita | Team Leader, Project Coordination and Integration |
| Mayank | Accounts, Services,GST, Cards and Admin |
| Rudransh | Loans and Lifestyle |
| Shruti | Settings and notifications |

---

## 10. Future Enhancements

- Integration of a secure backend API.
- Direct integration between the React frontend and MySQL database.
- Enhanced authentication and role-based access control.
- Real-time transaction updates.
- Secure payment gateway integration.
- Advanced banking analytics and reports.
- Automated testing and improved application security.

---

## 11. Project Objective

The primary objective of FinCentral is to demonstrate the development of a digital banking management platform by combining frontend technologies with database management concepts.

The project provides practical experience in React development, component-based architecture, state management, application routing, relational database design and advanced SQL operations.

It demonstrates how modern web technologies and database concepts can work together to organise and manage digital banking services.

---

<p align="center">   <strong>FinCentral – Simplifying Banking, Empowering Digital Finance.</strong> </p>
