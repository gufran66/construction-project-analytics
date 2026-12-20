# Data Dictionary

## Construction Project Performance & Cost Control Analytics

## 1. Overview

This document defines the standard values, naming conventions and business definitions used in the ConstructionAnalytics database.

Detailed column definitions, data types and constraints are available in the [Database Design](Database-Design.md) document.

## 2. Naming Conventions

| Entity | Format | Example |
|---|---|---|
| Project Code | PRJ-XXX | PRJ-001 |
| Supplier Code | SUP-XXX | SUP-001 |
| Material Code | MAT-XXXXX | MAT-00001 |
| Material Category Code | MC-XXX | MC-001 |
| Cost Category Code | CC-XXX | CC-001 |
| Purchase Order Number | PO-YYYY-XXXXX | PO-2026-00001 |
| Goods Receipt Number | GRN-YYYY-XXXXX | GRN-2026-00001 |
| Cost Transaction Reference | CST-YYYY-XXXXX | CST-2026-00001 |
| Consumption Reference | CON-YYYY-XXXXX | CON-2026-00001 |

## 3. Standard Master Data

### 3.1 Project Types

| Project Type | Description |
|---|---|
| Residential | Residential buildings and housing projects |
| Commercial | Offices, shopping centres and commercial buildings |
| Infrastructure | Roads, bridges and public infrastructure |
| Industrial | Factories, warehouses and industrial facilities |
| Institutional | Schools, hospitals and government buildings |

### 3.2 Project Locations

| Location |
|---|
| Kuwait City |
| Hawalli |
| Farwaniya |
| Ahmadi |
| Jahra |
| Mubarak Al-Kabeer |

### 3.3 Cost Categories

| Category Code | Category Name |
|---|---|
| CC-001 | Materials |
| CC-002 | Labour |
| CC-003 | Equipment |
| CC-004 | Subcontractors |
| CC-005 | Transportation |
| CC-006 | Site Overheads |
| CC-007 | Other Expenses |

### 3.4 Material Categories

| Category Code | Category Name |
|---|---|
| MC-001 | Civil Materials |
| MC-002 | Steel and Reinforcement |
| MC-003 | Electrical Materials |
| MC-004 | Plumbing Materials |
| MC-005 | HVAC Materials |
| MC-006 | Finishing Materials |
| MC-007 | Safety Materials |
| MC-008 | Mechanical Materials |
| MC-009 | Tools and Consumables |
| MC-010 | Other Materials |

### 3.5 Units of Measure

| Unit Code | Unit Name |
|---|---|
| NOS | Numbers |
| KG | Kilogram |
| TON | Metric Tonne |
| M | Metre |
| M2 | Square Metre |
| M3 | Cubic Metre |
| LTR | Litre |
| BAG | Bag |
| BOX | Box |
| ROLL | Roll |
| SET | Set |

## 4. Status Definitions

### 4.1 Project Status

| Status | Description |
|---|---|
| Not Started | Project execution has not started |
| Ongoing | Project execution is in progress and is not classified as delayed |
| Delayed | Project execution is behind the planned schedule |
| Completed | Project execution is complete |

### 4.2 Purchase Order Status

| Status | Description |
|---|---|
| Pending Approval | Purchase order has not been approved |
| Open | Approved purchase order with no materials received |
| Partially Received | Some ordered materials have been received and outstanding deliveries remain |
| Completed | All non-cancelled order lines have been fully received |
| Cancelled | Purchase order has been cancelled |

### 4.3 Purchase Order Line Status

| Status | Description |
|---|---|
| Open | No materials have been received against the line |
| Partially Received | Part of the ordered quantity has been received |
| Completed | Full ordered quantity has been received |
| Cancelled | Remaining ordered quantity has been cancelled |

## 5. Business Definitions

### 5.1 Financial Definitions

| Term | Definition |
|---|---|
| Approved Budget | Total approved budget allocated to a project |
| Actual Cost | Total recorded project expenditure, including adjustments |
| Committed Cost | Outstanding value of approved and non-cancelled purchase order lines |
| Actual and Committed Cost | Actual cost plus outstanding committed cost |
| Budget Variance | Approved budget minus actual cost |
| Budget Utilisation | Actual cost divided by approved budget, multiplied by 100 |
| Remaining Uncommitted Budget | Approved budget minus actual and committed costs |
| Purchase Order Value | Ordered quantity multiplied by agreed unit price |
| Received Material Value | Received quantity multiplied by agreed purchase order unit price |
| Material Consumption Value | Consumed quantity multiplied by the unit cost at consumption |

### 5.2 Project Performance Definitions

| Term | Definition |
|---|---|
| Planned Progress | Expected cumulative completion percentage |
| Actual Progress | Recorded cumulative completion percentage |
| Progress Variance | Actual progress minus planned progress, expressed in percentage points |
| Schedule Delay | Number of days a project exceeds its planned completion date |
| Completed Project | Project with an actual completion date and final actual progress of 100 percent |

### 5.3 Procurement Definitions

| Term | Definition |
|---|---|
| Ordered Quantity | Total quantity ordered against a purchase order line |
| Received Quantity | Total quantity received against a purchase order line |
| Outstanding Quantity | Ordered quantity minus received quantity for non-cancelled lines |
| Overdue Delivery | An approved order line with outstanding quantity after its expected delivery date |
| Delivery Completion Date | Date on which the full ordered quantity was received |
| On-Time Delivery | A fully received order line completed on or before its expected delivery date |
| On-Time Delivery Rate | On-time completed order lines divided by all fully received order lines, multiplied by 100 |
| Procurement Lead Time | Number of days between purchase order approval and full delivery |

### 5.4 Material Definitions

| Term | Definition |
|---|---|
| Purchased Quantity | Quantity ordered through approved purchase orders |
| Material Received | Quantity physically received at the project site |
| Material Consumed | Quantity used during project execution |
| Available Material Quantity | Received quantity minus consumed quantity for a project and material |
| Standard Unit Cost | Reference cost maintained in the material master |
| Actual Purchase Price | Agreed unit price recorded in the purchase order line |

## 6. Data Standards

| Attribute | Standard |
|---|---|
| Currency | KWD |
| Financial Precision | Three decimal places |
| Quantity Precision | Three decimal places |
| Percentage Precision | Two decimal places |
| Percentage Storage | Values between 0 and 100 |
| Date Format | YYYY-MM-DD |
| Progress Frequency | Monthly |
| Reporting Date | Last day of the reporting month |
| Country | Kuwait |
| Text Encoding | Unicode for names and descriptions |

## 7. Reporting Rules

- All financial calculations will be performed in KWD.
- Material costs will be recognised as actual project costs when materials are received.
- Material consumption values will be analysed separately and will not be added again to actual project costs.
- Material consumption costs will be calculated using the weighted-average cost of available materials at the time of consumption.
- Material quantities with different units of measurement must not be added together.
- Project progress percentages must not be summed across reporting months.
- Cancelled purchase order lines will retain historical receipts but will have no outstanding commitment.
- Percentage calculations with a zero denominator will return a blank or unavailable value.
- Date-sensitive calculations will use the relevant reporting date.
- Historical commitment reporting will require historical approval and cancellation information. The initial version will focus on current outstanding commitments.
- All data used in this project will be fictional and generated for analytical purposes.

