# Data Model – Supply Chain Analytics

## 1. Overview
The project uses a relational data model in Microsoft Power BI to analyze supply chain operations and performance.

## 2. Tables Used

- Orders
- Products
- Customers
- Suppliers
- Warehouses
- Shipping
- Inventory

## 3. Table Relationships

| Primary Table | Related Table | Relationship Key |
|---|---|---|
| Orders | Products | ProductID |
| Orders | Customers | CustomerID |
| Orders | Warehouses | WarehouseID |
| Orders | Shipping | OrderID |
| Products | Suppliers | SupplierID |
| Inventory | Products | ProductID |
| Inventory | Warehouses | WarehouseID |

## 4. Data Modelling

- Established relationships between the relevant tables.
- Used OrderID to connect Orders and Shipping.
- Connected product, customer, supplier and warehouse information.
- Used the model to support interactive reporting and analysis.

## 5. Outcome

The data model supports supply chain performance analysis through interactive Power BI reports.