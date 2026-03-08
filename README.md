# Chunil MES Platform

Centralized MES platform for production control, quality, traceability, and real-time manufacturing visibility.

---

## Overview

This repository documents the development and evolution of the MES platform built for Chunil’s manufacturing operations.

The project started with the need to replace manual records, disconnected spreadsheets, and limited shopfloor visibility with a more structured and scalable digital system. Since then, the initiative has expanded into a broader platform designed to support production control, quality processes, traceability, reporting, and real-time operational monitoring.

This repository is focused on showing the progress, scope, and results of the project across different manufacturing areas.

---

## Project Purpose

The MES platform was created to support the digital transformation of manufacturing operations by centralizing information, improving process visibility, reducing manual capture, and creating a stronger operational foundation for decision-making.

The main purpose is to integrate the plant’s key operational areas into a single digital ecosystem that can grow over time.

---

## Areas Covered

The project includes work related to the following areas:

- Injection
- Assembly
- EPC
- Quality
- Tooling
- Quarantine
- Real-time monitoring
- Reporting and analytics
- Production planning integration

---

## What Has Been Developed

### Injection

Injection was one of the first and most important areas in the project.

Main work completed:
- Development of structured production capture logic
- Design of intelligent production forms
- Integration of machines, molds, part numbers, and operators into the reporting flow
- Shift-based production registration
- Planned vs actual operational logic
- Downtime registration and justification workflows
- Development of structured database models for injection operations
- Integration of production records into relational architecture
- Preparation for real-time operational visibility

### Assembly

The platform was later extended to assembly operations.

Main work completed:
- Development of assembly production reporting structure
- Integration of operational forms for shift capture
- Registration of production records with key operational fields
- Work on downtime and no-production logic
- Foundations for performance analysis and operational visibility
- Integration with production planning concepts

### EPC

EPC was incorporated as part of the production scope.

Main work completed:
- Inclusion of EPC within the production vision of the MES platform
- Structuring of EPC as part of the broader manufacturing flow
- Foundation for future operational traceability and control

### Quality

Quality processes became an important extension of the system.

Main work completed:
- Development of release-report workflows
- Validation processes for pending reports
- Defect-related structures
- Quality reporting logic
- Email-based notification flows
- Support for floor audit processes
- Integration between operational records and quality review

### Tooling

Tooling has been considered as a key part of production traceability.

Main work completed:
- Structuring of mold-related master data
- Relationship logic between part numbers and molds
- Use of tooling data in production and quality workflows
- Support for operational traceability

### Quarantine

Quarantine management has been included as part of the broader operational control vision.

Main work completed:
- Definition of quarantine as a controlled process within the system scope
- Inclusion of material follow-up and release control as part of the digital manufacturing roadmap

### Real-Time Monitoring

One of the strongest parts of the project has been the work around real-time machine visibility.

Main work completed:
- Development of machine data ingestion concepts
- Integration planning and implementation for industrial machine communication
- Real-time status monitoring architecture
- Event-based production data collection
- Machine-cycle and operational state logic
- Real-time visibility foundations for injection equipment
- Progress toward automated identification of part numbers and molds from machine data

---

## Technologies Used

The project has been supported by a combination of software, database, automation, and industrial connectivity technologies.

### Software and Application Development
- React
- Vite
- Node.js
- Express.js
- CSS

### Database and Data Modeling
- PostgreSQL
- SQL
- PL/pgSQL
- Relational database design

### Automation and Data Processing
- Python
- ETL processes
- Automated reporting
- Email notifications

### Industrial Connectivity
- Modbus TCP
- EUROMAP63
- NC-10 communication

### Reporting and Analytics
- Power BI
- Operational dashboards
- Shift reports
- OEE-oriented analysis
- Downtime reporting

---

## Project Evolution

The project began as a focused effort to improve production registration and visibility in injection. Over time, it evolved into a broader MES initiative that now covers multiple manufacturing domains and combines operational workflows, structured databases, reporting, and industrial connectivity.

Its evolution can be understood in stages:

- Initial digitalization of production records
- Structuring of manufacturing data in relational models
- Development of production capture interfaces
- Integration with backend services and databases
- Expansion into quality workflows
- Growth toward real-time machine monitoring
- Consolidation into a broader MES platform vision

---

## Current Status

At the current stage, the project already represents a significant digital manufacturing initiative, with foundations and developments across production, quality, traceability, reporting, and real-time monitoring.

The repository is intended to show the scope of that work, the progress achieved so far, and the direction of the MES platform as it continues to evolve.

---

## Objective of This Repository

This repository is intended to document and present the MES project in a clear and structured way, showing:

- The business areas involved
- The operational problems addressed
- The progress made so far
- The system vision
- The technologies used
- The evolution of the project over time

---

## Status

Active project.
