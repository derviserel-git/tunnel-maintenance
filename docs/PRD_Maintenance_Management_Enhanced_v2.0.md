# PRODUCT REQUIREMENTS DOCUMENT
## Maintenance Management Package — ENHANCED v2.0
### Woodworking Manufacturing Facility
### With Odoo Integration Pathway

**Version:** 2.0 — Enhanced with Gap Analysis Additions
**Based on:** v1.0 Original PRD (October 26, 2024)
**Enhanced:** March 3, 2026
**Changes from v1.0:** Added Sections 17–20, enhanced Sections 6.1, 7, 8, 13, 14; added equipment hierarchy, RCA process, calibration management, knowledge capture plan, baseline measurement, seasonal planning, communication protocols, and digital Phase 1 hybrid approach.

---

## 1. EXECUTIVE SUMMARY

**Project Name:** Comprehensive Maintenance Management Package

**Purpose:** Develop a complete, implementable maintenance management system for a woodworking manufacturing facility producing solid wood and panel furniture. The system will bridge current manual operations to future Odoo Maintenance Module integration, ensuring data compatibility and smooth migration.

**Target Users:** Maintenance team (5 people: Head Maintenance Technician, Head Repair Technician, Lead Operator/Maintenance, 2 Unskilled Workers)

**Strategic Context:** This package serves as a transitional system. All data structures, forms, and procedures are designed for eventual migration to Odoo Maintenance Module. The manual system will establish processes, train the team, and generate historical data that will be imported into Odoo.

---

## 2. PROBLEM STATEMENT

### Current State:
- 5+ year operational facility with declining machinery health
- Current maintenance: Daily cleaning, weekly oiling, reactive repairs only
- NO tracking system in place — "lost track" of maintenance activities
- Team members unclear on specific daily/weekly responsibilities
- Equipment mix: Modern Biesse CNC machines + vintage 1950s/60s machinery
- No digital system currently — planning Odoo implementation

### Critical Issues:
- General machinery health degrading
- Risk of unexpected breakdowns increasing
- No accountability or tracking of maintenance activities
- Need immediate solution while Odoo is being implemented
- Risk of data loss if not properly structured for migration
- **NEW:** Tribal knowledge of vintage equipment at risk of being lost
- **NEW:** No baseline measurement exists to prove future improvement

---

## 3. GOALS & SUCCESS CRITERIA

### Primary Goals (Priority Order):
1. **Everyone knows their daily/weekly tasks — CRUCIAL**
2. Eliminate unexpected breakdowns
3. Extend machinery lifespan by 10+ years
4. Implement comprehensive tracking and accountability
5. Create Odoo-compatible data structures for seamless migration
6. **NEW:** Capture tribal knowledge before it is lost
7. **NEW:** Establish current-state baseline to measure improvement

### Success Metrics (6–12 months):
- 100% completion rate on daily/weekly maintenance tasks
- All maintenance activities logged and trackable
- Unplanned downtime reduced to < 2 hours/month
- Mean Time Between Failures > 90 days
- Zero repeat failures (same issue within 30 days)
- Team confidence and competence measurably improved
- Historical data ready for Odoo import with minimal data cleaning
- **NEW:** Baseline document completed in Week 1
- **NEW:** All vintage equipment procedures video-recorded by end of Week 2

---

## 4. FACILITY CONTEXT

### Manufacturing Type:
Woodworking — Solid wood and panel furniture production

### Operating Schedule:
- Single 8-hour shift, Monday–Friday
- Half-day Saturday

### Equipment Inventory:

| Equipment | ID | Type | Age/Era | Criticality |
|-----------|-----|------|---------|-------------|
| Biesse Rover A 1659 | CNC-001 | CNC Router | Modern | HIGH — Core production |
| Biesse Akron 1430 | EB-001 | Edge Bander | Modern | HIGH — Core production |
| Biesse Selco SK470 | PS-001 | Panel Saw | Modern | HIGH — Core production |
| Nesto 4-Axis Lathe | LT-001 | CNC Wood Lathe | Modern | MEDIUM — Specialty work |
| Combination Machine | CM-001 | Multi-function | 1950s vintage | MEDIUM — Needs extra care |
| Band Saw | BS-001 | Cutting | 1960s vintage | MEDIUM — Needs extra care |
| Dust Collector #1 | DC-001 | Extraction | Modern | HIGH — Supports Biesse |
| Dust Collector #2 | DC-002 | Extraction | Modern | HIGH — Supports Biesse |
| Dust Collector #3 | DC-003 | Extraction | Modern | HIGH — Supports Biesse |
| Air Compressor | AC-001 | Pneumatic supply | Modern | HIGH — Workshop-wide |
| Hand Tools | HT-GEN | Various | Mixed | LOW — Easily replaced |

### Equipment Hierarchy & Sub-Components (NEW)

Critical equipment must track sub-components individually for Odoo compatibility and targeted maintenance:

| Parent ID | Component ID | Component Name | Track Separately |
|-----------|-------------|----------------|-----------------|
| CNC-001 | CNC-001-SPN | Spindle | Yes |
| CNC-001 | CNC-001-VAC | Vacuum Pump | Yes |
| CNC-001 | CNC-001-TCH | Tool Changer | Yes |
| CNC-001 | CNC-001-LG | Linear Guides (X/Y/Z) | Yes |
| EB-001 | EB-001-GLP | Glue Pot System | Yes |
| EB-001 | EB-001-CHN | Chain Drive | Yes |
| EB-001 | EB-001-PRR | Pressure Rollers | Yes |
| PS-001 | PS-001-BLD | Main Blade | Yes |
| PS-001 | PS-001-SCB | Scoring Blade | Yes |
| PS-001 | PS-001-FNC | Fence System | Yes |
| DC-001 | DC-001-FLT | Filter Bank | Yes |
| DC-002 | DC-002-FLT | Filter Bank | Yes |
| DC-003 | DC-003-FLT | Filter Bank | Yes |
| AC-001 | AC-001-TNK | Pressure Tank | Yes |

### Maintenance Team Structure:

