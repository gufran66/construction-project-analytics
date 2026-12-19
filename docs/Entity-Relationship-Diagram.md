# Entity Relationship Diagram (ERD)

## Construction Project Performance & Cost Control Analytics

The following diagram represents the database structure of the ConstructionAnalytics database.

It includes 13 tables and 14 foreign key relationships covering project management, budgeting, cost control, procurement and material consumption.

## Database ER Diagram

```mermaid
erDiagram

    Projects ||--o{ ProjectBudgets : has
    Projects ||--o{ ProjectCosts : incurs
    Projects ||--o{ ProjectProgress : tracks
    Projects ||--o{ PurchaseOrderHeaders : raises
    Projects ||--o{ MaterialConsumption : consumes

    CostCategories ||--o{ ProjectBudgets : classifies
    CostCategories ||--o{ ProjectCosts : classifies

    Suppliers ||--o{ PurchaseOrderHeaders : supplies

    MaterialCategories ||--o{ Materials : classifies
    UnitsOfMeasure ||--o{ Materials : measures

    PurchaseOrderHeaders ||--o{ PurchaseOrderLines : contains
    Materials ||--o{ PurchaseOrderLines : ordered
    PurchaseOrderLines ||--o{ GoodsReceipts : receives

    Materials ||--o{ MaterialConsumption : consumed

    GoodsReceipts |o..o| ProjectCosts : generates

    Projects {
        INT ProjectID PK
        VARCHAR ProjectCode UK
        NVARCHAR ProjectName
        DATE PlannedStartDate
        DATE ActualStartDate
        DATE PlannedEndDate
        DATE ActualEndDate
        VARCHAR ProjectStatus
    }

    Suppliers {
        INT SupplierID PK
        VARCHAR SupplierCode UK
        NVARCHAR SupplierName
        NVARCHAR Country
        INT PaymentTermsDays
        BIT IsActive
    }

    MaterialCategories {
        INT MaterialCategoryID PK
        VARCHAR CategoryCode UK
        NVARCHAR CategoryName
    }

    UnitsOfMeasure {
        INT UnitID PK
        VARCHAR UnitCode UK
        NVARCHAR UnitName
    }

    Materials {
        INT MaterialID PK
        VARCHAR MaterialCode UK
        NVARCHAR MaterialName
        INT MaterialCategoryID FK
        INT UnitID FK
        DECIMAL StandardUnitCost
        BIT IsActive
    }

    CostCategories {
        INT CostCategoryID PK
        VARCHAR CategoryCode UK
        NVARCHAR CategoryName
    }

    ProjectBudgets {
        INT BudgetID PK
        INT ProjectID FK
        INT CostCategoryID FK
        DECIMAL BudgetAmount
        DATE ApprovalDate
    }

    ProjectCosts {
        INT CostID PK
        VARCHAR TransactionRef UK
        INT ProjectID FK
        INT CostCategoryID FK
        INT GoodsReceiptID FK
        DATE TransactionDate
        DECIMAL CostAmount
    }

    ProjectProgress {
        INT ProgressID PK
        INT ProjectID FK
        DATE ReportingDate
        DECIMAL PlannedProgress
        DECIMAL ActualProgress
    }

    PurchaseOrderHeaders {
        INT PurchaseOrderID PK
        VARCHAR PONumber UK
        INT ProjectID FK
        INT SupplierID FK
        DATE PODate
        DATE ApprovalDate
        VARCHAR POStatus
        DATE CancellationDate
    }

    PurchaseOrderLines {
        INT POLineID PK
        INT PurchaseOrderID FK
        INT LineNumber
        INT MaterialID FK
        DECIMAL OrderedQuantity
        DECIMAL UnitPrice
        DATE ExpectedDeliveryDate
        VARCHAR LineStatus
        DATE CancellationDate
    }

    GoodsReceipts {
        INT GoodsReceiptID PK
        VARCHAR GRNNumber
        INT GRNLineNumber
        INT POLineID FK
        DATE ReceiptDate
        DECIMAL ReceivedQuantity
    }

    MaterialConsumption {
        INT ConsumptionID PK
        VARCHAR ConsumptionRef UK
        INT ProjectID FK
        INT MaterialID FK
        DATE ConsumptionDate
        DECIMAL ConsumedQuantity
        DECIMAL UnitCost
    }
```

## Diagram Legend

| Symbol | Description |
|---|---|
| PK | Primary Key |
| FK | Foreign Key |
| UK | Unique Key |
| One-to-Many | One parent record can have zero or multiple child records |

## Database Summary

| Component | Count |
|---|---:|
| Master Tables | 6 |
| Transaction Tables | 7 |
| Total Tables | 13 |
| Foreign Key Relationships | 14 |

The diagram displays the main business columns and relationship keys. Additional columns, data types, composite unique constraints and validation rules are documented in the Database Design document.

## Related Documentation

- [Business Requirements](Business-Requirements.md)
- [Database Design](Database-Design.md)