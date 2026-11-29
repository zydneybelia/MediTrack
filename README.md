# MediTrack

AI-assisted fault classification and repair coordination for medical equipment, built on ServiceNow.

Capstone project for CSIT342, use case #4: Intelligent Medical Equipment Repair Coordination.

## The problem

Hospital staff describe equipment faults in inconsistent free text, and technicians have to dig through scattered maintenance records to decide what to do. MediTrack gives fault reports a consistent structure, routes them to the right technician group, and (planned) uses AI to classify faults and summarize service history. Technicians still make all repair and safety decisions.

## Features

| Feature | Status |
|---|---|
| Equipment records (type, location, status, serial number) | Done |
| Fault reports linked to equipment, with category and priority | Done |
| Service history of past repairs per equipment | Done |
| Role-based access (admin, user, Technician) | Done |
| Automatic routing of fault reports to technician groups by category | Done |
| AI classification of free-text fault descriptions | Planned |
| AI summary of an equipment's service history | Planned |
| Notifications and dashboard | Planned |

## Data model

- **Equipment** (`x_2320799_meditr_0_equipment`): Asset ID, Name, Type, Location, Status, Serial Number.
- **Fault Report** (extends Task): Equipment (reference), Category, AI summary, plus inherited Task fields such as Short description, Description, Priority, State and Assignment group.
- **Service History**: Equipment (reference), Fault Report (reference, optional), Repair Date, Technician, Work Performed, Outcome.

## Roles and groups

- **Roles:** `admin`, `user` (staff who report faults), `Technician`.
- **Groups:** Biomedical Engineering (electrical and mechanical faults), Clinical Systems and Calibration (software and calibration faults).

## Routing flow

The **Route Fault Report** flow (Flow Designer) runs when a Fault Report is created or updated with a Category and no Assignment group:

| Category | Assigned to |
|---|---|
| Electrical, Mechanical | Biomedical Engineering |
| Software, Calibration | Clinical Systems and Calibration |

Reports with no category are skipped, and are routed once the category is filled in (by a person now, by the AI step later).

## Sample data

The demo uses made-up records only: 8 equipment items (ventilators, infusion pumps, an X-ray machine, an ECG monitor, a defibrillator), 7 fault reports and 6 past repairs. Records are stored in the ServiceNow instance and are not included in this repository.

## Tech stack

- ServiceNow Personal Developer Instance (Brazil release)
- ServiceNow Studio (scoped application `x_2320799_meditr_0`)
- Flow Designer for routing
- GitHub source control through Studio
- [AI integration: to be decided]

## Repository layout

The folder named after the application's sys_id contains the exported ServiceNow application files (tables, forms, lists, roles and the flow). `sn_source_control.properties` is created by Studio's source control link.

## Setup

1. Request a Personal Developer Instance at developer.servicenow.com.
2. In ServiceNow Studio, choose **Import App** and import this repository (use `main`).
3. Re-create the sample data, or import it from the files provided by the team, if any.

## Members

- Belia, Jhon Zydney
- Gaane, Earl Izaac
- De Los Santos, Paul
  

Course: CSIT342, Cebu Institute of Technology - University, First Semester SY 2026-2027