| Role | Count | Primary Responsibilities |
|------|-------|-------------------------|
| Head Maintenance Technician | 1 | Overall strategy, coordination, reporting |
| Head Technician (Repairs) | 1 | Breakdowns, repairs, upgrades, diagnostics |
| Lead Operator/Maintenance | 1 | Scheduled maintenance execution, training |
| Unskilled Workers | 2 | Daily cleaning, basic greasing/oiling |

---

## 5. SYSTEM ARCHITECTURE & PHASES

This project follows a two-phase approach:

### PHASE 1: Hybrid Manual/Digital System (Immediate — 6–12 months)

**Purpose:** Establish maintenance culture, train team, generate historical data

**Components:**
- Paper-based checklists (shop floor, laminated)
- **NEW: Google Forms for daily digital capture (mobile-friendly)**
- Excel/CSV tracking spreadsheets (Odoo-compatible structure)
- Physical equipment history cards
- Printed maintenance procedures
- **NEW: Video-recorded procedures for vintage equipment**
- Weekly data entry into tracking spreadsheets

**Digital Hybrid Rationale (NEW):**
Using Google Forms in Phase 1 reduces data entry lag and labor by 5–10 hours/week while maintaining full Odoo CSV compatibility. Google Sheets auto-populates from Forms and exports CSV on demand. Paper backup remains for any team member uncomfortable with mobile devices.

**CRITICAL DESIGN PRINCIPLE:** All data fields, categories, and structures mirror Odoo Maintenance Module schema for direct import.

### PHASE 2: Odoo Integration (Future)

**Migration Path:**
1. Import equipment master data into Odoo Maintenance
2. Import historical maintenance records
3. Configure preventive maintenance schedules in Odoo
4. Train team on Odoo mobile/web interface
5. Transition from paper/Google Forms to Odoo logging

**Target Odoo Version:** Odoo 17 Community or Enterprise (validate field mappings against live instance before migration)

**Benefits of Phased Approach:** Team learns maintenance discipline first, technology second. Historical data informs Odoo configuration. No rushed digital implementation that might fail.

---

## 6. DELIVERABLES & COMPONENTS

### 6.1 Core Documentation

| Document | Format | Purpose | Odoo Relevance |
|----------|--------|---------|----------------|
| Enhanced Maintenance Management PRD (this document) | Markdown/PDF | Master strategy document | Defines procedures to configure in Odoo |
| Equipment Database | Excel/CSV | Complete equipment registry with hierarchy | Direct import to Odoo Equipment module |
| Equipment-Specific Procedures | Markdown/PDF | Detailed maintenance instructions per machine | Attach to Odoo equipment records |
| Team Roles & Responsibilities | Markdown/PDF | Clear assignment matrix | Maps to Odoo user/team structure |
| Spare Parts Catalog | Excel/CSV | Parts inventory with specs, min/max, reorder | Import to Odoo Inventory module |
| **NEW: Baseline Measurement Report** | Excel/PDF | Current-state snapshot (Week 1) | Comparison baseline for KPI tracking |
| **NEW: Knowledge Capture Index** | Markdown/PDF | Index of recorded procedures + tribal knowledge | Attach to Odoo equipment records |
| **NEW: Calibration Tracking Log** | Excel | Calibration records for all equipment | Import to Odoo maintenance history |

### 6.2 Daily Operations Tools

| Tool | Format | Purpose | Odoo Relevance |
|------|--------|---------|----------------|
| Daily Checklist — Paper (Laminated) | PDF form | Posted at each machine, reusable with dry erase | Template for Odoo PM tasks |
| **NEW: Daily Checklist — Google Form** | Google Form | Mobile digital submission, auto-logs to Sheets | Pre-migration digital habit |
| Weekly Maintenance Log | Excel/Paper | Detailed task documentation | Weekly data entry → Odoo maintenance requests |
| Work Order Form (with RCA) | PDF/Paper | Breakdown/repair + root cause documentation | Mirrors Odoo maintenance request structure |
| Equipment History Card | Laminated card | Physical record attached to machine | Historical data for Odoo import |
| Safety & Emergency Procedures | Laminated sheets | Posted procedures | Reference for Odoo knowledge base |
| **NEW: Shift Handover Log** | Paper/Form | Ongoing issues, pass-forward between days | Supports Odoo maintenance notes |
| **NEW: Calibration Record Sheet** | Paper/Excel | Results per calibration event | Import to Odoo |

### 6.3 Tracking & Reporting System

| Component | Format | Purpose | Odoo Relevance |
|-----------|--------|---------|----------------|
| Master Tracking Spreadsheet | Excel/Google Sheets | Central data repository | CRITICAL: Structured for Odoo CSV import |
| Monthly Summary Report | Excel template | KPI dashboard | Template for Odoo custom reports |
| Equipment Downtime Log | Excel sheet | Track all stoppages | Import to Odoo for MTBF calculations |
| Maintenance Cost Tracker | Excel sheet | Parts + labor + downtime costs | Import to Odoo for cost analysis |
| Performance Metrics Dashboard | Excel with charts | Visual KPIs | Migrate to Odoo dashboard widgets |
| **NEW: Baseline Comparison Tracker** | Excel | Before/after KPI comparison | Manual KPI tracking |
| **NEW: Spare Parts Stock Tracker** | Excel | Real-time inventory with reorder alerts | Import to Odoo Inventory |

### 6.4 Preventive Maintenance Schedules

| Schedule Type | Format | Purpose | Odoo Relevance |
|---------------|--------|---------|----------------|
| Daily Tasks Matrix | Excel/Printed | Who does what every day | Configure as Odoo recurring tasks |
| Weekly Schedule Calendar | Excel/Printed | Day-by-day assignments | Odoo preventive maintenance calendar |
| Monthly Checklist | Excel/Printed | First of month tasks | Odoo monthly preventive maintenance |
| Quarterly Maintenance Plan | Excel/Printed | Seasonal deep maintenance | Odoo quarterly preventive maintenance |
| Annual Maintenance Calendar | Excel | Yearly major overhauls + seasonal | Odoo annual preventive maintenance |

---

## 7. DATA STRUCTURE REQUIREMENTS

**CRITICAL:** All data collection must align with Odoo 17 Maintenance Module structure.

### 7.1 Equipment Master Data

Required Fields (Odoo Equipment model):

