# Sales Analysis Application

## Product Requirements Document (PRD)

### Introduction

#### Purpose of the Document
This document outlines the requirements for the development of a web-based Sales Analysis Application that will implement the CQRS (Command Query Responsibility Segregation) pattern. The application will differentiate between command operations (such as sales registration and deletion) and query operations (report generation) to optimize performance and ensure data integrity.

#### Scope
The Sales Analysis Application will allow users to:
- Register and delete sales records.
- Generate graphical and tabular reports based on the registered sales data.

The focus of the application is to optimize read operations (for generating reports) while ensuring the integrity of write operations (sales registration and deletion).

---

### Product Overview

The Sales Analysis Application will provide functionality to handle and analyze sales data efficiently, ensuring separation of concerns between write and read operations. Users will be able to register and delete sales, and generate detailed reports with statistics on sales over a specified time range.

#### Features and Requirements

- **Record Sales:**
  - A web form will allow users to input details of a sale, including:
    - Sale ID
    - Product(s)
    - Quantity
    - Total price
    - Date of sale
  - The system will store this data in the database and flag it using an `isDelete` field for future soft deletion.

- **Soft Delete:**
  - Users can mark sales as deleted via a soft delete operation using the `isDelete` field.
  - This will preserve the record in the database while hiding it from active views.

- **Graphical Reports:**
  - The application will generate graphical reports, including:
    - Total sales
    - Daily and monthly sales averages
    - Sales trends over specific date ranges

- **Tabular Reports:**
  - Users can view sales statistics in table format, with options to filter by date range for aggregated details.

- **Sales History:**
  - The application will maintain a complete history of sales transactions (including soft deleted records).
  - The history will display sales details such as:
    - Product
    - Quantity
    - Price
    - Date
  - Deleted sales will be visibly flagged as soft deleted.

---

### Limitations and Exclusions

- **Out-of-Scope Operations:**
  - The application will not support:
    - Refunds or sales returns.
    - Physical deletion of sales records (all deletions will be soft).
    - Predictive sales analysis.

---

### Technical Considerations

- **Platform:** 
  - The application will be developed as a web-based platform accessible from standard web browsers.

- **Frontend**
   - React
   - Node.js
- **Database:** 
  - Firebase

- **Libraries:** 
  - Graphics libraries for visualizing statistical reports will be included but are yet to be defined.

- **Architecture Pattern:**
  - The application will follow the CQRS (Command Query Responsibility Segregation) pattern to separate:
    - Command operations: Sales registration and deletion.
    - Query operations: Report generation.

---
