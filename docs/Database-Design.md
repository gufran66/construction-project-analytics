# Construction Project Performance & Cost Control Analytics

## Database Design

## 1. Database Overview

The ConstructionAnalytics database will be developed using Microsoft SQL Server. It will store fictional construction project data, including project details, budgets, costs, purchase orders, supplier information, material consumption and project progress.

The database will be designed to represent how information is stored in a construction ERP system.

## 2. Database Architecture

The solution will consist of three layers.

| Layer | Technology | Purpose |
|---|---|---|
| Source Layer | SQL Server Tables | Store master data and business transactions |
| Reporting Layer | SQL Server Views | Prepare and organise data for reporting |
| Analytics Layer | Power BI | Create data models, calculations and dashboards |

## 3. Database Entities and Granularity

The database will contain two main types of tables: master tables and transaction tables.

### 3.1 Master Tables

Master tables will store basic information that is used across different business transactions.

| Table Name | Description | Granularity |
|---|---|---|
| Projects | Construction project details | One row per project |
| Suppliers | Supplier details | One row per supplier |
| Materials | Material master details | One row per material |
| MaterialCategories | Material classifications | One row per material category |
| CostCategories | Project expense classifications | One row per cost category |
| UnitsOfMeasure | Units used to measure materials | One row per unit of measurement |

### 3.2 Transaction Tables

Transaction tables will store information related to project activities and business transactions.

| Table Name | Description | Granularity |
|---|---|---|
| ProjectBudgets | Approved budget allocations | One row per project and cost category |
| ProjectCosts | Actual project expenses | One row per cost transaction |
| ProjectProgress | Planned and actual project progress | One row per project per reporting month |
| PurchaseOrderHeaders | General purchase order details | One row per purchase order |
| PurchaseOrderLines | Materials ordered through purchase orders | One row per purchase order line |
| GoodsReceipts | Materials received from suppliers | One row per receipt transaction against a purchase order line |
| MaterialConsumption | Materials consumed by projects | One row per material consumption transaction |

### 3.3 Design Considerations

- Each master record will have a unique identifier.
- Transaction tables will reference the relevant master tables.
- Purchase order headers and lines will be maintained separately.
- Multiple goods receipts can be recorded against a single purchase order line.
- Material purchases, receipts and consumption will be recorded separately.
- Project progress will be recorded monthly to allow historical analysis.
- Financial values will be stored in KWD.

## 4. Table Structure

### 4.1 Projects

Stores basic information about each construction project.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| ProjectID | INT | PK | No | Unique project identifier |
| ProjectCode | VARCHAR(20) | Unique | No | Project reference code |
| ProjectName | NVARCHAR(200) | - | No | Name of the project |
| ProjectType | VARCHAR(50) | - | No | Type of construction project |
| Location | NVARCHAR(100) | - | No | Project location |
| PlannedStartDate | DATE | - | No | Planned project start date |
| ActualStartDate | DATE | - | Yes | Actual project start date |
| PlannedEndDate | DATE | - | No | Expected completion date |
| ActualEndDate | DATE | - | Yes | Actual completion date |
| ProjectStatus | VARCHAR(20) | - | No | Current project status |
| CreatedDate | DATETIME2 | - | No | Record creation date |

### 4.2 Suppliers

Stores information about suppliers providing materials to the company.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| SupplierID | INT | PK | No | Unique supplier identifier |
| SupplierCode | VARCHAR(20) | Unique | No | Supplier reference code |
| SupplierName | NVARCHAR(200) | - | No | Name of the supplier |
| Country | NVARCHAR(100) | - | No | Supplier country |
| City | NVARCHAR(100) | - | Yes | Supplier city |
| PaymentTermsDays | INT | - | No | Agreed payment period in days |
| IsActive | BIT | - | No | Supplier active status |
| CreatedDate | DATETIME2 | - | No | Record creation date |

### 4.3 MaterialCategories

Stores the different categories used to classify materials.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| MaterialCategoryID | INT | PK | No | Unique category identifier |
| CategoryCode | VARCHAR(20) | Unique | No | Material category code |
| CategoryName | NVARCHAR(100) | - | No | Material category name |
| Description | NVARCHAR(250) | - | Yes | Category description |

