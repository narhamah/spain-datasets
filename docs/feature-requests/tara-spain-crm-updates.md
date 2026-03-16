# TARA Spain CRM Dashboard - Feature Requests

**Requested by:** Marie-France Muzart
**Date:** March 16, 2026
**Context:** Post-meeting with the sales team
**Status:** Under Review

---

## Overview

The sales team has requested a set of CRM Dashboard features focused on pharmacy customer management, route optimization, order tracking, and collection management for the Spain market. These features will build upon the existing geographic dataset infrastructure (census sections, GeoJSON boundaries, income distribution data).

---

## Feature Requests

### FR-01: Pharmacy Map with Status-Based Color Coding

**Priority:** High
**Category:** Map / Visualization

**Description:**
Display pharmacies on the map with different color indicators based on their relationship status:

| Status | Suggested Color | Description |
|--------|----------------|-------------|
| Customer | Green | Active customer with existing orders |
| Prospect - No Visit | Gray | Identified prospect, not yet visited |
| Under Negotiation | Orange/Yellow | In active sales discussions |
| Other (TBD) | TBD | Additional statuses as defined by sales team |

**Requirements:**
- Interactive map layer showing pharmacy locations with color-coded pins/markers
- Legend with status definitions
- Click-to-view pharmacy details from map
- Filter map by status type
- Leverage existing GeoJSON census section boundaries for geographic context

**Data Model Implications:**
- `pharmacies` table with fields: `id`, `name`, `latitude`, `longitude`, `status` (enum: customer, prospect_no_visit, under_negotiation, etc.), `owner_name`, `razon_social`, `address`, `census_section_id`
- Status should be updateable by sales reps

---

### FR-02: Optimal Route Planning

**Priority:** High
**Category:** Route Optimization / Logistics

**Description:**
Generate optimal visit routes for sales reps based on configurable time periods and visit history.

**Parameters:**
- **Time period:** Per week, per month, or per quarter
- **Inputs:** Last visit dates, micro-zone assignments

**Requirements:**
- Algorithm considers last visit date to prioritize overdue visits
- Routes grouped by micro-zones (geographic sub-regions)
- Configurable route period (weekly, monthly, quarterly views)
- Export route to navigation app (Google Maps, Waze, etc.)
- Visual route display on the map

**Data Model Implications:**
- `visits` table: `id`, `pharmacy_id`, `sales_rep_id`, `visit_date`, `notes`, `outcome`
- `micro_zones` table: `id`, `name`, `geometry` (GeoJSON polygon), `census_sections[]`
- `route_plans` table: `id`, `sales_rep_id`, `period_type`, `start_date`, `end_date`, `pharmacies[]`, `optimized_order[]`

**Technical Notes:**
- The existing census section GeoJSON data can serve as the foundation for micro-zone definition
- Route optimization may require integration with a routing API (e.g., Google Directions API, OSRM, or Mapbox)

---

### FR-03: No-Order Alerts

**Priority:** High
**Category:** Alerts / Notifications

**Description:**
Automated alerts for customers who have not placed orders in the last 2-3 months.

**Requirements:**
- Configurable alert threshold (default: 2 months, with option for 3 months)
- Dashboard widget showing at-risk customers
- Notification system (in-app, email, or both)
- Alert should include: customer name, last order date, last order value, assigned sales rep
- Ability to dismiss/snooze alerts with a reason
- Escalation rules for management visibility

**Data Model Implications:**
- `orders` table must track `order_date` per customer
- `alert_settings` table: `id`, `alert_type`, `threshold_days`, `enabled`, `notification_method`
- `alerts` table: `id`, `pharmacy_id`, `alert_type`, `triggered_date`, `status` (active/dismissed/snoozed), `dismissed_reason`

---

### FR-04: Customer SellIN History

**Priority:** Medium-High
**Category:** Customer Page / Analytics

**Description:**
Inside each customer page, display the complete history of their SellIN data in both value (EUR) and units.

**Requirements:**
- Historical SellIN data displayed as a table and chart
- Toggle between value view (EUR) and units view
- Time period filters (monthly, quarterly, yearly, custom range)
- Trend indicators (up/down vs. previous period)
- Export to CSV/Excel
- Comparison with previous year same period

**Data Model Implications:**
- `sell_in` table: `id`, `pharmacy_id`, `product_id`, `collection_id`, `date`, `units`, `value_eur`
- Aggregation views by month, quarter, year

---

### FR-05: Order Details with Financial Breakdown

**Priority:** Medium-High
**Category:** Orders / Finance

**Description:**
Detailed order view showing units received, PLV (Precio de Lista de Venta / List Price), and financial figures from gross to net.

**Requirements:**
- Per-order detail view with line items
- Fields per line item:
  - Product / SKU
  - Units received
  - PLV (list price)
  - Gross amount
  - Discounts applied (by type)
  - Net amount
- Order-level summary totals
- Historical order list per customer with search/filter

**Data Model Implications:**
- `orders` table: `id`, `pharmacy_id`, `order_date`, `status`, `gross_total`, `net_total`
- `order_lines` table: `id`, `order_id`, `product_id`, `units`, `plv_unit_price`, `gross_amount`, `discount_pct`, `discount_amount`, `net_amount`
- `discounts` table: `id`, `name`, `type`, `value`

---

### FR-06: Collection Summary per Customer

**Priority:** Medium
**Category:** Customer Page / Collections

**Description:**
For each customer, display a summary of whether they have introduced each collection or not.