| Field Name | Data Type | Example | Odoo Field |
|------------|-----------|---------|------------|
| Equipment ID | Unique code | CNC-001 | equipment.serial_no |
| Equipment Name | Text | Biesse Rover A 1659 | equipment.name |
| Category | Dropdown | CNC Router | equipment.category_id |
| Manufacturer | Text | Biesse | equipment.partner_id |
| Model | Text | Rover A 1659 | equipment.model |
| Serial Number | Text | [actual S/N] | equipment.serial_no |
| Location | Text | Production Floor A | equipment.location |
| Criticality | Dropdown | High/Medium/Low | equipment.maintenance_team_id |
| Purchase Date | Date | 2018-03-15 | equipment.effective_date |
| Warranty Expiry | Date | 2021-03-15 | equipment.warranty_expiry_date |
| Status | Dropdown | Operational | equipment.maintenance_state |
| **Parent Equipment ID** | Lookup | CNC-001 | equipment.parent_id |
| **Component Flag** | Boolean | TRUE/FALSE | equipment.is_component |

### 7.2 Maintenance Activity Data

Required Fields (Odoo Maintenance Request model):

| Field Name | Data Type | Example | Odoo Field |
|------------|-----------|---------|------------|
| Request ID | Auto-number | MR-2026-001 | maintenance.request.name |
| Date | DateTime | 2026-03-03 08:30 | maintenance.request.schedule_date |
| Equipment | Lookup | CNC-001 | maintenance.request.equipment_id |
| Type | Dropdown | Preventive/Corrective | maintenance.request.maintenance_type |
| Category | Dropdown | Lubrication/Inspection | maintenance.request.category_id |
| Description | Text | Weekly oil change | maintenance.request.description |
| Assigned To | Lookup | Lead Operator | maintenance.request.technician_user_id |
| Duration (hours) | Number | 0.5 | maintenance.request.duration |
| Status | Dropdown | Done/Pending | maintenance.request.stage_id |
| Parts Used | Text/List | Oil filter, 2L oil | maintenance.request.parts |
| Cost | Currency | 45.00 | maintenance.request.cost |
| Notes | Long text | Found bearing noise | maintenance.request.maintenance_note |
| **Root Cause** | Text | Insufficient lubrication | maintenance.request.description (appended) |
| **Corrective Action** | Text | Updated PM schedule | maintenance.request.maintenance_note |
| **Repeat Failure Flag** | Boolean | FALSE | maintenance.request.maintenance_note |

### 7.3 Spare Parts Data (NEW)

Required Fields (Odoo Inventory / MRP module):

| Field Name | Data Type | Example | Odoo Field |
|------------|-----------|---------|------------|
| Part Number | Unique code | SP-CNC-001 | product.default_code |
| Description | Text | Vacuum Seal Kit Rover A | product.name |
| Equipment ID | Lookup | CNC-001 | product.description (linked) |
| Category | Dropdown | Seals/Filters/Bearings/Electrical/Consumables | product.categ_id |
| Supplier | Text | Biesse Parts AU | product.seller_ids |
| Supplier Part No. | Text | BSS-VAC-044 | product.seller_ids.product_code |
| Lead Time (days) | Number | 14 | product.seller_ids.delay |
| Unit Cost | Currency | 85.00 | product.standard_price |
| Min Stock | Number | 2 | product.reorder_point (min_qty) |
| Max Stock | Number | 6 | product.reorder_point (max_qty) |
| Reorder Point | Number | 3 | product.reorder_point.product_min_qty |
| Current Stock | Number | 4 | stock.quant.quantity |
| Location | Text | Parts Shelf A3 | stock.location |

### 7.4 Cost Tracking Data (ENHANCED)

| Field Name | Data Type | Example |
|------------|-----------|---------|
| Work Order ID | Lookup | MR-2026-001 |
| Date | Date | 2026-03-03 |
| Equipment ID | Lookup | CNC-001 |
| Labor Hours | Number | 2.0 |
| Labor Rate ($/hr) | Currency | 35.00 |
| Labor Cost | Calculated | 70.00 |
| Parts Cost (itemized) | Currency | 45.00 |
| Contractor Cost | Currency | 0.00 |
| Downtime Hours | Number | 1.5 |
| Production Rate ($/hr) | Currency | 200.00 |
| Downtime Cost | Calculated | 300.00 |
| Total Incident Cost | Calculated | 415.00 |
| Budget Allocated | Currency | 500.00 |
| Budget Variance | Calculated | +85.00 |

---

## 8. IMPLEMENTATION TIMELINE (REVISED — QUICK WIN APPROACH)

**Key Change from v1.0:** Roll out to 3 critical machines first (Biesse trio), prove the system, then expand. This builds team confidence and allows form refinement before full deployment.

### Phase 1A: Foundation (Weeks 1–2)

| Activity | Owner | Output |
|----------|-------|--------|
| **Baseline Measurement** — document last 6 months from memory | Head Maint Tech | Baseline Report |
| **Knowledge Capture** — video vintage equipment procedures | Head Tech (Repair) | Video library |
| Equipment Master Database — all equipment with hierarchy | Lead Operator | Equipment_Master.xlsx |
| Safety & Emergency Procedures — laminated for shop floor | Head Maint Tech | Safety_Procedures.pdf |
| Daily Checklist — Biesse trio only (paper + Google Form) | Lead Operator | 3x checklists |
| Work Order Form — with RCA template | Head Maint Tech | Work_Order_Form.pdf |
| Communication Protocols — daily huddle, escalation path | Head Maint Tech | Comms_Protocol.pdf |

### Phase 1B: Operations Setup (Weeks 3–4)

| Activity | Owner | Output |
|----------|-------|--------|
| Team Training — Biesse trio procedures + form completion | Lead Operator | Training sign-offs |
| Pilot Run — Biesse trio only, daily checklists + work orders | All team | Live data |
| Weekly Maintenance Log — Biesse trio | Lead Operator | Weekly_Log.xlsx |
| Master Tracking Spreadsheet — Biesse trio tabs | Lead Operator | Master_Tracker.xlsx |
| Spare Parts Catalog — Biesse trio critical parts | Head Tech | Spare_Parts.xlsx |
| Troubleshoot forms — refine based on pilot feedback | All team | Updated forms |

### Phase 1C: Full Expansion (Weeks 5–6)

