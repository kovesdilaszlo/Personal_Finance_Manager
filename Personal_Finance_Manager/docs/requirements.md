# Personal Finance Manager - Requirements

## 1. Introduction

### 1.1 Purpose

The purpose of the Personal Finance Manager is to provide users with a centralized application for recording, organizing, and analyzing their personal financial activities.

The application enables users to keep track of their income and expenses, organize transactions into categories, define budgets, and review their financial situation through summaries and statistics.

The system is designed to provide a structured alternative to manually tracking financial information using spreadsheets or other unstructured methods.

### 1.2 Scope

The Personal Finance Manager is a web-based application built around a RESTful Web API.

The system covers the management of:

* user accounts;
* income and expense transactions;
* transaction categories;
* budgets;
* financial summaries;
* financial statistics.

The application is responsible for storing and processing financial data belonging to users while ensuring that users can access only the information they are authorized to access.

External banking integrations are not part of the initial scope of the application.

### 1.3 Target Users

The primary users of the system are individuals who want to monitor and manage their personal finances.

The application is intended for users who need to:

* record daily financial transactions;
* monitor their income and expenses;
* categorize their spending;
* establish spending limits;
* review their financial activity;
* understand their overall financial situation.

---

# 2. Functional Requirements

Functional requirements describe what the system must be capable of doing.

## 2.1 User Management

### FR-01 - User Registration

The system shall allow a new user to create an account.

The registration process shall require the necessary user information and shall validate the provided data before creating the account.

The system shall prevent registration when required information is missing or invalid.

### FR-02 - User Authentication

The system shall allow registered users to authenticate themselves using their account credentials.

The system shall reject authentication attempts when invalid credentials are provided.

### FR-03 - User Authorization

The system shall restrict access to protected resources to authenticated users.

Users shall only be able to access and modify financial data belonging to their own account.

### FR-04 - User Information

The system shall store the information required to identify and authenticate users.

Sensitive authentication information shall not be stored in plain text.

---

# 3. Transaction Management

Transactions represent financial activities recorded by users.

A transaction shall contain information such as:

* amount;
* transaction type;
* date;
* category;
* description;
* associated user.

## FR-05 - Create Transaction

The system shall allow an authenticated user to create a new financial transaction.

The transaction shall contain a valid monetary amount and transaction type.

### FR-06 - Transaction Types

The system shall support at least two transaction types:

* income;
* expense.

### FR-07 - View Transactions

The system shall allow authenticated users to retrieve their own transactions.

The system shall not return transactions belonging to another user.

### FR-08 - View Individual Transaction

The system shall allow a user to retrieve the details of a specific transaction.

The system shall verify that the requested transaction belongs to the authenticated user.

### FR-09 - Update Transaction

The system shall allow users to modify their own transactions.

The system shall validate updated transaction data before saving the changes.

### FR-10 - Delete Transaction

The system shall allow users to delete their own transactions.

A user shall not be able to delete another user's transaction.

### FR-11 - Filter Transactions

The system shall allow users to filter transactions based on relevant attributes.

Possible filtering criteria include:

* date;
* transaction type;
* category;
* amount range.

### FR-12 - Sort Transactions

The system shall allow transactions to be sorted based on relevant attributes, such as:

* date;
* amount;
* category.

---

# 4. Category Management

Categories are used to organize financial transactions.

Example expense categories include:

* Food;
* Transportation;
* Housing;
* Entertainment;
* Shopping;
* Utilities.

Example income categories include:

* Salary;
* Freelance;
* Investments;
* Other income.

## FR-13 - Create Category

The system shall allow users to create custom transaction categories.

### FR-14 - View Categories

The system shall allow users to retrieve the categories available to their account.

### FR-15 - Update Category

The system shall allow users to modify their own categories.

### FR-16 - Delete Category

The system shall allow users to delete categories that belong to their account, subject to the application's data integrity rules.

The system shall prevent operations that would result in invalid references to deleted categories.

---

# 5. Budget Management

The budgeting functionality allows users to define spending limits.

## FR-17 - Create Budget

The system shall allow an authenticated user to create a budget.

A budget shall contain information such as:

* budget amount;
* category;
* time period;
* associated user.

### FR-18 - View Budgets

The system shall allow users to view their own budgets.

### FR-19 - Update Budget

The system shall allow users to modify their own budgets.

