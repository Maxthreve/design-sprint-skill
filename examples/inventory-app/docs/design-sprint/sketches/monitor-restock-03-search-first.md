# Sketch 03: Search-First

## Core Idea
Prominent search bar as the primary interaction, with smart suggestions and quick filters that surface relevant results including low-stock items.

## Flow
```mermaid
graph LR
    A[Search Bar] --> B[Smart Suggestions]
    B --> C[Results]
    C --> D[Product Card]
    D --> E[Inline Actions]
    E --> F[Reorder Modal]
```

## Key Screens

### Home with Search Focus
```
+------------------------------------------------+
|  INVENTORY                                     |
+------------------------------------------------+
|                                                |
|          +----------------------------+        |
|          | Search products...     [Q] |        |
|          +----------------------------+        |
|                                                |
|  QUICK FILTERS                                 |
|  +----------+ +----------+ +------------+      |
|  | Low Stock| | On Order | | Recently   |      |
|  |    (5)   | |    (3)   | | Updated    |      |
|  +----------+ +----------+ +------------+      |
|                                                |
|  +----------+ +----------+ +------------+      |
|  | Category | | Supplier | | Location   |      |
|  |    v     | |    v     | |     v      |      |
|  +----------+ +----------+ +------------+      |
|                                                |
+------------------------------------------------+
|  RECENT SEARCHES                               |
|  * "widget"                                    |
|  * "low stock electronics"                     |
|  * "acme corp products"                        |
+------------------------------------------------+
|  NEEDS ATTENTION                    [!] 5 items|
|  Tap to review low stock items                 |
+------------------------------------------------+
```

### Search with Smart Suggestions
```
+------------------------------------------------+
|  INVENTORY                                     |
+------------------------------------------------+
|                                                |
|          +----------------------------+        |
|          | wid                    [X] |        |
|          +----------------------------+        |
|                                                |
|  SUGGESTIONS                                   |
|  +--------------------------------------------+|
|  | [!] Widget Alpha - LOW STOCK (5 left)      ||
|  +--------------------------------------------+|
|  | Widget Beta - 45 in stock                  ||
|  +--------------------------------------------+|
|  | Widget Gamma - 23 in stock                 ||
|  +--------------------------------------------+|
|  | "widget" in Electronics (12 results)       ||
|  +--------------------------------------------+|
|  | "widget" from Acme Corp (8 results)        ||
|  +--------------------------------------------+|
|                                                |
+------------------------------------------------+
```

### Search Results with Inline Actions
```
+------------------------------------------------+
|  < Clear         "widget" (15 results)         |
+------------------------------------------------+
|  Filter: [All v]  Sort: [Stock Level v]        |
+------------------------------------------------+
|                                                |
|  +--------------------------------------------+|
|  | [!] Widget Alpha                           ||
|  |     SKU: WA-001  |  Electronics            ||
|  |     +------+                               ||
|  |     |  5   | units   Reorder at: 10        ||
|  |     +------+                               ||
|  |     [View Details]  [+ Quick Order]        ||
|  +--------------------------------------------+|
|                                                |
|  +--------------------------------------------+|
|  | Widget Gamma                               ||
|  |     SKU: WG-103  |  Electronics            ||
|  |     +------+                               ||
|  |     | 23   | units   Reorder at: 15        ||
|  |     +------+                               ||
|  |     [View Details]                         ||
|  +--------------------------------------------+|
|                                                |
|  +--------------------------------------------+|
|  | Widget Beta                                ||
|  |     SKU: WB-042  |  Accessories            ||
|  |     +------+                               ||
|  |     | 45   | units   Reorder at: 20        ||
|  |     +------+                               ||
|  |     [View Details]                         ||
|  +--------------------------------------------+|
+------------------------------------------------+
```

### Quick Order Modal
```
+------------------------------------------------+
|  QUICK ORDER                              [X]  |
+------------------------------------------------+
|                                                |
|  Widget Alpha (WA-001)                         |
|  Current Stock: 5 | Threshold: 10              |
|                                                |
|  +------------------------------------------+  |
|  |  REORDER OPTIONS                         |  |
|  |                                          |  |
|  |  O  Standard (50 units)      $625.00     |  |
|  |     ~5 days delivery                     |  |
|  |                                          |  |
|  |  O  Rush (25 units)          $350.00     |  |
|  |     ~2 days delivery (+$25)              |  |
|  |                                          |  |
|  |  O  Custom quantity: [___] units         |  |
|  |                                          |  |
|  +------------------------------------------+  |
|                                                |
|  Supplier: Acme Corp                           |
|                                                |
|  [  Cancel  ]              [  Place Order  ]   |
+------------------------------------------------+
```

## Trade-offs

### Pros
- Fast access to any product by name/SKU
- Smart suggestions surface problems during search
- Flexible: works for both monitoring and lookup
- Familiar pattern (Google/Amazon-style search)
- Quick filters provide multiple entry points

### Cons
- Requires knowing what to search for
- Low-stock items can be missed if not actively searched
- No persistent overview of inventory health
- Relies heavily on search quality/indexing
- Less discoverable for new users