| Activity | Owner | Output |
|----------|-------|--------|
| Expand checklists — all remaining equipment | Lead Operator | All checklists |
| Expand tracking — full equipment in Master Tracker | Lead Operator | Updated tracker |
| Equipment-Specific Procedures — all machines | Head Tech (Repair) | Procedure docs |
| Monthly Report Template | Lead Operator | Monthly_Report.xlsx |
| Spare Parts — expand to all equipment | Lead Operator | Updated parts catalog |
| Calibration Tracking Log — all equipment | Lead Operator | Calibration_Log.xlsx |

### Phase 1D: Stabilization (Months 2–3)

| Activity | Owner | Output |
|----------|-------|--------|
| Refine procedures based on real experience | All team | Updated procedures |
| Monthly KPI reporting — first report | Head Maint Tech | Monthly Report |
| Quarterly maintenance planning | Head Maint Tech | Q1 Plan |
| Training materials finalized | Lead Operator | Training package |
| Implementation Guide completed | Head Maint Tech | Implementation_Guide.pdf |

### Phase 1E: Optimization & Odoo Prep (Months 4–12)

| Milestone | Timeline | Criteria |
|-----------|----------|----------|
| KPI targets being met | Month 4 | < 2 hrs downtime/month |
| 6 months quality data accumulated | Month 6 | Odoo prep can begin |
| Trial Odoo instance set up | Month 6 | Validate field mappings |
| Data quality audit | Month 9 | > 95% quality score |
| Odoo migration planning | Month 10–12 | Migration plan approved |

---

## 9. TECHNICAL SPECIFICATIONS

### 9.1 File Formats & Tools

| Component | Primary Format | Alternative | Reason |
|-----------|----------------|-------------|--------|
| Documentation | Markdown (.md) | PDF (print) | Version-controllable, portable |
| Tracking Spreadsheets | Excel (.xlsx) with CSV export | Google Sheets | Odoo CSV import ready |
| Forms/Checklists (print) | PDF | Printed paper | Easy printing, field use |
| Forms/Checklists (digital) | Google Forms | Microsoft Forms | Free, mobile-friendly, auto-logs |
| Procedures | Markdown with images | PDF (print) | Include photos/diagrams |
| Reports | Excel with charts | PDF (distribution) | Data analysis capability |
| Video Procedures | MP4 (Google Drive private) | YouTube unlisted | Knowledge preservation |

### 9.2 Excel/CSV Structure Requirements

All Excel tracking files must follow these rules for Odoo compatibility:
- Use consistent column headers matching Odoo field names
- Date format: YYYY-MM-DD (ISO 8601)
- DateTime format: YYYY-MM-DD HH:MM:SS
- Use dropdown lists for categorical data (not free text)
- Equipment references by ID, not name (relational integrity)
- No merged cells (breaks CSV import)
- First row = headers, data starts row 2
- No formulas in data columns (values only for import)
- Separate sheets for: Equipment, Maintenance Requests, Parts, Costs, Downtime, Calibration

### 9.3 Form Design Requirements

- Checkboxes for yes/no items
- Dropdown/circle options for categorical choices
- Date/time fields clearly labeled
- Space for notes/observations
- Signature line for accountability
- Print-friendly (A4 size, minimum 12pt font)
- Laminated versions for shop floor (reusable with dry erase)
- Google Form equivalent mirrors all paper fields exactly

### 9.4 Digital Form Setup (NEW)

Google Forms configuration for daily checklists:
- One form per machine (or one form with machine selector)
- Auto-timestamp on submission
- Mandatory fields: Equipment ID, Date, Technician name
- Response linked to Google Sheet (auto-populate)
- Google Sheet configured with Odoo-compatible column headers
- Monthly CSV export from Google Sheets → ready for Odoo import

---

## 10. ODOO MIGRATION STRATEGY

### 10.1 Pre-Migration Preparation

Before Odoo deployment, ensure:
- Minimum 6 months of clean historical data in Excel/Google Sheets
- All equipment master data complete and validated (including hierarchy)
- Team comfortable with maintenance procedures
- Consistent data entry practices established
- Spare parts inventory organized and catalogued
- Trial Odoo 17 instance validated (field mappings confirmed)
- All CSV exports tested against trial Odoo instance

### 10.2 Migration Sequence

| Step | Activity | Data Source | Validation |
|------|----------|-------------|------------|
| 1 | Configure Odoo 17 Maintenance Module | Manual setup | Test environment created |
| 2 | Create equipment categories & sub-components | Equipment Database Excel | All categories imported |
| 3 | Import equipment master records (parent + children) | Equipment Database CSV | All equipment visible in Odoo |
| 4 | Configure maintenance teams | Team Roles document | Users assigned to teams |
| 5 | Create preventive maintenance templates | Maintenance schedules | Recurring tasks configured |
| 6 | Import historical maintenance data | Tracking spreadsheet CSV | 6–12 months history loaded |
| 7 | Import spare parts catalog | Parts inventory CSV | Parts linked to equipment |
| 8 | Import cost history | Cost Tracker CSV | Financial data verified |
| 9 | Configure mobile access | Odoo settings | Technicians can log via mobile |
| 10 | Parallel run (Google Forms + Odoo) | Dual entry for 2 weeks | Data matches between systems |
| 11 | Go-live: Odoo only | Retire Google Forms | 100% Odoo usage |

### 10.3 Data Validation Checklist

Before finalizing migration:
- Equipment count matches (Excel vs Odoo), including sub-components
- All maintenance history records imported
- Preventive maintenance schedules generate correctly
- Cost data imported accurately
- Spare parts linked to correct equipment
- Reports show correct KPIs
- Mobile app functional for all technicians
- Calibration records imported

---

## 11. SUCCESS METRICS & KPIs

