# Construction Project Performance & Cost Control Analytics

## 1. Project Overview

### 1.1 Background

GulfBuild Construction Co. is a fictional construction company based in Kuwait. The company handles multiple construction projects, each involving activities such as budgeting, purchasing materials, managing suppliers and tracking project progress.

During a project, a lot of information is generated, including project costs, purchase orders, material usage and work progress. This information is important for understanding how each project is performing.

However, when this information is maintained in different systems and Excel files, it can be difficult to get a complete picture of a project's performance. Management may need to check multiple reports to understand the current status of a project, how much has been spent and whether the work is progressing as planned.

This project aims to make that information easier to access and understand through a centralised reporting solution.

### 1.2 Business Problem

The company needs a better way to monitor the performance of its construction projects.

Currently, reviewing project performance involves looking at different information, such as budgets, actual expenses, purchase orders, material consumption and project progress. Since these details are not available in one place, it can take time to understand the overall situation.

Some of the main challenges are:

- Tracking project spending against the approved budget.
- Identifying projects that are going over budget.
- Comparing planned project progress with actual progress.
- Monitoring purchase orders and supplier deliveries.
- Understanding material consumption across different projects.
- Identifying projects that are behind schedule.

Having all this information available through one reporting solution would make it easier to monitor projects and identify areas that need attention.

### 1.3 Project Objective

The objective of this project is to build a reporting and analytics solution using Microsoft SQL Server and Power BI.

SQL Server will be used to store and organise the project data, while Power BI will be used to create dashboards and reports.

The solution will bring together information related to project budgets, costs, progress, procurement and material consumption. Users will be able to view the overall performance of the company as well as individual project details.

### 1.4 Business Goals

The main goals of this project are to:

1. View the status and performance of all construction projects in one place.
2. Track project budgets against actual and committed costs.
3. Identify projects that are going over budget.
4. Compare planned and actual project progress.
5. Monitor purchase orders and supplier delivery performance.
6. Analyse material consumption and costs across projects.
7. Provide useful information to management to help with project planning and decision-making.

## 2. Business Scope

### 2.1 In Scope

The project will focus on the following areas:

**Project Performance**
- Tracking project details, status and overall progress.
- Comparing planned progress with actual progress.
- Identifying projects that are behind schedule.

**Cost Control**
- Tracking approved project budgets.
- Analysing actual project expenditure.
- Monitoring committed costs from purchase orders.
- Identifying projects with budget overruns.

**Procurement**
- Analysing purchase orders raised for different projects.
- Tracking purchase order values and delivery status.
- Reviewing supplier performance and delivery delays.

**Material Analysis**
- Tracking materials purchased and consumed across projects.
- Analysing material quantities and costs.
- Identifying materials with high consumption or expenditure.

### 2.2 Out of Scope

The following activities are not covered as part of this project:

- Actual project execution and site management.
- Creating or approving purchase orders.
- Processing supplier invoices and payments.
- Live integration with existing ERP or accounting systems.
- Real-time monitoring of project activities.

### 2.3 Project Assumptions

The project will be developed using fictional data representing a construction company operating in Kuwait.

The initial dataset will include:

- 10 construction projects.
- 30 suppliers.
- 200 materials.
- Project budgets and cost records.
- Purchase orders and material consumption records.
- Planned and actual project progress.

The data will be designed to represent different project situations, including completed, ongoing, delayed and not-yet-started projects.


## 3. Stakeholders and Business Questions

### 3.1 Key Stakeholders

The proposed reporting solution will be used by different departments within the company. Each department will have its own requirements depending on its responsibilities.

| Stakeholder | Requirements |
|---|---|
| Senior Management | A summary of overall project performance, financial position and projects requiring attention. |
| Project Managers | Details of project progress, planned versus actual completion and project costs. |
| Procurement Team | Information about purchase orders, suppliers and material deliveries. |
| Finance Team | Project budgets, actual expenditure and committed costs. |

### 3.2 Business Questions

The dashboards should help answer the following questions:

**Project Performance**
- How many projects are currently active, completed or delayed?
- Which projects are behind their planned schedule?
- What is the planned completion percentage compared to actual progress?
- Which projects are approaching their expected completion dates?

**Cost Control**
- What is the total approved budget across all projects?
- How much has been spent so far?
- How much cost is committed through open purchase orders?
- Which projects are exceeding their approved budgets?
- How does actual spending compare across different projects?

**Procurement**
- How many purchase orders have been raised?
- What is the total value of purchase orders?
- Which purchase orders are still pending or delayed?
- Which suppliers have the best and worst delivery performance?

**Material Analysis**
- Which materials have the highest consumption?
- Which projects are consuming the most materials?
- What is the total value of materials consumed?
- Are there materials with unusually high consumption?

These questions will be used as a reference when designing the database, creating SQL queries and developing the Power BI dashboards.

## 4. Key Performance Indicators (KPIs)

The following KPIs will be used to measure project performance, financial performance, procurement activities and material consumption.

### 4.1 Project Performance KPIs

| KPI | Calculation |
|---|---|
| Total Projects | Count of distinct projects |
| Completed Projects | Count of projects with Completed status |
| Delayed Projects | Count of projects with Delayed status |
| Project Completion % | Actual project progress percentage |
| Progress Variance | Actual Progress % - Planned Progress % |

### 4.2 Cost Control KPIs

| KPI | Calculation |
|---|---|
| Total Budget | Sum of approved project budgets |
| Actual Cost | Sum of recorded project expenses |
| Committed Cost | Sum of outstanding purchase order commitments |
| Budget Variance | Total Budget - Actual Cost |
| Budget Utilisation % | (Actual Cost / Total Budget) * 100 |
| Total Project Cost | Actual Cost + Committed Cost |

