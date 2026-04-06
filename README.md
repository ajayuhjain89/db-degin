# E-Commerce Platform — ER Diagram

A complete Entity-Relationship diagram designed for a **thrift and handmade goods e-commerce platform**.

## Overview

This diagram models the full database structure of an online marketplace that supports:
- Selling both **thrifted** and **handmade** products
- **Unique one-of-a-kind items** as well as reusable inventory
- Full **order lifecycle** from placement to shipment
- **Partial shipments** via a dedicated shipment item structure
- Clean separation of **payment**, **shipping**, and **inventory** concerns

## Entities

| Entity | Purpose |
|---|---|
| CUSTOMER | Stores buyer account information |
| ADDRESS | Manages multiple addresses per customer |
| PRODUCT | Core product details including source type and uniqueness |
| PRODUCT_CATEGORY | Categorizes products |
| PRODUCT_INVENTORY | Tracks stock, condition, and availability per product |
| ORDER | Represents a customer purchase event |
| ORDER_ITEM | Junction table linking orders to specific inventory items |
| PAYMENT | Records payment method, gateway, and status |
| SHIPMENT | Tracks carrier and shipment status per order |
| SHIPMENT_ITEM | Maps individual order items to their shipment (supports partial shipments) |

## Key Design Decisions

- `unit_price` is stored in **ORDER_ITEM**, not PRODUCT — preserves the price at time of purchase
- `product_source_type` on PRODUCT distinguishes **thrifted vs handmade** items
- `condition_status` lives in **PRODUCT_INVENTORY**, not PRODUCT — correct for per-stock-unit tracking
- **SHIPMENT_ITEM** exists as its own table to support orders being fulfilled across multiple shipments
- `is_unique_item` flag handles one-of-a-kind pieces cleanly

## Diagram

![ER Diagram](./er-diagram.png)

## Tools Used

- Designed using [Eraser.io](https://eraser.io)
