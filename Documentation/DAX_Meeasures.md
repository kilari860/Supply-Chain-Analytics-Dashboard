# DAX Measures – Supply Chain Analytics Dashboard

## 1. Total Orders
```dax
Total Orders = COUNTROWS(Orders)
```

## 2. Total Revenue
```dax
Total Revenue =
CALCULATE(
    SUM(Orders[SalesAmount]),
    Orders[OrderStatus] = "Delivered"
)
```

## 3. Total Profit
```dax
Total Profit =
CALCULATE(
    SUM(Orders[SalesAmount]) - SUM(Orders[ProductCost]),
    Orders[OrderStatus] = "Delivered"
)
```

## 4. Total Supply Chain Cost
```dax
Total Supply Chain Cost =
SUM(Shipping[ShippingCost])
```

## 5. Delivery Days (Calculated Column)
```dax
Delivery Days =
IF(
    NOT ISBLANK(Shipping[DeliveryDate]),
    DATEDIFF(
        Shipping[ShipDate],
        Shipping[DeliveryDate],
        DAY
    ),
    BLANK()
)
```

## 6. Average Delivery Days
```dax
Average Delivery Days =
AVERAGE(Shipping[Delivery Days])
```

## 7. On-Time Delivery Percentage
```dax
On-Time Delivery % =
DIVIDE(
    CALCULATE(
        COUNTROWS(Shipping),
        Shipping[DeliveryStatus] = "On Time"
    ),
    CALCULATE(
        COUNTROWS(Shipping),
        Shipping[DeliveryStatus] IN {"On Time", "Delayed"}
    ),
    0
)
```

## 8. Purpose

These DAX calculations support the dashboard's key performance indicators (KPIs), revenue analysis, profitability analysis and delivery performance monitoring.