### FR-20 - Delete Budget

The system shall allow users to delete their own budgets.

### FR-21 - Budget Monitoring

The system shall compare recorded expenses with the corresponding budget limits.

The system shall allow users to determine how much of a budget has been used and how much remains available.

---

# 6. Financial Analysis

The application shall provide basic financial analysis based on the user's recorded transactions.

## FR-22 - Income Summary

The system shall calculate the total income for a selected period.

## FR-23 - Expense Summary

The system shall calculate the total expenses for a selected period.

## FR-24 - Balance Calculation

The system shall calculate the user's financial balance for a selected period.

The balance shall be determined from the difference between income and expenses.

## FR-25 - Category Analysis

The system shall provide information about expenses grouped by category.

This shall allow users to identify the categories responsible for the largest portion of their spending.

## FR-26 - Period-Based Analysis

The system shall allow financial information to be analyzed for a selected time period.

Supported periods may include:

* day;
* week;
* month;
* year;
* custom date range.

---

# 7. Data Management

## FR-27 - Data Persistence

The system shall persist user and financial data in a relational database.

## FR-28 - Data Integrity

The system shall maintain referential integrity between related entities.

For example, a transaction shall reference a valid user and, where applicable, a valid category.

## FR-29 - Data Validation

The system shall validate incoming data before it is persisted.

Invalid data shall not be stored in the database.

## FR-30 - Error Handling

The system shall return appropriate error responses when an operation cannot be completed.

Errors shall use suitable HTTP status codes when exposed through the API.

---

# 8. API Requirements

## FR-31 - RESTful API

The application shall expose its functionality through a RESTful HTTP API.

## FR-32 - HTTP Methods

The API shall use appropriate HTTP methods for operations.

Examples include:

| Method | Purpose       |
| ------ | ------------- |
| GET    | Retrieve data |
| POST   | Create data   |
| PUT    | Update data   |
| DELETE | Delete data   |

## FR-33 - JSON

The API shall use JSON as the primary format for request and response data.

## FR-34 - HTTP Status Codes

The API shall return appropriate HTTP status codes.

Examples include:

| Status Code               | Meaning                                    |
| ------------------------- | ------------------------------------------ |
| 200 OK                    | Request completed successfully             |
| 201 Created               | Resource successfully created              |
| 204 No Content            | Request completed without response content |
| 400 Bad Request           | Invalid request                            |
| 401 Unauthorized          | Authentication required or failed          |
| 403 Forbidden             | User is not authorized                     |
| 404 Not Found             | Requested resource does not exist          |
| 500 Internal Server Error | Unexpected server-side error               |

---

# 9. Non-Functional Requirements

Non-functional requirements describe how the system should operate rather than what functionality it provides.

## 9.1 Security

### NFR-01

The system shall protect authenticated resources from unauthorized access.

### NFR-02

Passwords shall not be stored as plain text.

### NFR-03

Users shall not be able to access another user's financial data by modifying resource identifiers in API requests.

### NFR-04

The application shall validate user input to reduce the risk of invalid or malicious requests.

---

# 10. Performance Requirements

### NFR-05

The system shall respond to normal API requests within an acceptable response time under normal operating conditions.

### NFR-06

Database queries shall retrieve only the data required to fulfil a request.

### NFR-07

Financial calculations shall be performed efficiently enough to support normal user activity without noticeable delays.

---

# 11. Reliability Requirements

### NFR-08

The system shall maintain data consistency when creating, modifying, or deleting financial information.

### NFR-09

Unexpected application errors shall not result in corrupted financial data.

### NFR-10

The application shall provide meaningful error responses when an operation fails.

---

# 12. Maintainability Requirements

### NFR-11

The application shall use a modular architecture that separates different responsibilities.

### NFR-12

Business logic shall be separated from API-specific concerns.

### NFR-13

Database access shall be separated from the application's core business logic.

### NFR-14

The codebase shall follow consistent naming and coding conventions.

### NFR-15

Automated tests shall be used to verify important application functionality.

---

# 13. Usability Requirements

### NFR-16

The application's functionality shall be accessible through clearly defined API endpoints.

### NFR-17

API responses shall use a consistent structure.

### NFR-18

Validation errors shall provide sufficient information for the client to understand what went wrong.

---

# 14. Data Privacy Requirements

### NFR-19

Financial information shall be treated as user-specific data.

