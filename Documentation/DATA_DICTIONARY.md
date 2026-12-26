# Supply Chain Analytics Dataset

## Dataset note
This is a synthetic, realistic practice dataset generated for a portfolio project. It does not represent an actual company's transactions or supplier performance. State this clearly in the GitHub README.

## Tables and grain
- Orders.csv: one row per order (6,000 rows). Contains customer, product, quantity, order status, warehouse, sales and product cost.
- Products.csv: one row per product (40 rows). Contains category, unit cost, unit price and supplier key.
- Customers.csv: one row per customer (600 rows). Contains segment, region and city.
- Suppliers.csv: one row per supplier (12 rows). Contains region, standard lead time and rating.
- Warehouses.csv: one row per warehouse (5 rows). Contains warehouse name and region.
- Shipping.csv: one row per order (6,000 rows). Contains shipping dates, carrier, mode, cost and delivery status.
- Inventory.csv: one row per product-warehouse combination (200 rows). Contains stock on hand, reorder level and snapshot date.

## Key columns
- Orders[OrderID] joins to Shipping[OrderID].
- Orders[ProductID] joins to Products[ProductID].
- Orders[CustomerID] joins to Customers[CustomerID].
- Orders[WarehouseID] joins to Warehouses[WarehouseID].
- Products[SupplierID] joins to Suppliers[SupplierID].
- Inventory[ProductID] joins to Products[ProductID].
- Inventory[WarehouseID] joins to Warehouses[WarehouseID].

## Suggested business definitions
- Revenue: sum of SalesAmount for Delivered orders (document any alternative treatment).
- Product Cost: sum of ProductCost for Delivered orders.
- Gross Profit: Revenue minus Product Cost.
- On-time delivery rate: Delivered orders marked On Time / all Delivered orders.
- Low-stock product-warehouse combinations: StockOnHand < ReorderLevel.
- Inventory turnover: requires a clearly defined cost-of-goods-sold and average inventory value; calculate only after agreeing on the method.

## Data quality practice
The generated files have consistent keys and date formats. During the project, validate row counts, duplicates, nulls, key integrity and date logic rather than assuming the data is perfect.
