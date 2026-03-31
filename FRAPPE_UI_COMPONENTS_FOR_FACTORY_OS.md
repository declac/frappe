# Frappe UI/UX Components — What to Bring to Factory OS

This document catalogs the UI/UX components, patterns, and architecture from Frappe that are relevant for building a Factory OS application.

---

## Architecture Overview

| Layer | Technology | Notes |
|-------|-----------|-------|
| **Frontend Framework** | Vue 3.3 + jQuery (legacy) | Vue for builders; jQuery for forms/views |
| **State Management** | Pinia 2.0 + Vuex 4.0 | Pinia for new components |
| **Build Tool** | ESBuild | Fast bundling with Vue SFC support |
| **CSS Framework** | Bootstrap 4.6 + custom "Espresso" design tokens | SCSS with CSS custom properties |
| **Realtime** | Socket.io 4.7 | Bidirectional comms with room-based targeting |
| **Rich Text** | Quill 2.0 | With @mention plugin |
| **Code Editor** | Ace.js | Syntax highlighting |
| **Charts** | Frappe Charts 2.0 | Lightweight charting |
| **Data Tables** | Frappe DataTable 1.19 | High-performance grid |
| **Gantt** | Frappe Gantt 1.2 | Timeline/scheduling |
| **Calendar** | FullCalendar 6.1 | Event calendar |
| **Maps** | Leaflet + plugins | GIS/geolocation |

---

## 1. Application Shell (Must-Have)

### Navbar / Toolbar
- **Files:** `frappe/public/js/frappe/ui/toolbar/toolbar.js`, `navbar.html`
- Logo, user menu, help section, announcement banner, read-only mode indicator
- Responsive with mobile support

### Sidebar Navigation
- **Files:** `frappe/public/js/frappe/ui/sidebar/sidebar.js` (749 lines)
- Collapsible/expandable sidebar with workspace-based navigation
- Sections, nested items, icons, badges
- User-customizable via `sidebar_editor.js`
- Standard items: Search (Ctrl+K), Notifications

### Command Palette / Awesome Bar
- **Files:** `frappe/public/js/frappe/ui/toolbar/awesome_bar.js`, `search_utils.js`, `fuzzy_match.js`
- Global search with Ctrl+K shortcut
- Searches: documents, pages, modules, tags, recent, calculations
- Fuzzy matching for typo tolerance

### Routing
- **Files:** `frappe/public/js/frappe/router.js`, `router_history.js`
- URL-based routing: `/desk/doctype/name` pattern
- History tracking, back/forward navigation
- View factory pattern for List/Form/Report/Tree/Dashboard

### Breadcrumbs
- **File:** `frappe/public/js/frappe/views/breadcrumbs.js`
- Auto-generated: Workspace > List > Form
- Module-aware with preferred module memory

### Workspace System
- **Files:** `frappe/public/js/frappe/views/workspace/workspace.js`
- Block-based content pages (EditorJS)
- Blocks: cards, shortcuts, charts, number cards, quick lists, custom HTML
- Public and private (per-user) workspaces

---

## 2. Form System (Crown Jewel)

The form system generates full CRUD interfaces from metadata. This is the most valuable pattern for Factory OS where you'll define many entity types (machines, work orders, parts, operators, etc.).

### Core Form Components
| Component | File | Purpose |
|-----------|------|---------|
| Form Controller | `form/form.js` | Full form lifecycle management |
| Layout Engine | `form/layout.js` | Tabs, sections, columns from field definitions |
| Section | `form/section.js` | Collapsible card-style grouping |
| Tab | `form/tab.js` | Tab navigation with icons |
| Column | `form/column.js` | 12-column responsive grid |
| Toolbar | `form/toolbar.js` | Save, Submit, Amend, Cancel, Delete |
| Dashboard | `form/dashboard.js` | In-form stats, charts, links |
| Quick Entry | `form/quick_entry.js` | Simplified create dialog |
| Undo Manager | `form/undo_manager.js` | Undo/redo support |
| Form Tour | `form/form_tour.js` | Guided onboarding |
| Workflow | `form/workflow.js` | State transitions |