### 4.3 Procurement KPIs

| KPI | Calculation |
|---|---|
| Total Purchase Orders | Count of distinct purchase orders |
| Total PO Value | Sum of purchase order values |
| Pending POs | Count of purchase orders with Pending status |
| Delayed Deliveries | Count of purchase orders delivered after the expected delivery date |
| On-Time Delivery % | (On-Time Deliveries / Total Completed Deliveries) * 100 |

### 4.4 Material Analysis KPIs

| KPI | Calculation |
|---|---|
| Total Materials | Count of distinct materials |
| Total Quantity Consumed | Sum of consumed material quantities |
| Total Material Cost | Sum of material consumption cost |
| Highest Consumption Material | Material with the highest consumed quantity |
| Material Cost by Project | Sum of material consumption cost grouped by project |

## 5. Data Requirements

To build the reporting solution, we need information from different areas of the company's operations. The data will be stored in SQL Server and later used to create reports and dashboards in Power BI.

The following information will be required:

### 5.1 Project Details

This information will help us identify and track each construction project.

- Project ID and project code.
- Project name.
- Project location.
- Project start date and expected completion date.
- Actual completion date, where applicable.
- Project status.

### 5.2 Budget Details

This information will be used to monitor the financial position of each project.

- Project ID.
- Approved project budget.
- Budget allocation.
- Budget approval date.
- Financial period.

### 5.3 Cost Details

This information will help us understand how much has been spent on each project.

- Project ID.
- Expense category.
- Transaction date.
- Expense description.
- Transaction amount.

### 5.4 Procurement Details

This information will be used to track purchase orders and supplier performance.

- Purchase order number.
- Project ID.
- Supplier ID.
- Purchase order date.
- Expected delivery date.
- Actual delivery date.
- Purchase order value.
- Purchase order status.

### 5.5 Material Details

This information will help us analyse material purchases and consumption across projects.

- Material ID and material code.
- Material description.
- Material category.
- Unit of measurement.
- Quantity purchased.
- Quantity consumed.
- Unit cost.

### 5.6 Project Progress Details

This information will help us compare planned project progress with actual progress over time.

- Project ID.
- Reporting date.
- Planned progress percentage.
- Actual progress percentage.
- Progress remarks, where applicable.

## 6. Reporting Requirements

The Power BI report will consist of five dashboard pages. Each page will focus on a different area of the business and provide information based on the requirements identified in the previous sections.

### 6.1 Executive Overview

This page will provide management with an overall summary of the company's project performance.

The dashboard will include:

- Total number of projects.
- Project status breakdown.
- Total approved budget.
- Total actual cost.
- Total committed cost.
- Overall budget utilisation.
- Projects requiring attention.
- Monthly expenditure trend.

### 6.2 Project Performance

This page will focus on the progress and status of individual construction projects.

The dashboard will include:

- Project details and current status.
- Planned versus actual progress.
- Project progress over time.
- Progress variance by project.
- Delayed projects.
- Expected project completion dates.

### 6.3 Cost Control

This page will help users monitor project expenditure and compare it against approved budgets.

The dashboard will include:

- Budget versus actual cost.
- Outstanding committed costs.
- Budget variance by project.
- Budget utilisation percentage.
- Monthly expenditure trends.
- Expenditure by cost category.
- Projects exceeding their approved budgets.

### 6.4 Procurement Analysis

This page will provide information related to purchase orders, suppliers and deliveries.

The dashboard will include:

- Total purchase orders and order value.
- Purchase order status breakdown.
- Pending purchase orders.
- Overdue deliveries.
- Supplier on-time delivery percentage.
- Purchase order value by supplier.
- Monthly procurement trends.

### 6.5 Material Analysis

This page will focus on material purchases, consumption and costs across different projects.

The dashboard will include:

- Total material consumption cost.
- Material consumption by project.
- Material consumption by category.
- Materials with the highest expenditure.
- Purchased versus consumed quantities by material.
- Monthly material consumption trends.

### 6.6 Report Functionality

The Power BI report should allow users to:

- Filter information by project, date and project status.
- Filter by supplier and material category where applicable.
- View information at both company and individual project levels.
- Drill through to detailed project information.
- Navigate between dashboard pages.
- Identify issues using conditional formatting.
- View financial values in KWD.

The report should maintain a consistent layout, colour scheme and formatting across all pages.

## 7. Assumptions and Limitations

### 7.1 Assumptions

The following assumptions have been made for this project:

- All project, supplier and material data will be fictional.
- All construction projects are located in Kuwait.
- All financial transactions will be recorded in Kuwaiti Dinars (KWD).
- Each project will have a unique project code.
- Each supplier and material will have a unique identification code.
- Project progress will be recorded on a monthly basis.
- Each purchase order will be linked to a specific project and supplier.
- Material purchases and consumption will be recorded separately.
- Committed costs will represent the outstanding financial commitments from purchase orders.
- Project budgets will be approved before project execution begins.

### 7.2 Limitations

The following limitations apply to this project:

- The project uses fictional data and does not represent an actual construction company.
- The reporting solution will not be connected to a live ERP system.
- The accuracy of the reports will depend on the quality of the generated data.
- Real-time reporting will not be available.
- Advanced forecasting and predictive analytics are not included in the initial scope.
- The solution will focus on reporting and analysis rather than managing business transactions.

### 7.3 Future Enhancements

The following features could be considered in future versions of the project:

- Integration with ERP systems.
- Project cost forecasting.
- Labour and equipment utilisation analysis.
- Supplier performance scorecards.
- Automated report refresh.
- Role-level access using Power BI Row-Level Security (RLS).
- Project risk analysis.