### 4.4 UnitsOfMeasure

Stores the units used to measure materials.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| UnitID | INT | PK | No | Unique unit identifier |
| UnitCode | VARCHAR(10) | Unique | No | Unit reference code |
| UnitName | NVARCHAR(50) | - | No | Unit description |

### 4.5 Materials

Stores information about materials used across construction projects.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| MaterialID | INT | PK | No | Unique material identifier |
| MaterialCode | VARCHAR(30) | Unique | No | Material reference code |
| MaterialName | NVARCHAR(200) | - | No | Material name |
| MaterialCategoryID | INT | FK | No | Reference to MaterialCategories |
| UnitID | INT | FK | No | Reference to UnitsOfMeasure |
| StandardUnitCost | DECIMAL(18,3) | - | No | Reference cost per unit |
| IsActive | BIT | - | No | Material active status |
| CreatedDate | DATETIME2 | - | No | Record creation date |

### 4.6 CostCategories

Stores the categories used to classify project budgets and expenses.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| CostCategoryID | INT | PK | No | Unique cost category identifier |
| CategoryCode | VARCHAR(20) | Unique | No | Cost category reference code |
| CategoryName | NVARCHAR(100) | - | No | Cost category name |
| Description | NVARCHAR(250) | - | Yes | Cost category description |

### 4.7 ProjectBudgets

Stores the approved budget allocation for each project based on different cost categories.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| BudgetID | INT | PK | No | Unique budget record identifier |
| ProjectID | INT | FK | No | Reference to Projects |
| CostCategoryID | INT | FK | No | Reference to CostCategories |
| BudgetAmount | DECIMAL(18,3) | - | No | Approved budget amount |
| ApprovalDate | DATE | - | No | Budget approval date |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each project can have multiple budget allocations.
- Each allocation will belong to a specific cost category.
- A project cannot have duplicate budget allocations for the same cost category.
- Budget amounts cannot be negative.
- The total project budget will be calculated by adding all approved budget allocations.

### 4.8 ProjectCosts

Stores actual expenses recorded against construction projects.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| CostID | INT | PK | No | Unique cost transaction identifier |
| TransactionRef | VARCHAR(30) | Unique | No | Transaction reference number |
| ProjectID | INT | FK | No | Reference to Projects |
| CostCategoryID | INT | FK | No | Reference to CostCategories |
| TransactionDate | DATE | - | No | Date of the expense |
| Description | NVARCHAR(250) | - | No | Description of the expense |
| CostAmount | DECIMAL(18,3) | - | No | Actual expense amount |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each cost transaction must belong to a project.
- Each cost transaction must belong to a cost category.
- A project can have multiple cost transactions.
- Negative amounts may be used to represent cost reversals or adjustments.
- Actual project cost will be calculated by adding the recorded cost transactions.
- Material consumption costs must not be counted twice in the overall project cost.

### 4.9 ProjectProgress

Stores monthly planned and actual progress for each construction project.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| ProgressID | INT | PK | No | Unique progress record identifier |
| ProjectID | INT | FK | No | Reference to Projects |
| ReportingDate | DATE | - | No | Month-end reporting date |
| PlannedProgress | DECIMAL(5,2) | - | No | Planned completion percentage |
| ActualProgress | DECIMAL(5,2) | - | No | Actual completion percentage |
| Remarks | NVARCHAR(500) | - | Yes | Additional progress information |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each project will have a maximum of one progress record per reporting month.
- Planned and actual progress must be between 0 and 100.
- Progress percentages will represent cumulative project completion.
- Completed projects must have a final actual progress of 100 percent.
- Progress variance will be calculated by subtracting planned progress from actual progress.
- Historical progress records will be maintained for trend analysis.

### 4.10 PurchaseOrderHeaders

