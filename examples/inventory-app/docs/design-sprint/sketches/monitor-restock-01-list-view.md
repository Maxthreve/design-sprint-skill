# Sketch 01: List View

## Core Idea
Traditional scrollable list of all products with inline status indicators and actions, allowing users to scan through inventory linearly.

## Flow
```mermaid
graph LR
    A[Product List] --> B[Filter/Sort]
    B --> C[Select Product]
    C --> D[Product Detail]
    D --> E[Reorder Action]
    E --> F[Purchase Order Form]
```

## Key Screens

### Main Product List
```
+----------------------------------------+
|  INVENTORY                    [+ Add]  |
+----------------------------------------+
|  Search: [_______________] [Filter v]  |
|                                        |
|  Sort by: [Name v]  [Low Stock First]  |
+----------------------------------------+
|  [!] Widget Alpha          5 in stock  |
|      SKU: WA-001           [Reorder]   |
|      Threshold: 10                     |
+----------------------------------------+
|  [!] Gadget Beta           3 in stock  |
|      SKU: GB-042           [Reorder]   |
|      Threshold: 15                     |
+----------------------------------------+
|  [OK] Gizmo Gamma         48 in stock  |
|       SKU: GG-103                      |
|       Threshold: 20                    |
+----------------------------------------+
|  [OK] Device Delta        92 in stock  |
|       SKU: DD-204                      |
|       Threshold: 25                    |
+----------------------------------------+
|           < 1 2 3 4 5 >                |
+----------------------------------------+
```

### Product Detail View
```
+----------------------------------------+
|  < Back           WIDGET ALPHA         |
+----------------------------------------+
|                                        |
|  Current Stock:  5 units    [!] LOW    |
|  Reorder Point: 10 units               |
|  Last Ordered:  Dec 1, 2025            |
|  Avg Daily Sales: 2.3 units            |
|  Days Until Out: ~2 days               |
|                                        |
+----------------------------------------+
|  STOCK HISTORY              [30 days]  |
|  ____                                  |
|      \____                             |
|           \____                        |
|                \___                    |
+----------------------------------------+
|  SUPPLIER: Acme Corp                   |
|  Last Price: $12.50/unit               |
|  Lead Time: 5 days                     |
|                                        |
|  [    Create Purchase Order    ]       |
+----------------------------------------+
```

### Reorder Form
```
+----------------------------------------+
|  < Back        NEW PURCHASE ORDER      |
+----------------------------------------+
|                                        |
|  Product: Widget Alpha (WA-001)        |
|  Supplier: Acme Corp                   |
|                                        |
|  Quantity:    [ 50 ]  units            |
|  Unit Price:  $12.50                   |
|  Total:       $625.00                  |
|                                        |
|  Expected Delivery: Dec 20, 2025       |
|                                        |
|  Notes:                                |
|  [______________________________]      |
|  [______________________________]      |
|                                        |
|  [ Cancel ]      [ Submit Order ]      |
+----------------------------------------+
```

## Trade-offs

### Pros
- Familiar pattern: users know how lists work
- Easy to scan large inventory alphabetically or by category
- Simple mental model: everything in one place
- Works well with keyboard navigation
- Responsive design is straightforward

### Cons
- Requires scrolling to find low-stock items (even with sorting)
- No at-a-glance health overview
- Difficult to spot trends without clicking into each product
- Action requires multiple clicks (find item -> view -> reorder)
- Low-stock alerts compete visually with normal items