### 54 Field Types (`form/controls/`)

**Essential for Factory OS:**

| Type | File | Factory OS Use Case |
|------|------|-------------------|
| Data | `data.js` | Part numbers, serial numbers |
| Int / Float | `int.js`, `float.js` | Quantities, measurements |
| Currency | `currency.js` | Costs, pricing |
| Select | `select.js` | Status dropdowns, machine states |
| Link | `link.js` | References (machine → work center, order → customer) |
| Dynamic Link | `dynamic_link.js` | Polymorphic references |
| Date / DateTime | `date.js`, `datetime.js` | Schedules, timestamps |
| Duration | `duration.js` | Cycle times, setup times |
| Check | `check.js` | Boolean flags |
| Table | `table.js` | Bill of materials, operation steps |
| Attach / AttachImage | `attach.js`, `attach_image.js` | Drawings, photos, SOPs |
| Text Editor | `text_editor.js` | Instructions, notes |
| Code | `code.js` | G-code, scripts, formulas |
| Barcode | `barcode.js` | Part/location scanning |
| Rating | `rating.js` | Quality ratings |
| Geolocation | `geolocation.js` | Machine/warehouse locations |
| Signature | `signature.js` | Sign-offs, approvals |
| Color | `color.js` | Status colors, visual coding |
| Phone | `phone.js` | Contact numbers |
| Comment | `comment.js` | Threaded discussions with @mentions |
| Password | `password.js` | API keys, credentials |
| Percent | `percent.js` | Yield, efficiency metrics |

**Layout Fields:**
- Section Break, Column Break, Tab Break — Structure the form
- HTML, Heading — Display-only content

### Grid / Child Table System
- **Files:** `form/grid.js`, `grid_row.js`, `grid_row_form.js`, `grid_pagination.js`
- Inline editing with toggle to expanded row form
- Clipboard paste (paste from Excel)
- Download/Upload CSV
- Pagination for large child tables
- **Factory OS use:** BOM lines, routing operations, quality check items

### Form Sidebar
- **Files:** `form/sidebar/`
- Assign to users, file attachments, document sharing, followers
- "Who's viewing" real-time presence
- **Factory OS use:** Assign operators, attach drawings, share with QA

### Form Timeline / Activity Feed
- **Files:** `form/footer/form_timeline.js`, `version_timeline_content_builder.js`
- Comments, version diffs, assignments, status changes, attachments
- Full audit trail
- **Factory OS use:** Track all changes to work orders, quality records

---

## 3. List & View System

### List View
- **Files:** `list/list_view.js`, `base_list.js`
- Skeleton loading, filters, sorting, pagination
- Column configuration and persistence
- Group-by sidebar, bulk operations (delete, update, assign)
- **Factory OS use:** Work order lists, inventory lists, machine lists

### Alternative Views (Same Data, Different Presentation)
| View | File | Factory OS Use Case |
|------|------|-------------------|
| Calendar | `views/calendar/calendar.js` | Maintenance schedules, shift planning |
| Kanban | `views/kanban/kanban_view.js` | Work order status boards |
| Gantt | `views/gantt/gantt_view.js` | Production scheduling |
| Tree | `views/treeview.js` | BOM hierarchy, location hierarchy |
| Dashboard | `views/dashboard/dashboard_view.js` | KPI dashboards |
| Map | `views/map/map_view.js` | Factory floor layout |
| Image | `views/image/image_view.js` | Part/product catalogs |
| Report | `views/reports/query_report.js` | Production reports, OEE |

---

## 4. Widget System

### Dashboard Widgets (`frappe/widgets/`)
| Widget | File | Factory OS Use Case |
|--------|------|-------------------|
| Number Card | `number_card_widget.js` | KPIs: OEE, throughput, defect rate |
| Chart | `chart_widget.js` | Production trends, downtime analysis |
| Quick List | `quick_list_widget.js` | Recent work orders, open alerts |
| Shortcut | `shortcut_widget.js` | Quick links to key screens |
| Links | `links_widget.js` | Related documents |
| Custom Block | `custom_block_widget.js` | Custom HTML/embeds |
| Onboarding | `onboarding_widget.js` | New user setup |