**Requirements:**
- Matrix/grid view: Collections (rows) vs. Introduction Status (columns)
- Clear visual indicator: Introduced (checkmark/green) vs. Not Introduced (X/red)
- Collection details on click (products within collection, dates, quantities)
- Filter by season/year
- Percentage of collection adoption per customer

**Data Model Implications:**
- `collections` table: `id`, `name`, `season`, `year`, `launch_date`
- `collection_products` table: `id`, `collection_id`, `product_id`
- `customer_collections` table: `id`, `pharmacy_id`, `collection_id`, `introduced` (boolean), `introduction_date`, `initial_order_id`

---

### FR-07: Customer Search & Filtering

**Priority:** High
**Category:** Search / UX

**Description:**
Each customer should be filterable by:
- **Name of the Owner/Titular** (person who owns the pharmacy)
- **Razon Social / Name of the Pharmacy** (business name)

**Requirements:**
- Global search bar with type-ahead/autocomplete
- Advanced filter panel supporting both fields
- Partial match / fuzzy search support
- Search results show both owner name and pharmacy name
- Filters persist across navigation

**Data Model Implications:**
- `pharmacies` table needs: `owner_name` (titular), `razon_social` (business name), `pharmacy_name` (trade name)
- Full-text search index on these fields

---

### FR-08: Management Grouping & Reporting

**Priority:** High
**Category:** Management / Reporting

**Description:**
Management-level views with ability to group and aggregate data by multiple dimensions.

**Grouping Dimensions:**
- **By Sales Rep:** View all metrics per sales representative
- **By Month:** Time-based aggregation of all metrics
- **By Collection:** Performance grouped by product collection

**Requirements:**
- Dashboard with selectable grouping dimensions
- Cross-tabulation support (e.g., Sales Rep x Month, Collection x Sales Rep)
- KPI summary cards: total orders, total value, new customers, collection adoption rate
- Drill-down from aggregated view to individual records
- Export reports to Excel/PDF
- Role-based access: management sees all reps, reps see only their own data

**Data Model Implications:**
- `sales_reps` table: `id`, `name`, `email`, `region`, `micro_zones[]`
- `pharmacy_assignments` table: `pharmacy_id`, `sales_rep_id`, `assigned_date`
- Materialized views / summary tables for performant aggregation

---

## Proposed Data Architecture

### Core Entities

```
pharmacies
├── id (PK)
├── name / razon_social
├── owner_name (titular)
├── address
├── latitude, longitude
├── census_section_id (FK → links to existing GeoJSON data)
├── micro_zone_id (FK)
├── status (customer | prospect_no_visit | under_negotiation | ...)
├── assigned_sales_rep_id (FK)
├── created_at, updated_at

sales_reps
├── id (PK)
├── name
├── email
├── role (rep | manager | admin)
├── region

visits
├── id (PK)
├── pharmacy_id (FK)
├── sales_rep_id (FK)
├── visit_date
├── notes
├── outcome

orders
├── id (PK)
├── pharmacy_id (FK)
├── sales_rep_id (FK)
├── order_date
├── gross_total
├── net_total
├── status

order_lines
├── id (PK)
├── order_id (FK)
├── product_id (FK)
├── units
├── plv_unit_price
├── gross_amount
├── discount_pct
├── net_amount

products
├── id (PK)
├── name
├── sku
├── collection_id (FK)
├── plv (list price)

collections
├── id (PK)
├── name
├── season
├── year

sell_in
├── id (PK)
├── pharmacy_id (FK)
├── product_id (FK)
├── date
├── units
├── value_eur

micro_zones
├── id (PK)
├── name
├── geometry (GeoJSON)

alerts
├── id (PK)
├── pharmacy_id (FK)
├── alert_type
├── triggered_date
├── status
```

### Integration with Existing Data

The existing repository provides geographic foundation data that the CRM can leverage:

| Existing Asset | CRM Usage |
|---|---|
| Census section GeoJSON (19 files) | Base map layers, micro-zone definition, geographic filtering |
| Income distribution data | Customer segmentation, territory planning |
| ISO 3166-2 codes | Region/province classification |
| UTM coordinate conversion | Pharmacy geolocation processing |

---

## Implementation Priority (Suggested)

| Phase | Features | Rationale |
|-------|----------|-----------|
| **Phase 1** | FR-01 (Map), FR-07 (Search/Filter), FR-03 (Alerts) | Core visibility and customer management |
| **Phase 2** | FR-04 (SellIN History), FR-05 (Order Details) | Financial tracking and order management |
| **Phase 3** | FR-06 (Collections), FR-08 (Management Reporting) | Analytics and management oversight |
| **Phase 4** | FR-02 (Route Optimization) | Complex feature requiring routing API integration |

---

## Open Questions

1. **Status definitions:** Are "Customer", "Prospect with No Visit", and "Under Negotiation" the complete list of pharmacy statuses, or are more needed?
2. **Micro-zone definition:** How are micro-zones currently defined? Do they map to census sections, postal codes, or custom boundaries?
3. **Alert delivery:** Should alerts be in-app only, or also via email/SMS?
4. **SellIN data source:** Where does SellIN data originate? Manual entry, ERP integration, or file upload?
5. **PLV and discount structure:** What is the full discount waterfall from gross to net (trade discount, prompt payment, volume rebate, etc.)?
6. **Collection cadence:** How many collections per year, and what defines a "collection"?
7. **Sales rep territories:** Are territories fixed or dynamic? How are pharmacies assigned to reps?
8. **User roles:** Beyond sales rep and management, are there other roles (admin, finance, etc.)?

---

*Document created: March 16, 2026*
*Next step: Review with Marie-France and sales team to clarify open questions and confirm priorities.*
