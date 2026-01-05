# Sketch 02: Dashboard-First

## Core Idea
Show all critical metrics and alerts on a single dashboard, with drill-down capability for details and actions.

## Flow
```mermaid
graph LR
    A[Dashboard] --> B[Alert Panel]
    B --> C[Quick Reorder]
    A --> D[Product Search]
    D --> E[Product Detail]
    E --> C
```

## Key Screens

### Main Dashboard
```
+------------------------------------------------+
|  INVENTORY DASHBOARD           Dec 15, 2025    |
+------------------------------------------------+
|                                                |
|  +------------+  +------------+  +------------+|
|  |   TOTAL    |  |  LOW STOCK |  |  ON ORDER  ||
|  |    142     |  |     5      |  |     3      ||
|  |  products  |  |   items    |  |  pending   ||
|  +------------+  +------------+  +------------+|
|                                                |
|  +------------+  +------------+  +------------+|
|  | STOCK RATE |  | THIS WEEK  |  |   VALUE    ||
|  |    96%     |  |  -$2,340   |  |  $48,200   ||
|  |  healthy   |  |  movement  |  |  on hand   ||
|  +------------+  +------------+  +------------+|
|                                                |
+------------------------------------------------+
|  REQUIRES ATTENTION                   View All |
+------------------------------------------------+
|  [!] Widget Alpha        5 left   2d  [Order]  |
|  [!] Gadget Beta         3 left   1d  [Order]  |
|  [!] Sprocket Epsilon    8 left   4d  [Order]  |
|  [!] Component Zeta     12 left   5d  [Order]  |
|  [!] Module Theta        7 left   3d  [Order]  |
+------------------------------------------------+
|  RECENT ACTIVITY                               |
+------------------------------------------------+
|  * Shipment received: PO-2024-089 (23 items)   |
|  * Stock count completed: Warehouse A          |
|  * Order placed: PO-2024-090 to Acme Corp      |
+------------------------------------------------+
```

### Alert Detail / Quick Reorder
```
+------------------------------------------------+
|  REORDER: Widget Alpha                    [X]  |
+------------------------------------------------+
|                                                |
|  Current: 5 units     Threshold: 10 units      |
|  Daily Sales: 2.3     Days Left: ~2 days       |
|                                                |
|  +------------------------------------------+  |
|  | SUGGESTED ORDER                          |  |
|  |                                          |  |
|  | Supplier:  Acme Corp                     |  |
|  | Quantity:  [ 50 ] units                  |  |
|  | Price:     $12.50/unit                   |  |
|  | Total:     $625.00                       |  |
|  | Delivery:  ~5 business days              |  |
|  +------------------------------------------+  |
|                                                |
|  [  View Full Details  ]  [  Place Order  ]    |
|                                                |
+------------------------------------------------+
```

### Expanded Alert Panel
```
+------------------------------------------------+
|  < Dashboard        LOW STOCK ITEMS (5)        |
+------------------------------------------------+
|  Sort: [Days Until Out v]    Filter: [All v]   |
+------------------------------------------------+
|                                                |
|  CRITICAL (< 3 days)                           |
|  +--------------------------------------------+|
|  | Gadget Beta           3 left    1 day      ||
|  | Sales: 2.8/day        Supplier: TechParts  ||
|  | [View]                         [Order]     ||
|  +--------------------------------------------+|
|  | Widget Alpha          5 left    2 days     ||
|  | Sales: 2.3/day        Supplier: Acme Corp  ||
|  | [View]                         [Order]     ||
|  +--------------------------------------------+|
|                                                |
|  WARNING (3-7 days)                            |
|  +--------------------------------------------+|
|  | Module Theta          7 left    3 days     ||
|  | Sprocket Epsilon      8 left    4 days     ||
|  | Component Zeta       12 left    5 days     ||
|  +--------------------------------------------+|
|                                                |
|  [ Order All Critical ]   [ Export List ]      |
+------------------------------------------------+
```

## Trade-offs

### Pros
- Immediate visibility of inventory health
- Critical items surfaced without searching
- One-click path to reorder from alert
- Metrics provide context for decisions
- Activity feed shows recent changes

### Cons
- Dashboard can feel overwhelming with many alerts
- Less useful for browsing full inventory
- Requires good threshold configuration to be useful
- May miss items not flagged as low (edge cases)
- More complex to implement than simple list
