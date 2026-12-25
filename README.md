# RePlastix Innovations

A Salesforce application for managing plastic recycling: waste collection, recycling centers, recycled products, customer orders and restocking.

## Features

- **Stock updates on orders:** when an order is created, an Apex trigger reduces the product's stock.
- **Automatic restock requests:** if stock is too low to fill an order, a pending restock request is created for the shortfall.
- **Restock approval:** when a request is marked Approved, stock increases and an email notification is sent.
- **Low-stock follow-up:** a scheduled Flow runs daily and creates a high-priority task when stock falls below the product's threshold.
- **Data checks:** validation rules require an order quantity above zero and block future waste collection dates.

## Data model

| Object | Purpose |
|---|---|
| Plastic Waste | Collected waste: type, weight, status, location, collection date |
| Recycling Center | Center location and capacity |
| Recycled Product | Price, stock level and restock threshold |
| Order | Customer (Account), product, quantity, delivery date |
| Restock Request | Product, requested quantity, status |

All custom object API names start with `Re_Plastic_Innovations_`.

## How it works

```
Order created
  -> UpdateStockAfterOrder trigger
  -> InventoryManager.processOrderStock
       enough stock     -> reduce stock
       not enough stock -> create Restock Request (Pending)

Restock Request approved
  -> UpdateStockAfterRestockApproval trigger
  -> InventoryManager.processRestockApproval  -> increase stock
  -> EmailNotificationHelper                  -> send email
```

## Code

| File | Role |
|---|---|
| `classes/InventoryManager.cls` | Order processing and restock logic |
| `classes/InventoryManagerTest.cls` | Apex tests for both |
| `classes/EmailNotificationHelper.cls` | Restock approval email |
| `triggers/` | Order and restock approval triggers |
| `flows/Stock_Level_Is_Low.flow-meta.xml` | Daily low-stock task |

## Tech stack

Apex, SOQL, Apex Triggers, Flow, Custom Objects, Validation Rules, Salesforce CLI

## Setup

1. Clone the repository.
2. Log in to a Developer Edition org: `sf org login web --alias replastix`
3. Deploy: `sf project deploy start --source-dir force-app --target-org replastix`
4. Change the recipient address in `EmailNotificationHelper.cls` to your own.
5. Run tests: `sf apex run test --target-org replastix --test-level RunLocalTests`

## Author

Ashu Begum ([GitHub](https://github.com/Ashubegum-11))