| KPI | Measurement | Target | Tracking Method |
|-----|-------------|--------|-----------------|
| Daily Task Completion | % tasks checked off | 100% | Daily checklist review |
| Weekly Maintenance Completion | % tasks completed on schedule | 100% | Weekly log review |
| Unplanned Downtime | Hours per month | < 2 hours | Downtime log |
| Mean Time Between Failures | Days | > 90 days | Calculated from breakdown log |
| Repeat Failures | Count | 0 | Work order + RCA analysis |
| Maintenance Cost Trend | $/month | Stable or decreasing | Cost tracker |
| Data Entry Timeliness | Days delay | < 2 days | Tracking spreadsheet timestamps |
| Team Training Compliance | % completed | 100% | Training log |
| Spare Parts Stockout | Incidents/month | < 1 | Parts inventory log |
| Odoo Migration Readiness | Data quality score | > 95% | Pre-migration audit |
| **NEW: Baseline vs Current** | % improvement | Positive trend | Baseline Comparison Tracker |
| **NEW: Calibration Compliance** | % on schedule | 100% | Calibration Log |

---

## 12. RISK MANAGEMENT

| Risk | Impact | Mitigation Strategy |
|------|--------|---------------------|
| Team resistance to new procedures | High | Start with 3 machines only. Quick wins. Clear communication of benefits. |
| Inconsistent data entry | High | Weekly review meetings. Lead Operator validates. Simple forms. Google Forms auto-validates. |
| Paper forms lost or damaged | Medium | Laminated copies + Google Form parallel. Weekly digital backup. |
| Excel file corruption | Medium | Daily backups to Google Drive/OneDrive. Version control. |
| Equipment breakdown during transition | High | Maintain current reactive capability. Don't reduce repair resources. |
| Odoo migration data loss | Critical | Test import on staging. Parallel run 2 weeks. Keep Excel/Sheets backup indefinitely. |
| Team turnover during Phase 1 | Medium | Document everything. Video procedures. Cross-train all roles. |
| Odoo deployment delayed | Low | Manual/Google Forms system runs indefinitely. Not dependent on Odoo timeline. |
| **NEW: Tribal knowledge loss** | Critical | Video capture in Weeks 1–2. Document all vintage equipment quirks immediately. |
| **NEW: Data entry burden abandonment** | High | Google Forms reduces burden. Weekly check of completion rates. Simplify if needed. |
| **NEW: Vintage parts unavailability** | High | Catalogue all known parts now. Identify alternative suppliers. Consider fabrication contacts. |
| **NEW: Odoo field mapping mismatch** | Medium | Set up trial Odoo 17 instance at Month 6. Test all CSV imports before migration. |

---

## 13. ROLES & RESPONSIBILITIES MATRIX

| Activity | Head Maint Tech | Head Tech (Repair) | Lead Operator | Unskilled Workers |
|----------|----------------|-------------------|---------------|-------------------|
| Daily checklist completion | | | Validates | Executes |
| Google Form submission | | | Monitors | Submits |
| Weekly maintenance tasks | | Supports | Executes | Assists |
| Data entry to tracking sheets | | | Primary | |
| Monthly reporting | Reviews/approves | | Prepares | |
| Equipment breakdown response | | Primary | Assists | Alerts |
| Preventive maintenance planning | Primary | Supports | Executes | |
| Team training | Oversees | Delivers | Delivers basic | Receives |
| Spare parts management | Approves purchases | Monitors usage | Tracks inventory | |
| Odoo migration planning | Primary | Supports | Supports | |
| Safety compliance | Oversees | Enforces | Enforces | Follows |
| **NEW: Knowledge capture sessions** | Organises | **Primary** | Assists | Assists |
| **NEW: Video recording procedures** | Approves | **Demonstrates** | Records | |
| **NEW: Calibration records** | | Executes | Documents | |
| **NEW: Baseline measurement** | **Primary** | Contributes | Contributes | |
| **NEW: Daily huddle facilitation** | **Primary** | Attends | Attends | Attends |
| **NEW: Shift handover log** | | | **Primary** | Contributes |

---

## 14. BUDGET CONSIDERATIONS

### Phase 1 Implementation Costs:

| Item | Estimated Cost | Notes |
|------|---------------|-------|
| Printing (forms, procedures) | $200–300 | Laminated copies for shop floor |
| Binders & organisation supplies | $100–150 | Log books, clipboards, file folders |
| Excel/Office licenses | $0–150/year | If not already owned |
| Google Workspace (if needed) | $0–72/user/year | Free tier sufficient for Phase 1 |
| External training (if needed) | $500–1000 | Biesse technician, safety training |
| Spare parts initial stock | $2000–5000 | Establish minimum inventory |
| **NEW: Video recording equipment** | $0–200 | Phone camera sufficient; tripod optional |
| **NEW: Cloud storage** | $0–100/year | Google Drive or OneDrive |
| Time investment (internal) | ~60 hours | Setup, training, data entry, video capture |
| **TOTAL PHASE 1** | **$3000–7200** | One-time + recurring |

### Future Odoo Costs (for planning):
- Odoo 17 Maintenance Module license: ~$35–50/user/month (Enterprise); Free (Community)
- Implementation/configuration: $2000–5000 (consultant or internal)
- Training: $500–1000
- Mobile devices (if needed): $200–400/device

---

## 15. DOCUMENT CONTROL

| Field | Value |
|-------|-------|
| Version | 2.0 — Enhanced |
| Original Created | October 26, 2024 |
| Enhanced | March 3, 2026 |
| Author | Claude (AI Assistant) |
| Review Cycle | Monthly during Phase 1 |
| Distribution | Head Maintenance Technician, Management, Development Team |

### Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-10-26 | Initial PRD |
| 2.0 | 2026-03-03 | Added Sections 17–20; enhanced equipment hierarchy; added RCA; spare parts detail; knowledge capture plan; baseline measurement; digital hybrid Phase 1; revised timeline; enhanced training structure; calibration management; communication protocols; cost tracking detail |

---

## 16. NEXT STEPS FOR CLAUDE CODE

### Priority Order for Implementation:

**IMMEDIATE (Phase 1A):**
1. Create project folder structure ✓ DONE
2. Build Equipment Master Database (Excel — all 9 equipment + sub-components)
3. Generate daily checklist forms — Biesse trio first (PDF + Google Form spec)
4. Create Work Order Form with RCA template (PDF)
5. Build Master Tracking Spreadsheet (Google Sheets/Excel — Odoo compatible)
6. Create Spare Parts Catalog (Excel — with min/max/reorder)