Stores general information about purchase orders raised for construction projects.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| PurchaseOrderID | INT | PK | No | Unique purchase order identifier |
| PONumber | VARCHAR(30) | Unique | No | Purchase order reference number |
| ProjectID | INT | FK | No | Reference to Projects |
| SupplierID | INT | FK | No | Reference to Suppliers |
| PODate | DATE | - | No | Purchase order creation date |
| ApprovalDate | DATE | - | Yes | Purchase order approval date |
| POStatus | VARCHAR(30) | - | No | Current purchase order status |
| Remarks | NVARCHAR(250) | - | Yes | Additional purchase order information |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each purchase order must belong to a project and supplier.
- Each purchase order can contain multiple purchase order lines.
- Each purchase order must have a unique purchase order number.
- The total purchase order value will be calculated from its purchase order lines.
- Cancelled and unapproved purchase orders will not be included in committed costs.

### 4.11 PurchaseOrderLines

Stores information about individual materials ordered through purchase orders.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| POLineID | INT | PK | No | Unique purchase order line identifier |
| PurchaseOrderID | INT | FK | No | Reference to PurchaseOrderHeaders |
| LineNumber | INT | - | No | Line sequence number within the purchase order |
| MaterialID | INT | FK | No | Reference to Materials |
| OrderedQuantity | DECIMAL(18,3) | - | No | Quantity ordered |
| UnitPrice | DECIMAL(18,3) | - | No | Agreed purchase price per unit |
| ExpectedDeliveryDate | DATE | - | No | Expected material delivery date |
| LineStatus | VARCHAR(30) | - | No | Current purchase order line status |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each purchase order line must belong to a purchase order.
- Each line must reference a valid material.
- Ordered quantity must be greater than zero.
- Unit price cannot be negative.
- Line numbers must be unique within each purchase order.
- Purchase order line value will be calculated by multiplying ordered quantity by unit price.
- Multiple goods receipts can be recorded against a purchase order line.

### 4.12 GoodsReceipts

Stores information about materials received from suppliers against purchase order lines.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| GoodsReceiptID | INT | PK | No | Unique goods receipt line identifier |
| GRNNumber | VARCHAR(30) | - | No | Goods receipt reference number |
| GRNLineNumber | INT | - | No | Line sequence within the goods receipt |
| POLineID | INT | FK | No | Reference to PurchaseOrderLines |
| ReceiptDate | DATE | - | No | Actual material receipt date |
| ReceivedQuantity | DECIMAL(18,3) | - | No | Quantity received |
| Remarks | NVARCHAR(250) | - | Yes | Additional receipt information |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each goods receipt line must reference a valid purchase order line.
- A purchase order line can have multiple goods receipts.
- A goods receipt number can contain multiple receipt lines.
- The combination of GRNNumber and GRNLineNumber must be unique.
- Received quantity must be greater than zero.
- Total received quantity must not exceed the ordered quantity.
- Outstanding quantity will be calculated by subtracting total received quantity from ordered quantity.
- Supplier delivery performance will be calculated using expected and actual receipt dates.

### 4.13 MaterialConsumption

Stores information about materials consumed during project execution.

| Column Name | Data Type | Key | Nullable | Description |
|---|---|---|---|---|
| ConsumptionID | INT | PK | No | Unique consumption record identifier |
| ConsumptionRef | VARCHAR(30) | Unique | No | Material consumption reference number |
| ProjectID | INT | FK | No | Reference to Projects |
| MaterialID | INT | FK | No | Reference to Materials |
| ConsumptionDate | DATE | - | No | Date of material consumption |
| ConsumedQuantity | DECIMAL(18,3) | - | No | Quantity consumed |
| UnitCost | DECIMAL(18,3) | - | No | Material cost per unit at consumption |
| Remarks | NVARCHAR(250) | - | Yes | Additional consumption information |
| CreatedDate | DATETIME2 | - | No | Record creation date |

Business Rules:

- Each consumption record must belong to a project and material.
- Consumed quantity must be greater than zero.
- Unit cost cannot be negative.
- Material consumption value will be calculated by multiplying consumed quantity by unit cost.
- Material consumption must not exceed the quantity available at the project site.
- Historical consumption records will be maintained for reporting.