---

## 5. Dialog & Modal System

### Dialog Component
- **File:** `ui/dialog.js`
- Extends FieldGroup — can contain any form field types
- Primary/secondary actions, minimize, size options (sm/lg/xl)
- Static (non-dismissible) option
- **Factory OS use:** Confirmation dialogs, quick-create, settings

### Filter System
- **Files:** `ui/filters/filter.js`, `filter_list.js`, `field_select.js`
- Dynamic filter building with field type awareness
- URL persistence
- **Factory OS use:** Filter work orders by status, date, machine

### Special Pickers
- `icon_picker/icon_picker.js` — Icon selection
- `color_picker/color_picker.js` — Color selection
- `phone_picker/phone_picker.js` — International phone
- `ui/address_autocomplete/` — Address autocomplete

---

## 6. Vue 3 Components (Modern Layer)

### Form Builder (`public/js/form_builder/`)
- 24 Vue SFC files
- Visual drag-and-drop form designer
- Field palette, property editor, section/column/tab management
- **Factory OS use:** Let factory admins design custom forms

### Workflow Builder (`public/js/workflow_builder/`)
- 6 Vue SFC files using VueFlow (node graph editor)
- Visual state machine designer
- **Factory OS use:** Design approval flows, production workflows

### Print Format Builder (`public/js/print_format_builder/`)
- 9 Vue SFC files
- Visual print layout designer with live preview
- **Factory OS use:** Design labels, work order travelers, packing slips

### File Uploader (`public/js/frappe/file_uploader/`)
- 7 Vue SFC files
- Drag-drop upload, file browser, image cropper, web links
- Progress ring indicator
- **Factory OS use:** Upload drawings, SOPs, inspection photos

---

## 7. Design System: "Espresso" (`public/scss/espresso/`)

### Design Tokens
- **Colors:** 50-900 shades for 12 color families (gray, blue, green, red, orange, amber, yellow, cyan, teal, violet, pink, purple)
- **Spacing:** xs, sm, md, lg, xl, 2xl scale
- **Typography:** Type scales and font definitions
- **Borders:** Radius and style tokens
- **Shadows:** Elevation levels

### Theme System
- CSS custom properties (`--primary`, `--bg-color`, `--fg-color`, etc.)
- Light/dark mode via `[data-theme]` attribute
- Theme switcher component (`ui/theme_switcher.js`)

### Key SCSS Files
| File | Purpose |
|------|---------|
| `common/buttons.scss` | Button styles |
| `common/controls.scss` | Form control styles |
| `common/form.scss` | Form layout |
| `common/grid.scss` | Grid system |
| `common/modal.scss` | Modal/dialog |
| `common/alert.scss` | Alerts/notifications |
| `desk/sidebar.scss` | Sidebar |
| `desk/kanban.scss` | Kanban board |
| `desk/calendar.scss` | Calendar |
| `desk/list.scss` | List view |
| `desk/timeline.scss` | Activity feed |
| `desk/toast.scss` | Toast notifications |
| `desk/dark.scss` | Dark theme overrides |
| `desk/mobile.scss` | Mobile responsive |

---

## 8. Backend Patterns (API & Services)

### REST API
- **V1:** `/api/method/<method>`, `/api/resource/<doctype>`
- **V2:** `/api/v2/document/<doctype>`, `/api/v2/method/<method>`
- Client-side: `frappe.call()` (callback) / `frappe.xcall()` (promise)
- `@frappe.whitelist()` decorator for method exposure

### Realtime (Socket.io)
- Room-based targeting: `user:{id}`, `doc:{type}/{name}`, `doctype:{type}`, `all`
- Used for: live updates, task progress, notifications, presence
- **Factory OS use:** Live machine status, real-time production counts