**PHASE 1B:**
7. Create equipment-specific procedure documents (Markdown/PDF)
8. Develop weekly maintenance log template
9. Build monthly report template (Excel with KPI dashboard)
10. Create Implementation Guide for team (PDF)
11. Create Baseline Measurement Report template

**PHASE 1C:**
12. Safety & Emergency Procedures (per machine, laminated format)
13. Training Materials (role-specific)
14. Calibration Tracking Log
15. Communication Protocols document

---

## 17. SAFETY INTEGRATION (NEW)

### 17.1 Lockout/Tagout (LOTO) Requirements

All maintenance activities on powered equipment require LOTO procedures. A laminated LOTO card must be posted at each machine.

| Equipment | Energy Sources | LOTO Steps |
|-----------|---------------|------------|
| CNC-001 (Biesse Rover A) | Electrical 3-phase, Pneumatic | 1. Switch off main isolator. 2. Drain pneumatic lines. 3. Apply lock + tag. 4. Verify zero energy. |
| EB-001 (Biesse Akron) | Electrical 3-phase, Pneumatic, Thermal (glue pot) | 1. Switch off main isolator. 2. Allow glue pot to cool (30 min). 3. Drain pneumatic. 4. Apply lock + tag. |
| PS-001 (Biesse Selco) | Electrical 3-phase, Pneumatic | 1. Switch off main isolator. 2. Allow blade to stop fully. 3. Drain pneumatic. 4. Apply lock + tag. |
| CM-001 (Combination) | Electrical single-phase, Mechanical (belts) | 1. Switch off isolator. 2. Wait for all motion to stop. 3. Apply lock + tag. |
| BS-001 (Band Saw) | Electrical single-phase | 1. Switch off isolator. 2. Wait for blade stop. 3. Apply lock + tag. |
| DC-001/002/003 | Electrical 3-phase | 1. Switch off isolator. 2. Wait for fan stop. 3. Apply lock + tag. |
| AC-001 (Compressor) | Electrical, Pneumatic (stored pressure) | 1. Switch off isolator. 2. Open drain valve — release all pressure. 3. Verify gauge reads zero. 4. Apply lock + tag. |

### 17.2 PPE Requirements Matrix

| Task | Safety Glasses | Hearing Protection | Gloves | Dust Mask | Safety Boots |
|------|---------------|-------------------|--------|-----------|--------------|
| Daily cleaning | Yes | If machine running nearby | Yes | Yes (P2) | Yes |
| Lubrication | Yes | No | Yes | No | Yes |
| Blade changes | Yes | No | Cut-resistant | No | Yes |
| Electrical inspection | Yes | No | Insulated | No | Yes |
| Dust collector service | Yes | No | Yes | Yes (P3) | Yes |
| Compressor service | Yes | No | Yes | No | Yes |
| Vintage machine service | Yes | Yes | Yes | Yes (P2) | Yes |

### 17.3 Emergency Contacts (Template — Fill in actual numbers)

| Emergency | Contact | Number |
|-----------|---------|--------|
| Fire / Medical / Police | Emergency Services | 000 |
| Head Maintenance Technician | [Name] | [Phone] |
| Head Technician (Repairs) | [Name] | [Phone] |
| Facility Manager | [Name] | [Phone] |
| Biesse Technical Support | Biesse Australia | [Phone] |
| Electrician (contracted) | [Name/Company] | [Phone] |
| First Aid Officer | [Name] | [Location] |

### 17.4 Incident Reporting Process

1. **Immediate:** Secure area, treat injury, call emergency services if needed
2. **Within 1 hour:** Notify Head Maintenance Technician
3. **Within 24 hours:** Complete Incident Report Form
4. **Within 48 hours:** Root Cause Analysis
5. **Within 1 week:** Corrective action implemented and documented
6. All incidents logged in Master Tracking Spreadsheet (Incidents tab)

---

## 18. MAINTENANCE SCHEDULING PROTOCOL (NEW)

### 18.1 When Maintenance Occurs

| Maintenance Type | Timing | Approval Required |
|-----------------|--------|------------------|
| Daily checks (pre-start) | First 15 min of shift | No |
| Daily cleaning (post-production) | Last 15 min of shift | No |
| Weekly lubrication/inspection | Saturday morning (half-day) | No |
| Monthly deep maintenance | First Saturday of month | Production Manager notified |
| Quarterly overhauls | Scheduled Saturday or planned shutdown | Management approval |
| Emergency breakdown repair | Immediately | Head Maint Tech notified within 15 min |

### 18.2 Production Coordination

- **Weekly:** Lead Operator notifies Production Manager of Saturday maintenance scope every Friday
- **Monthly:** Head Maintenance Technician presents next month's maintenance plan at monthly management meeting
- **Emergency:** Head Maintenance Technician has authority to halt production on safety grounds; notifies Production Manager immediately

### 18.3 Maintenance Windows — Communication Flow

```
Emergency Breakdown:
Unskilled Worker → Lead Operator → Head Tech (Repair) → Head Maint Tech → Production Manager

Planned Maintenance:
Head Maint Tech → Lead Operator → Production Manager (notification) → Execute
```

### 18.4 Daily Huddle Format

**Time:** First 10 minutes of each shift
**Facilitator:** Head Maintenance Technician (or Lead Operator in absence)
**Agenda:**
1. Yesterday's issues — anything carried forward? (2 min)
2. Today's scheduled maintenance — who, what, when (3 min)
3. Equipment status — any concerns? (2 min)
4. Safety — any hazards to note? (2 min)
5. Questions (1 min)

**Output:** Shift Handover Log updated before huddle ends

---

## 19. DATA MANAGEMENT PROCEDURES (NEW)

### 19.1 File Naming Conventions

| Document Type | Convention | Example |
|---------------|-----------|---------|
| Monthly tracking files | `Maintenance_Tracking_YYYY-MM.xlsx` | `Maintenance_Tracking_2026-03.xlsx` |
| Work orders | `WO_YYYY-MM-DD_EQ-ID.pdf` | `WO_2026-03-03_CNC-001.pdf` |
| Procedure documents | `Procedure_EQ-ID_YYYY-MM.md` | `Procedure_CNC-001_2026-03.md` |
| Monthly reports | `Monthly_Report_YYYY-MM.xlsx` | `Monthly_Report_2026-03.xlsx` |
| Baseline report | `Baseline_Measurement_YYYY-MM.xlsx` | `Baseline_Measurement_2026-03.xlsx` |
| Video procedures | `Video_EQ-ID_Description.mp4` | `Video_CM-001_Weekly_Lubrication.mp4` |