### NFR-20

The application shall prevent unauthorized users from retrieving another user's financial information.

### NFR-21

The system shall store only the information necessary for the application's functionality.

---

# 15. User Roles

The initial version of the application shall use a simple user authorization model.

## Regular User

A regular user shall be able to:

* manage their own account;
* create transactions;
* view their transactions;
* modify their transactions;
* delete their transactions;
* manage categories;
* manage budgets;
* view their financial summaries.

A regular user shall not be able to:

* access another user's transactions;
* modify another user's financial data;
* delete another user's financial data.

Additional administrative roles may be introduced in future versions.

---

# 16. Use Cases

## UC-01 - Register Account

**Actor:** User

**Precondition:** The user does not have an existing account.

**Main Flow:**

1. The user provides the required registration information.
2. The system validates the information.
3. The system creates the user account.
4. The system confirms successful registration.

**Alternative Flow:**

If the provided information is invalid or the account already exists, the system rejects the registration and returns an appropriate error.

---

## UC-02 - Log In

**Actor:** User

**Precondition:** The user has a registered account.

**Main Flow:**

1. The user provides their credentials.
2. The system validates the credentials.
3. The system authenticates the user.
4. The system provides the required authentication information.
5. The user can access protected functionality.

---

## UC-03 - Create Transaction

**Actor:** Authenticated User

**Precondition:** The user is authenticated.

**Main Flow:**

1. The user provides transaction information.
2. The system validates the information.
3. The system associates the transaction with the authenticated user.
4. The system stores the transaction.
5. The system returns the created transaction.

---

## UC-04 - View Financial Summary

**Actor:** Authenticated User

**Precondition:** The user is authenticated.

**Main Flow:**

1. The user selects a time period.
2. The system retrieves the user's relevant transactions.
3. The system calculates income and expenses.
4. The system calculates the resulting balance.
5. The system returns the financial summary.

---

## UC-05 - Manage Budget

**Actor:** Authenticated User

**Precondition:** The user is authenticated.

**Main Flow:**

1. The user creates or selects a budget.
2. The user specifies the budget amount and period.
3. The system validates the budget.
4. The system stores or updates the budget.
5. The system calculates the current budget usage based on recorded expenses.

---

# 17. Constraints

The initial version of the system has the following constraints:

* The application requires a relational database.
* The initial version does not directly connect to external banking systems.
* Financial transactions must be entered manually unless an import mechanism is implemented later.
* Access to financial information requires user authentication.
* The application is primarily designed for individual personal finance management.

---

# 18. Future Requirements

The following features are outside the initial scope but may be implemented in future versions:

* recurring transactions;
* CSV transaction import;
* bank account integration;
* automatic transaction synchronization;
* financial goals;
* investment tracking;
* notifications;
* advanced financial reports;
* data export;
* mobile application;
* multi-currency support;
* currency conversion;
* recurring budgets;
* AI-assisted financial analysis.

These features are considered potential extensions and are not required for the initial version of the system.

---

# 19. Requirements Traceability

The requirements shall be used as a reference throughout the development process.

Each major requirement should be traceable to one or more implementation components and tests.

For example:

| Requirement               | Implementation             | Test                        |
| ------------------------- | -------------------------- | --------------------------- |
| FR-01 User Registration   | Authentication service     | Registration tests          |
| FR-05 Create Transaction  | Transaction service        | Transaction creation tests  |
| FR-07 View Transactions   | Transaction API            | Transaction retrieval tests |
| FR-09 Update Transaction  | Transaction service        | Update tests                |
| FR-10 Delete Transaction  | Transaction service        | Delete tests                |
| FR-21 Budget Monitoring   | Budget service             | Budget calculation tests    |
| FR-24 Balance Calculation | Financial analysis service | Balance calculation tests   |
| NFR-03 Data isolation     | Authorization logic        | Authorization tests         |

---

# 20. Acceptance Criteria

The initial version of the Personal Finance Manager can be considered functionally complete when:

* users can create and access their accounts;
* authenticated users can create, view, update, and delete their own transactions;
* transactions can be categorized;
* users can create and manage budgets;
* financial summaries can be calculated;
* users cannot access another user's financial information;
* invalid requests are rejected appropriately;
* important functionality is covered by automated tests;
* the API provides consistent HTTP and JSON responses;
* application data is persisted reliably in the database.
