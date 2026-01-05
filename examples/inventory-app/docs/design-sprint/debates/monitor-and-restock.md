# Debate: Monitor Stock and Reorder Supplies

## Sketches Under Review
- Sketch 01: List View
- Sketch 02: Dashboard-First
- Sketch 03: Search-First

---

## Round 1: Initial Reactions

### Small Business Owner

Looking at these three approaches from my perspective as someone who needs to prevent stockouts while not tying up too much cash in inventory:

**List View (Sketch 01):** This feels like Excel with extra steps. Yes, I can sort by low stock, but I still need to scroll and hunt. When I'm running between helping customers and managing orders, I don't have time to page through lists. The detail view is nice, but getting there takes too many clicks.

**Dashboard (Sketch 02):** This immediately shows me what's on fire. The "Requires Attention" section is exactly what I check for every morning. One-click reorder from the alert? That's huge. The metrics give me confidence I'm not missing anything. My concern: what happens when I have 20 low-stock items? Does it become a wall of alerts?

**Search-First (Sketch 03):** Great for when I know what I'm looking for, but I often don't know what I should be worried about until it's too late. The "Needs Attention" banner at the bottom feels like an afterthought. I'd worry about missing problems that I didn't think to search for.

My instinct: Dashboard, but I need to see how it handles busy periods.

### Accessibility Expert

Evaluating each sketch for keyboard navigation, screen reader compatibility, and WCAG compliance:

**List View (Sketch 01):** Most accessible pattern. Tables and lists have excellent screen reader support. Linear navigation is predictable. Concern: inline status icons need proper alt text. The pagination may cause context loss for screen reader users.

**Dashboard (Sketch 02):** Multiple widget panels create complex tab order. The card-based metrics need proper ARIA landmarks and labels. Concern: the quick reorder modal must trap focus properly. The activity feed as live region could be disruptive.

**Search-First (Sketch 03):** Search autocomplete is notoriously difficult for accessibility. Screen readers struggle with dynamically updating suggestions. Inline actions within cards need clear focus states. Concern: the modal quick order needs escape key handling.

Recommendation: List View is safest. Dashboard is viable with proper ARIA implementation. Search-First requires significant accessibility investment.

### Technical Feasibility Expert

Analyzing implementation complexity, performance, and data requirements:

**List View (Sketch 01):** Straightforward implementation. Pagination handles scale well. Sorting and filtering are solved problems. Detail view is a simple route. Reorder form is standard CRUD. Low risk, low effort.

**Dashboard (Sketch 02):** Moderate complexity. Metrics require aggregation queries that need optimization at scale. Real-time updates for the alert panel need WebSocket or polling strategy. The "days until out" calculation requires sales velocity data pipeline. Concern: expensive queries on every page load without caching.

**Search-First (Sketch 03):** Search quality is make-or-break. Requires either full-text search infrastructure (Elasticsearch/Algolia) or compromise on suggestion quality. Smart suggestions need product ranking algorithm. Higher implementation cost for uncertain UX payoff.

Recommendation: List View is cheapest. Dashboard is feasible with caching layer. Search-First needs infrastructure investment.

### Edge Case Expert

Examining error states, empty states, and boundary conditions:

**All Sketches - Common Issues:**
- What if a product has no sales history? Can't calculate "days until out"
- What if supplier information is missing? Reorder flow breaks
- What if there are 0 products? 1 product? 10,000 products?

**List View (Sketch 01):**
- Empty state for search with no results needed
- What happens with very long product names? Truncation strategy?
- Pagination edge: what if items change while paging?

**Dashboard (Sketch 02):**
- Empty dashboard on first use could feel broken
- What if ALL items are low stock? Alert panel becomes the entire page
- Metrics showing 0% stock rate or negative values?
- Activity feed empty state?

**Search-First (Sketch 03):**
- No search results messaging
- What if search service is down? Entire app unusable?
- Offline handling for the search feature?
- Max suggestions limit when many products match?

Highest risk: Search-First (single point of failure). Dashboard needs empty state work. List View is most forgiving.

---

## Round 2: Responses

### Small Business Owner

Responding to the raised concerns:

The Accessibility Expert's point about Dashboard complexity is concerning, but I'm willing to invest in proper implementation because the payoff is worth it. For my daily workflow, seeing alerts immediately is non-negotiable.

The Technical Expert's caching concern is valid. I don't need real-time to the second - updates every few minutes are fine. That should reduce complexity.

The Edge Case Expert raises a good point about "all items low stock." During holiday season or after a supply chain disruption, this could happen. Maybe the dashboard should summarize: "5 critical, 15 warning" with expand/collapse?

I maintain my preference for Dashboard, with attention to the edge cases raised.

### Accessibility Expert

Responding to implementation discussion:

The business owner's point about caching reducing real-time updates is actually helpful for accessibility. Live regions that update too frequently are problematic. Periodic updates are more manageable.

For the Dashboard approach, I recommend:
1. Clear landmark structure (nav, main, complementary for activity)
2. Alert panel as a list with proper row semantics
3. Skip link to jump to alerts section
4. Announce new alerts via polite aria-live, not assertive

These are achievable. I upgrade Dashboard from "viable with work" to "recommended with implementation notes."

### Technical Feasibility Expert

Agreeing with the caching discussion. If we accept 2-5 minute staleness for metrics, we can:
1. Pre-compute aggregations on inventory write
2. Cache dashboard data at user session level
3. Only refresh on explicit action or page load

For the "all items low" edge case, we could paginate the alert panel: show top 10, link to full filtered list. This bounds the query and rendering cost.

Dashboard is now my recommendation with these constraints documented.

### Edge Case Expert

The pagination solution for alert overload addresses my concern. Additional recommendations:

1. First-time user experience: show sample data or onboarding that explains what the dashboard will show once products are added
2. Sales velocity calculation: require minimum 7 days of data before showing "days until out" - otherwise show "Insufficient data"
3. Missing supplier: allow reorder to proceed but prompt for supplier selection

With these handlers specified, Dashboard is viable. List View remains the fallback if implementation proves too complex.

---

## Human Decision

**Chosen:** Sketch 02: Dashboard-First

**Rationale:** The business owner's need to immediately see what requires attention outweighs the additional implementation complexity. The dashboard pattern aligns with the primary user story (US-001: see stock levels at a glance) and provides the fastest path to action for the reorder workflow (US-003).

Key implementation requirements based on debate:
1. Cache aggregated metrics with 2-5 minute refresh
2. Paginate alert panel to top 10 with link to full list
3. Include ARIA landmarks and proper focus management
4. Design empty/onboarding state for new users
5. Handle missing sales velocity data gracefully

The List View wireframes may inform the "View All" link destination from the dashboard.