### 19.2 Access Control

| File | Edit Access | Read Access |
|------|------------|-------------|
| Master Tracking Spreadsheet | Lead Operator only | All team |
| Equipment Master Database | Head Maint Tech only | All team |
| Spare Parts Catalog | Lead Operator + Head Maint Tech | All team |
| Monthly Reports | Head Maint Tech | Management |
| Work Order Forms | Head Tech (Repair) + Lead Operator | All team |

### 19.3 Backup Schedule

| Action | Frequency | Method | Location |
|--------|-----------|--------|----------|
| Auto-save Google Sheets | Real-time | Google Drive | Cloud |
| Excel file backup | Daily (end of day) | Copy to Google Drive | Cloud |
| Archive monthly files | First of each month | Move to Archive folder | Cloud |
| Full backup verification | Weekly | Check file accessible | Cloud |

### 19.4 Data Entry Standards

- All data entered within 24 hours of maintenance activity (target: same day)
- Lead Operator reviews all entries at weekly maintenance meeting
- Corrections made with note: "Corrected by [Name] on [Date] — Reason: [Reason]"
- Never delete entries — mark as void with explanation
- Monthly data quality check before report generation

---

## 20. BASELINE MEASUREMENT PLAN (NEW)

### 20.1 Purpose

Without a documented baseline, improvement cannot be demonstrated. Week 1 priority is to retrospectively document the current state so KPIs can show progress.

### 20.2 Baseline Data to Collect (Week 1)

Gather from memory, team interviews, and any existing records:

| Metric | Collection Method | Responsible |
|--------|-----------------|-------------|
| Breakdown incidents (last 6 months) | Team interview + memory | Head Maint Tech leads |
| Estimated downtime hours (last 6 months) | Team estimate | Head Tech (Repair) |
| Most frequent failures (by machine) | Team memory | Head Tech (Repair) |
| Current spare parts on hand | Physical count | Lead Operator |
| Estimated maintenance costs (last 6 months) | Invoice review | Head Maint Tech |
| Current maintenance activities performed | Team interview | Lead Operator |
| Current knowledge gaps identified | Team self-assessment | All team |

### 20.3 Baseline Report Format

The Baseline Measurement Report will contain:
1. **Equipment Status Summary** — current health rating per machine (Poor/Fair/Good)
2. **Estimated Incident History** — breakdown incidents by machine (last 6 months)
3. **Estimated Downtime** — hours lost by machine (last 6 months)
4. **Knowledge Gap Assessment** — what team knows/doesn't know per machine
5. **Current Spare Parts Inventory** — what's on hand vs what's needed
6. **Team Capability Assessment** — training needs by role
7. **Baseline KPIs** — starting values for all KPIs in Section 11

---

## 21. KNOWLEDGE CAPTURE PLAN (NEW)

### 21.1 Purpose

The 1950s/60s vintage equipment (CM-001, BS-001) carries tribal knowledge held by experienced team members. This knowledge must be captured immediately in case of team turnover.

### 21.2 Knowledge Capture Sessions — Schedule

| Session | Machine | Duration | Recorder | Content |
|---------|---------|----------|----------|---------|
| 1 | CM-001 — Weekly lubrication | 1 hour | Lead Operator (films) | Head Tech demonstrates |
| 2 | CM-001 — Belt tension check | 30 min | Lead Operator (films) | Head Tech demonstrates |
| 3 | BS-001 — Blade tensioning | 45 min | Lead Operator (films) | Head Tech demonstrates |
| 4 | BS-001 — Table alignment | 30 min | Lead Operator (films) | Head Tech demonstrates |
| 5 | CM-001 — Known quirks/workarounds | 1 hour | Head Maint Tech (interviews) | Free-form interview |
| 6 | BS-001 — Known quirks/workarounds | 1 hour | Head Maint Tech (interviews) | Free-form interview |
| 7 | Parts identification — vintage machines | 1 hour | Head Maint Tech (documents) | Photograph all parts |

### 21.3 Knowledge Capture Output

For each machine, produce:
- **Video library** (stored in Google Drive, private, named per convention)
- **Written procedure** with screenshots from video
- **Parts list** — photographed with labels + known substitute parts
- **Quirks document** — non-obvious things that "only experienced people know"
- **Supplier contacts** — where to get parts, who to call for fabrication

### 21.4 Knowledge Index

Maintain a `Knowledge_Index.md` file linking to all video and procedure resources:

```
# Knowledge Capture Index

## CM-001 — Combination Machine (1950s)
- [Video] Weekly Lubrication → Google Drive link
- [Video] Belt Tension Check → Google Drive link
- [Doc] CM-001 Known Quirks → /procedures/Procedure_CM-001.md
- [Parts] CM-001 Parts Photos → Google Drive folder link

## BS-001 — Band Saw (1960s)
- [Video] Blade Tensioning → Google Drive link
- [Video] Table Alignment → Google Drive link
- [Doc] BS-001 Known Quirks → /procedures/Procedure_BS-001.md
- [Parts] BS-001 Parts Photos → Google Drive folder link
```

---

## 22. CALIBRATION MANAGEMENT (NEW)

### 22.1 Equipment Requiring Calibration

| Equipment | Calibration Type | Frequency | Responsible | Tools Needed |
|-----------|----------------|-----------|-------------|-------------|
| CNC-001 (Biesse Rover A) | Axis calibration, work table level | Quarterly | Head Tech (Repair) / Biesse tech | Laser level, calibration bar |
| EB-001 (Biesse Akron) | Trimming unit alignment, temperature | Monthly | Head Tech (Repair) | Thermometer, feeler gauge |
| PS-001 (Biesse Selco) | Blade angle, fence parallel | Monthly | Head Tech (Repair) | Engineer's square, dial gauge |
| LT-001 (Nesto Lathe) | Axis alignment, tailstock | Quarterly | Head Tech (Repair) | Dial gauge, alignment bar |
| Measuring Hand Tools | General calibration check | Monthly | Lead Operator | Reference square, test pieces |