### Permissions (3-Layer)
1. **Role-based** — DocType level (read, write, create, delete, submit)
2. **Document-level** — DocShare for sharing specific records
3. **Field-level** — Per-field read/write permissions
- **Factory OS use:** Operators see their work orders, managers see all, QA can approve

### Notifications
- In-app badges per DocType
- NotificationLog with realtime push
- Email notifications per type per user
- **Factory OS use:** Alert when machine down, order ready, inspection needed

### Workflow Engine
- State machine with role-based transitions
- Condition expressions for transition guards
- Webhook/script tasks on state change
- **Factory OS use:** Work order: Draft → Released → In Progress → Complete → Closed

### Background Jobs (Redis Queue)
- Short/default/long queues with configurable timeouts
- Task progress via realtime events
- Bulk operations with async threshold
- **Factory OS use:** Batch imports, report generation, scheduled maintenance

### Boot Data Pattern
- Single `get_bootinfo()` call loads all initialization data
- User, modules, workspaces, sidebar, permissions, settings
- Cached in Redis for performance
- **Factory OS use:** Load factory config, user permissions, module access on login

---

## 9. Priority Components for Factory OS

### Tier 1 — Must Have (Core Shell)
1. **Command Palette** — Ctrl+K search across all entities
2. **Sidebar + Workspaces** — Module-based navigation (Production, Inventory, Quality, Maintenance)
3. **Form Engine** — Metadata-driven CRUD for all entity types
4. **List View + Filters** — Filterable, sortable, paginated lists
5. **Dialog System** — Modals with dynamic form fields
6. **Permission System** — Role + document + field level access
7. **Realtime Infrastructure** — Live updates for machine status, production counts

### Tier 2 — High Value (Productivity)
8. **Kanban View** — Visual work order management
9. **Calendar View** — Maintenance scheduling, shift planning
10. **Gantt View** — Production scheduling
11. **Dashboard Widgets** — Number cards, charts, quick lists for KPIs
12. **Grid/Table System** — BOM lines, routing steps, quality checks
13. **Notification System** — Alerts for downtime, quality issues, completions
14. **Workflow Engine** — State machines for orders, approvals, inspections

### Tier 3 — Nice to Have (Polish)
15. **Timeline/Activity Feed** — Full audit trail
16. **Form Builder** — Admin-configurable custom forms
17. **Print Format Builder** — Labels, travelers, reports
18. **File Uploader** — Drawings, SOPs, photos
19. **Barcode Scanner** — Part/location scanning
20. **Tree View** — BOM hierarchy, location structure
21. **Theme System** — Dark mode, customizable branding
22. **Onboarding Tours** — Guided setup for new users

---

## 10. Key JavaScript Namespaces

```javascript
frappe.app                     // Application instance
frappe.ui.Sidebar              // Sidebar navigation
frappe.ui.toolbar.Toolbar      // Top navbar
frappe.ui.Page                 // Page container
frappe.search.AwesomeBar       // Command palette
frappe.router                  // URL routing
frappe.views.Container         // Page lifecycle
frappe.views.Workspace         // Workspace manager
frappe.breadcrumbs             // Breadcrumb trail
frappe.ui.form.make_control()  // Control factory
frappe.call() / frappe.xcall() // API calls
frappe.realtime                // Socket.io client
frappe.modules                 // Module registry
frappe.workspaces              // Workspace registry
frappe.view_factory            // View type registry
```

---

## 11. NPM Dependencies to Carry Over

```json
{
  "vue": "^3.3.0",
  "pinia": "^2.0.23",
  "socket.io-client": "^4.7.1",
  "quill": "^2.0.3",
  "sortablejs": "^1.15.0",
  "frappe-charts": "^2.0.0",
  "frappe-datatable": "^1.19.2",
  "frappe-gantt": "^1.2.1",
  "fullcalendar": "^6.1.11",
  "leaflet": "^1.9.0",
  "cropperjs": "^1.5.12",
  "highlight.js": "^10.4.1",
  "jsbarcode": "^3.11.0",
  "html5-qrcode": "^2.3.8",
  "bootstrap": "^4.6.2"
}
```
