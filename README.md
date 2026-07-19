# Security Governance, Risk and Compliance (GRC) Platform

## Overview

This project was developed for the **Segurança e Controlo de Sistemas Informáticos** course.

The objective of the project is to implement a Governance, Risk and Compliance (GRC) platform capable of monitoring security events, performing risk assessments, evaluating compliance with security policies, managing digital evidence and presenting executive dashboards and reports.

The solution applies the principles of the **CIA Triad (Confidentiality, Integrity and Availability)** together with concepts from **ISO/IEC 27001**, allowing security events to be classified according to their impact and supporting risk-based decision making.

---

## Main Features

- Security event management
- Incident creation and tracking
- Risk assessment engine
- Compliance evaluation engine
- Evidence management
- Audit logging
- Executive dashboard
- Interactive charts (Chart.js)
- CIA impact analysis
- Executive PDF report generation
- Business case simulator
- Tkinter GUI for creating security events

---

## Project Structure

```
project/
│
├── app.py
├── config.py
├── database.db
├── database.py
├── models.py
├── requirements.txt
│
├── gui/
│   ├── asset_manager.py
│   ├── event_creator.py
│   ├── manager_launcher.py
│   ├── policy_manager.py
│   └── user_manager.py
│
├── routes/
│   ├── asset_routes.py
│   ├── audit_routes.py
│   ├── compliance_routes.py
│   ├── control_routes.py
│   ├── dashboard_routes.py
│   ├── event_routes.py
│   ├── evidence_routes.py
│   ├── incident_routes.py
│   ├── policy_routes.py
│   ├── report_routes.py
│   ├── risk_routes.py
│   └── user_routes.py
│
├── scripts/
│   ├── generate_demo_data.py
│   ├── run_business_case.py
│   ├── seed_controls.py
│   └── seed_policies.py
│
├── services/
│   ├── audit_engine.py
│   ├── audit_service.py
│   ├── compliance_engine.py
│   ├── detection_engine.py
│   ├── evidence_engine.py
│   ├── policy_engine.py
│   ├── report_engine.py
│   ├── report_pdf_engine.py
│   └── risk_engine.py
│
├── static/
│   ├── css/
│   │   ├── dashboard.css
│   │   └── database.db
│   │
│   └── js/
│       ├── dashboard.js
│       └── report.js
│
└── templates/
    ├── dashboard.html
    └── report.html
```

---

## Technologies

- Python 3.11+
- Flask
- SQLAlchemy
- SQLite
- ReportLab
- Chart.js
- Bootstrap 5
- Tkinter

---

## Installation

Clone the repository

```bash
git clone https://github.com/DavidCarvalhido/ipvc-secdsi-trabalho.git
```

Enter the project directory

```bash
cd secdsi-itdras
```

Create a virtual environment

### Windows

```bash
python -m venv venv
.venv\Scripts\activate
```

### Linux/macOS

```bash
python3 -m venv venv
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

Start the Flask application

```bash
python app.py
```

Open the browser

```
http://127.0.0.1:5000/
```

---

## Business Case Simulation

Security scenarios can be generated using:

```bash
python run_business_case.py
```

Example scenarios include:

- USB Restricted
- Multiple Login Attempts
- Out-of-Hours Access
- Data Leak
- Malware Detection

Each scenario automatically creates:

- Security Event
- Risk Assessment
- Compliance Result
- Evidence
- Audit Log
- Incident (when applicable)

---

## Executive Dashboard

The dashboard provides:

- Executive KPIs
- Incident statistics
- Risk distribution
- Compliance overview
- Incident timeline
- Top affected assets
- Mean Time to Resolution (MTTR)
- CIA Radar Chart
- CIA analysis table per security event

---

## Executive Report

The generated report includes:

- Executive KPIs
- Incident summary
- Compliance analysis
- Risk assessment
- CIA analysis
- Executive conclusions

---

## Security Frameworks Applied

### CIA Triad

The project evaluates each security event according to:

- Confidentiality
- Integrity
- Availability

These values are used during the risk assessment process and are presented in both the dashboard and executive reports.

### ISO/IEC 27001

The implementation follows several principles of ISO/IEC 27001, including:

- Risk assessment
- Incident management
- Asset identification
- Audit logging
- Evidence management
- Compliance monitoring
- Continuous improvement

### Governance, Risk and Compliance (GRC)

The platform integrates the three fundamental GRC domains:

**Governance**

- Security policies
- Executive reporting
- Audit trail

**Risk**

- Risk scoring
- Risk classification
- Impact analysis

**Compliance**

- Policy verification
- Compliance monitoring
- Violation identification

---

## Author

Academic project developed for the **Segurança e Controlo de Sistemas Informáticos** course from [**Instituto Politécnico de Viana do Castelo - Escola Superior de Tecnologia e Gestão**](https://www.ipvc.pt/ipvc/escolas-ipvc/escola-superior-de-tecnologia-e-gestao/).

Author: **David Carvalhido**

Academic Year: **2025/2026**