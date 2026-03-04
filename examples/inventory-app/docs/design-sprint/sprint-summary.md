# Sprint Summary: Inventory Management App

**Sprint completed:** 2025-12-15T14:30:00Z
**Primary stakeholder:** Small Business Owner

## 1. Users & Stakeholders

### Primary: Small Business Owner
- **Role:** Owner/operator of retail or wholesale business with 1-50 employees
- **Goal:** Prevent stockouts and overstock situations to maximize profit margins
- **Pain points:**
  - Loses sales when popular items run out unexpectedly
  - Ties up cash in slow-moving inventory sitting on shelves
  - Spends hours each week manually checking stock levels
  - Frequently discovers discrepancies between system counts and actual inventory
  - Struggles to identify which products need reordering before it's too late

### Secondary: Store Employee
- **Role:** Staff member responsible for stocking shelves and receiving shipments
- **Goal:** Complete inventory tasks quickly and accurately during shift
- **Pain points:**
  - Paper-based counting is slow and error-prone
  - Hard to locate items in the warehouse without a system
  - Receiving shipments requires manual data entry that takes too long
  - No easy way to report damaged or missing items

## 2. User Stories

### Small Business Owner

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-001 | As a Small Business Owner, I want to see current stock levels for all my products at a glance, so that I can quickly identify items that need attention. | - Dashboard displays total product count and overall stock health percentage<br>- Products below reorder threshold are highlighted with a visual indicator<br>- Stock levels update within 5 seconds of any inventory change<br>- Can filter view by category, supplier, or stock status |
| US-002 | As a Small Business Owner, I want to receive alerts when stock falls below my defined thresholds, so that I can reorder before running out. | - Can set custom low-stock threshold per product<br>- Alert appears on dashboard within 1 minute of threshold breach<br>- Email notification sent for critical items (configurable)<br>- Alert shows days of stock remaining based on sales velocity |
| US-003 | As a Small Business Owner, I want to create purchase orders directly from low-stock alerts, so that I can restock efficiently without switching systems. | - One-click action from alert to pre-filled purchase order<br>- Purchase order includes supplier info, last price paid, and suggested quantity<br>- Can adjust quantities before confirming order<br>- Order history accessible for reference and reordering |
| US-004 | As a Small Business Owner, I want to generate inventory reports by date range and category, so that I can analyze trends and make purchasing decisions. | - Can select custom date range for report<br>- Report includes stock turnover rate, carrying cost, and stockout incidents<br>- Can export report as PDF or CSV<br>- Comparison view shows current period vs previous period |

### Store Employee

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-005 | As a Store Employee, I want to count inventory using a mobile device with barcode scanning, so that I can complete counts faster and more accurately. | - Camera-based barcode scanning identifies products instantly<br>- Can enter count quantity via number pad after scan<br>- Running total of items counted displayed during session<br>- Discrepancies between expected and counted flagged for review |
| US-006 | As a Store Employee, I want to receive and log incoming shipments by scanning items, so that inventory is updated immediately and accurately. | - Can scan items against a pending purchase order<br>- System shows expected vs received quantities in real-time<br>- Can flag damaged or incorrect items with notes<br>- Shipment automatically closes when all items accounted for or manually confirmed |

## 3. User Journeys

### Monitor Stock and Reorder Supplies (prototyped: yes)
**Stakeholder:** Small Business Owner
**Stories:** US-001, US-002, US-003

Flow:
1. Open dashboard to see stock health metrics at a glance
2. Review alerts panel showing items requiring attention
3. Click on a low-stock alert to see product details
4. One-click action to create pre-filled purchase order
5. Adjust quantities if needed and confirm order
6. Order added to history for reference

### Analyze Inventory Trends and Generate Reports (prototyped: no)
**Stakeholder:** Small Business Owner
**Stories:** US-004

Flow:
1. Select date range and category filters
2. View stock turnover, carrying cost, and stockout metrics
3. Compare current period vs previous period
4. Export report as PDF or CSV

### Daily Inventory Operations (prototyped: no)
**Stakeholder:** Store Employee
**Stories:** US-005, US-006

Flow:
1. Log in on mobile device to start inventory task
2. Scan barcodes to count stock or receive shipments
3. System tracks counts and flags discrepancies
4. Complete task and submit for manager review

## 4. Design Decisions

### Monitor Stock and Reorder Supplies
**Chosen approach:** Dashboard-First (monitor-restock-02-dashboard)

**Why this approach:**
The business owner's need to immediately see what requires attention outweighs the additional implementation complexity. The dashboard pattern aligns with the primary user story (US-001: see stock levels at a glance) and provides the fastest path to action for the reorder workflow (US-003).

**Trade-offs accepted:**
- Pro: Immediate visibility into what needs attention without hunting through lists
- Pro: One-click path from alert to purchase order creation
- Pro: Metrics provide confidence that nothing is being missed
- Con: More complex than a simple list view
- Con: Requires aggregation queries that need caching optimization
- Con: Multiple widget panels create more complex accessibility requirements

**Implementation requirements from debate:**
1. Cache aggregated metrics with 2-5 minute refresh
2. Paginate alert panel to top 10 with link to full list
3. Include ARIA landmarks and proper focus management
4. Design empty/onboarding state for new users
5. Handle missing sales velocity data gracefully

## 5. Edge Cases & Constraints

### Critical Findings

| Finding | Severity | Resolution |
|---------|----------|------------|
| Alert panel with 5+ items causes scroll confusion - users expected full page scroll, not inner panel scroll | medium | Add scroll indicator or 'X more alerts' summary at panel bottom. Consider expandable section rather than internal scroll. Defer to implementation phase. |
| Products with <7 days sales data show 'N/A' for stockout predictions - users unsure what action to take | medium | Replace 'N/A' with 'New product - manual review recommended'. Add tooltip explaining predictions require sales history. Create separate 'Needs Attention' category. Defer to implementation phase. |

### Acceptance Criteria Results

| Story | Criteria | Result |
|-------|----------|--------|
| US-001 | Dashboard displays total product count and overall stock health percentage | PASS |
| US-001 | Products below reorder threshold are highlighted with a visual indicator | PASS |
| US-001 | Stock levels update within 5 seconds of any inventory change | PARTIAL |
| US-001 | Can filter view by category, supplier, or stock status | PASS |
| US-002 | Can set custom low-stock threshold per product | PASS |
| US-002 | Alert appears on dashboard within 1 minute of threshold breach | PARTIAL |
| US-002 | Email notification sent for critical items (configurable) | PASS |
| US-002 | Alert shows days of stock remaining based on sales velocity | PASS |
| US-003 | One-click action from alert to pre-filled purchase order | PASS |
| US-003 | Purchase order includes supplier info, last price paid, and suggested quantity | PASS |
| US-003 | Can adjust quantities before confirming order | PASS |
| US-003 | Order history accessible for reference and reordering | PASS |

**Note:** PARTIAL results for real-time updates (US-001, US-002) are acceptable given the decision to use 2-5 minute cached refreshes for performance.

## 6. Artifacts Reference

All detailed artifacts are in `docs/design-sprint/`:
- `stakeholders.json` - full stakeholder profiles with impact scores
- `user-stories.json` - complete story definitions with acceptance criteria
- `journeys.json` - journey-to-story mappings
- `decisions.json` - chosen approaches with rationale
- `validation.json` - findings and resolutions
- `sketches/` - wireframes and flow diagrams
  - `monitor-restock-01-list-view.md`
  - `monitor-restock-02-dashboard.md` (chosen)
  - `monitor-restock-03-search-first.md`
- `debates/` - full debate transcripts
  - `monitor-and-restock.md`
