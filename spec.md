# PHEOC Platform Specification: Integrated Public Health Emergency Operations Center

> **Status**: Draft
> **Version**: 1.0
> **Concept**: Incident-Centric, ICS-Native, Audit-First

---

## 1. Executive Summary & Design Philosophy
The **PHEOC (Public Health Emergency Operations Center)** platform is designed to be a definitive command and control system for public health emergencies. Unlike traditional user-centric systems, PHEOC is **Incident-Centric**.

### Core Principles
1.  **Incident-Centric**: Users do not have static roles. Their authority flows from their assignment to a specific **Incident**. A user can be an *Operations Chief* in one incident and a *Liason Officer* in another.
2.  **ICS-Native Structure**: The system hardcodes the **Incident Command System (ICS)** structure (Command, Planning, Operations, Logistics, Finance, SAT) into its DNA, not just as labels, but as functional logic.
3.  **Audit & Timeline First**: Every critical decision is an event. We track *who* ordered *what*, *when*, and based on *what information*. The audit log is not an afterthought; it is the backbone of accountability.

---

## 2. System Architecture

### Logical Model
The data flow respects the strict hierarchy of the ICS:
`INCIDENT` → `INCIDENT_ROLE` (The pivot point) ← `USER` + `ICS_ROLE`

- **Users** are pools of potential human resources.
- **Roles** are defined standard ICS positions (e.g., Incident Commander, Logistics Section Chief).
- **Incident Roles** bind a User to a Role for the duration of a specific Incident.

### Technology Stack (Recommended)
- **Frontend**: Next.js / React (Server Components), Tailwind CSS, Lucide Icons.
- **Backend**: Node.js (Next.js API Routes) or Go/Python services.
- **Database**: PostgreSQL (Relational integrity is paramount).
- **Realtime**: WebSocket / Redis (for Chat and Live Actions).

---

## 3. Database Schema Specification

### 3.1 Core Entity: Incident
The root of all operations.
- `id` (UUID): Unique identifier.
- `status`: `active`, `closed`, `archived`.
- `severity_level`: Integer indicators for visual urgency.
- `incident_type`: Classifies the event (Outbreak, Flood, Chemical).

### 3.2 Dynamic Data: Roles & Access
- **`incident_role`**: The most critical table. It joins `USER`, `INCIDENT`, and `ICS_ROLE`.
    - Includes `assigned_at`, `released_at`, and `is_active` to track rotation of command.
- **`audit_log`**: Records granular changes (JSON diffs) for full reconstruction of events.

### 3.3 Operations & Logistics
- **`incident_action`**: Kanban-style tasks with priority and status (`planned` → `completed`).
- **`situation_report` (SitRep)**: Structured daily or urgent reports (Risk Assessment, Recommendations).
- **`resource_request`**: Formal workflow for requesting personnel/equipment (`pending` → `approved`).

---

## 4. API Interface Strategy

RESTful design with strict incident-scoping.

### Authentication & Authorization
- **Auth**: JWT based. Token identifies the **User**.
- **Access Control**: Dynamic. Middleware checks `incident_role` for the requested `incident_id`.
    - *Rule*: You only have write access if you have an active role in that specific incident.

### Key Endpoints
- **Command**: `POST /incidents/{id}/close`, `POST /incidents/{id}/actions`
- **Situation**: `GET /incidents/{id}/sitrep`, `POST /incidents/{id}/sitrep`
- **Logistics**: `POST /incidents/{id}/resources/request`
- **Realtime**: `WS /ws/incidents/{id}` (Chat & Live Dashboard updates)

---

## 5. User Interface (UI/UX)

The UI must reduce cognitive load during high-stress situations.

### Global Elements
- **Incident Selector**: Always visible top-left. Context switching is explicit.
- **Role Badge**: Shows "You are acting as [Role Name]" for the current incident.

### Functional Areas (Sidebar)
1.  **Command Center**: Dashboard of timelines, critical alerts, and severity status.
2.  **Situation Awareness (SAT)**: Maps, SitReps, Epidemiology curves.
3.  **Operations**: Kanban board of active actions (`incident_action`).
4.  **Logistics**: Resource requests and inventory status.
5.  **Docs & Chat**: Integrated communication channels kept separate per incident.

---

## 6. Security & Governance requirements
- **Immutable Audit**: `audit_log` must capture `before_data` and `after_data` for every mutation.
- **Data Sovereignty**: Data is logically isolated by Incident ID.
- **UUID Everywhere**: To support potential future federation or data merging between agencies.