### 22.2 Calibration Record Fields

| Field | Example |
|-------|---------|
| Calibration ID | CAL-2026-001 |
| Date | 2026-03-03 |
| Equipment ID | CNC-001 |
| Calibration Type | Axis (X/Y/Z) |
| Performed By | Head Tech (Repair) |
| Result | Pass / Fail / Adjusted |
| Measurement Before | X: +0.3mm deviation |
| Measurement After | X: ±0.05mm |
| Next Calibration Due | 2026-06-03 |
| Notes | Z-axis required adjustment |

---

## 23. ROOT CAUSE ANALYSIS PROCESS (NEW)

### 23.1 When RCA is Required

RCA is mandatory for:
- Any unplanned equipment breakdown
- Any repeat failure (same issue within 30 days)
- Any safety incident
- Any downtime > 1 hour

### 23.2 5 Whys Template (on Work Order Form)

```
INCIDENT: [Brief description]
EQUIPMENT: [Equipment ID]
DATE: [Date]

WHY 1: Why did the failure occur?
→ Answer:

WHY 2: Why did [Answer 1] happen?
→ Answer:

WHY 3: Why did [Answer 2] happen?
→ Answer:

WHY 4: Why did [Answer 3] happen?
→ Answer:

WHY 5: Why did [Answer 4] happen?
→ ROOT CAUSE:

CORRECTIVE ACTION: [What will prevent recurrence?]
PREVENTIVE ACTION: [What PM schedule change is needed?]
RESPONSIBLE: [Who will implement?]
DUE DATE: [When will it be done?]
```

### 23.3 Recurring Issue Identification

At each monthly review, check for:
- Same equipment, same failure type, within 30 days → Flag as repeat failure (KPI breach)
- Same failure type across multiple machines → Systemic issue, escalate to Head Maint Tech
- 3+ failures on same machine in 1 month → Condition assessment required

---

## EQUIPMENT-SPECIFIC MAINTENANCE NOTES

### Biesse Rover A 1659 — CNC-001
- **Daily:** Clean working surface, check vacuum system, visual inspection of tools
- **Weekly:** Lubricate linear guides (X, Y, Z axes), check tool magazine operation, inspect cables
- **Monthly:** Deep clean spindle area, calibrate work table, check vacuum pod seals
- **Quarterly:** Professional calibration, replace worn vacuum seals, service vacuum pump
- **Critical:** Never allow sawdust buildup on linear guides. Monitor spindle temperature. Maintain optimal vacuum pressure.
- **Sub-components:** Track spindle hours separately. Replace vacuum seals when suction drops > 10%.

### Biesse Akron 1430 — EB-001
- **Daily:** Clean glue pot area, check heating elements, inspect edge bands
- **Weekly:** Lubricate chain drives, check pressure rollers, clean scraper blades
- **Monthly:** Inspect glue heating system, check all rollers for alignment, test automatic feed
- **Quarterly:** Replace worn pressure pads, service hydraulic system, calibrate trimming units
- **Critical:** Maintain correct glue temperature (verify with thermometer weekly). Keep chain tension per spec.

### Biesse Selco SK470 — PS-001
- **Daily:** Clean saw blade and rails, check blade guard, visual inspection
- **Weekly:** Lubricate carriage rails, check blade alignment, inspect scoring blade
- **Monthly:** Check fence accuracy, lubricate lift mechanisms, inspect electrical connections
- **Quarterly:** Professional blade sharpening/replacement, calibrate cutting angles, check motor bearings
- **Critical:** Blade alignment is critical for accurate cuts. Clean resin buildup immediately.

### Nesto 4-Axis CNC Wood Lathe — LT-001
- **Daily:** Clean work area, check tool condition, visual spindle inspection
- **Weekly:** Lubricate spindle bearings, check tailstock alignment, inspect all 4 axes
- **Monthly:** Calibrate axes, check chuck jaws, inspect electrical cabinet
- **Quarterly:** Professional calibration, replace worn chuck components, service pneumatic system
- **Critical:** Wood lathe spindles need frequent oiling. Monitor vibration — any new vibration = immediate inspection.

### Vintage Combination Machine — CM-001 (1950s)
- **Daily:** Basic cleaning, check for loose parts, listen for unusual sounds
- **Weekly:** HEAVY lubrication (all moving parts), check belt tension, clean rust prevention
- **Monthly:** Deep inspection of all components, tighten all fasteners, check alignment
- **Quarterly:** Professional assessment, replace worn belts/bearings, repaint rusty areas
- **Critical:** Requires MORE maintenance than modern equipment. Oil liberally. Safety guards may be inadequate — assess and upgrade if possible. **Knowledge capture sessions mandatory.**

### Band Saw — BS-001 (1960s)
- **Daily:** Inspect blade condition, check tension, clean table
- **Weekly:** Lubricate guides and bearings, check blade tracking
- **Monthly:** Blade tension check, wheel alignment, deep clean
- **Quarterly:** Blade replacement, bearing inspection, safety guard check
- **Critical:** Blade tension critical — too loose causes wandering cuts, too tight causes blade breakage. **Knowledge capture sessions mandatory.**

### Dust Collectors — DC-001, DC-002, DC-003
- **Daily:** Empty collection bins, check suction at machines, visual filter inspection
- **Weekly:** Clean/replace filters, check ductwork for leaks, inspect fan blades
- **Monthly:** Deep clean entire system, check motor bearings, inspect electrical connections
- **Quarterly:** Replace all filters, service motors, check structural integrity of ductwork
- **Critical:** Full bags/filters reduce suction causing sawdust buildup on machines. **Fire hazard — empty daily without exception.**

### Air Compressor — AC-001
- **Daily:** Drain condensate, check pressure gauge, listen for unusual sounds
- **Weekly:** Check air filter, inspect hoses for leaks, test pressure regulator
- **Monthly:** Clean intake filter, check oil level (if oil-lubricated), inspect tank for rust
- **Quarterly:** Replace air filter, change compressor oil, professional pressure test
- **Critical:** Moisture causes rust — drain daily without exception. Pressure tank is a pressure vessel — never exceed rated pressure. Annual professional inspection recommended.

---

*END OF ENHANCED PRD v2.0*
