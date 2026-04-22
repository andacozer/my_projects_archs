# Architecture Design Document

This document describes the technical architecture, technology stack, component boundaries, and database structure of the repository. It intentionally avoids explaining the business purpose or operational goal of the application; the focus is strictly on system design.

## 1. Scope

The repository follows a monolithic web application structure with a single-page frontend, a REST API backend, and a relational database layer. The system can be described in three main layers:

- Presentation layer: React-based frontend
- Application layer: FastAPI-based backend
- Data layer: SQLite or PostgreSQL

## 2. Technology Stack

### Frontend

- React
- Vite
- Chart.js
- react-chartjs-2
- Nginx
- Vitest
- Testing Library

### Backend

- Python 3.12
- FastAPI
- Uvicorn
- SQLAlchemy 2.x
- Pydantic 2.x
- pandas
- openpyxl
- python-multipart

### Database and Infrastructure

- SQLite
- PostgreSQL 16
- Docker
- Docker Compose
- Nginx reverse proxy

## 3. High-Level Architecture

```mermaid
flowchart LR
    U[Browser User]
    F[React SPA<br/>Vite build + Nginx]
    B[FastAPI Application<br/>app.main]
    E[Calculation Engine<br/>app.payroll]
    D[(SQLite / PostgreSQL)]

    U --> F
    F -->|REST / JSON| B
    B --> E
    B -->|ORM / SQL| D
```

### Architectural characteristics

- The system uses a single backend service instead of a microservice split.
- The frontend is implemented largely inside a single main React tree.
- HTTP endpoints, validation, business rules, and data access are all hosted in one backend application.
- Calculation logic is partially separated into `app.payroll`, which is the clearest domain-focused module in the codebase.

## 4. Code Organization

### Backend structure

- `backend/app/main.py`: FastAPI application, endpoint definitions, orchestration flows, schema setup, and startup migration-like logic
- `backend/app/models.py`: SQLAlchemy ORM models
- `backend/app/schemas.py`: Pydantic request/response models
- `backend/app/payroll.py`: parameterized calculation engine
- `backend/app/database.py`: engine, session, and default database resolution logic
- `backend/tests/`: API and calculation behavior tests

### Frontend structure

- `frontend/src/main.jsx`: main application, UI flows, forms, and chart usage
- `frontend/src/api.js`: REST client for backend communication
- `frontend/src/styles.css`: styling layer
- `frontend/src/main.test.jsx`: UI behavior tests

## 5. Layers and Responsibilities

### 5.1 Frontend layer

The frontend is built as a single-page application and served statically through Nginx.

Main responsibilities:

- Listing screens, forms, and detail views
- Dashboard metric rendering
- Chart generation
- Triggering CSV import/export flows
- Period-based data entry workflows
- Print/PDF-oriented payslip rendering

Notes:

- The API base URL is auto-resolved if no environment variable is provided.
- In local development, the backend is called directly at `http://127.0.0.1:8000`.
- In deployed mode, the frontend sends `/api` traffic through reverse proxy routing.

### 5.2 Backend layer

The backend contains both the HTTP endpoint layer and the application logic in a single service.

Main responsibilities:

- CRUD operations
- Payroll calculation orchestration
- Period-specific profile management
- Dashboard summary generation
- CSV import/export
- File upload handling
- Validation and rule enforcement
- Startup table creation and default parameter seeding

### 5.3 Data layer

Data access is implemented with SQLAlchemy ORM.

- Default development mode: SQLite
- Containerized mode: PostgreSQL
- Most relationships are centered around `Employee`
- Most child records use `ondelete="CASCADE"`

## 6. Runtime and Deployment Topology

### 6.1 Docker Compose topology

```mermaid
flowchart LR
    Browser[Browser]
    FE[frontend container<br/>Nginx + static assets]
    BE[backend container<br/>Uvicorn + FastAPI]
    DB[(PostgreSQL 16)]

    Browser --> FE
    FE -->|/api| BE
    BE --> DB
```

Services:

- `db`: PostgreSQL 16 Alpine
- `backend`: Python-based API container
- `frontend`: multi-stage build output served by Nginx

### 6.2 Local runtime behavior

If `DATABASE_URL` is not defined, the backend creates a SQLite database under a temporary directory. This is designed to avoid Windows/OneDrive disk I/O issues and provides a safer local default than relying on a workspace-backed database file.

## 7. API and Data Flows

### 7.1 Main API areas

- `GET /health`
- `GET/POST/PATCH/DELETE /employees`
- `POST /employees/{id}/raise`
- `GET/POST /payrolls`
- `GET /payroll/preview`
- `GET /payroll-rules/{year}`
- `GET/PUT /employees/{id}/payroll-profile`
- `GET /employees/{id}/payroll-profile-template`
- `POST /employees/{id}/payroll-profile-import`
- `GET/POST /leaves`
- `GET /employees/{id}/leave-balance`
- `GET/POST /bonuses`
- `GET/POST /advances`
- `GET/POST /expenses`
- `GET /dashboard`
- `POST /employees/import`
- `GET /employees/export`

### 7.2 Typical processing flow

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as FastAPI
    participant ENG as Payroll Engine
    participant DB as Database

    UI->>API: Create payroll request
    API->>DB: Read employee, profile, and period-related records
    API->>DB: Read rule tables
    API->>ENG: Send calculation parameters
    ENG-->>API: Return calculated result
    API->>DB: Persist payroll snapshot
    API-->>UI: JSON response
```

### 7.3 Architectural observations

- Payroll creation reads previous period tax base and produces a new snapshot record.
- Multiple revisions are supported for the same employee and period.
- The dashboard uses preview-based fallback calculations when no persisted payroll exists.
- Some rules are enforced at both schema-validation and business-rule levels.

## 8. Database Design

The system uses an `Employee`-centered relational model. Period data, approvals, calculated snapshots, and parameter tables are separated into distinct entities.

### 8.1 Main ER diagram

```mermaid
erDiagram
    EMPLOYEES ||--o{ PAYROLLS : has
    EMPLOYEES ||--o{ LEAVES : has
    EMPLOYEES ||--o{ BONUSES : has
    EMPLOYEES ||--o{ ADVANCES : has
    EMPLOYEES ||--o{ EXPENSES : has
    EMPLOYEES ||--o{ PAYROLL_PROFILES : has

    EMPLOYEES {
        int id PK
        string name
        string national_id
        string position
        date birth_date
        float salary
        string salary_type
        date hire_date
    }

    PAYROLLS {
        int id PK
        int employee_id FK
        int period_year
        int period_month
        int revision_no
        float gross_salary
        float overtime_hours
        float overtime_rate
        float overtime_pay
        float social_aid
        float meal_allowance
        float fringe_benefits
        float missing_days
        float missing_day_deduction
        float bes_deduction
        float incentive_discount
        float bonus_total
        float advance_deduction
        float expense_reimbursement
        float final_payment
        float net_salary
        float tax
        float sgk
        float unemployment
        float stamp_tax
        float income_tax_base
        float cumulative_tax_base
        float employer_sgk
        float employer_unemployment
        float total_employer_cost
    }

    LEAVES {
        int id PK
        int employee_id FK
        string leave_type
        date start_date
        date end_date
        float days
        string status
        bool paid
        bool requires_document
        string document_ref
        string notes
        string approved_by
        date approved_at
    }

    BONUSES {
        int id PK
        int employee_id FK
        string bonus_type
        float amount
        string description
        int payroll_period_year
        int payroll_period_month
        bool taxable
        string status
        string approved_by
        date approved_at
    }

    ADVANCES {
        int id PK
        int employee_id FK
        date request_date
        float amount
        int installment_count
        int deduction_start_year
        int deduction_start_month
        string status
        string notes
        string approved_by
        date approved_at
    }

    EXPENSES {
        int id PK
        int employee_id FK
        string category
        float amount
        date expense_date
        string description
        string document_number
        bool tax_deductible
        string status
        string approved_by
        date approved_at
    }

    PAYROLL_PROFILES {
        int id PK
        int employee_id FK
        int period_year
        int period_month
        float overtime_hours
        float overtime_rate
        float social_aid
        float meal_allowance
        float fringe_benefits
        float missing_days
        float bes_deduction
        float incentive_discount
    }
```

### 8.2 Parameter tables

```mermaid
erDiagram
    TAX_BRACKETS {
        int id PK
        int year
        int bracket_order
        float upper_limit
        float rate
    }

    SGK_LIMITS {
        int id PK
        int year
        float min_base
        float max_base
        float employee_rate
        float unemployment_employee_rate
        float employer_rate
        float unemployment_employer_rate
    }

    MINIMUM_WAGE {
        int id PK
        int year
        float monthly_gross
        float stamp_tax_rate
    }
```

### 8.3 Data modeling approach

- `payrolls` behaves as a calculated snapshot table.
- `payroll_profiles` stores period-specific input details ahead of or alongside payroll generation.
- `tax_brackets`, `sgk_limits`, and `minimum_wage` store parameterized rule data.
- Leave, advance, expense, and bonus records influence derived payroll fields.
- `revision_no` provides versioning for the same employee and period.

## 9. Calculation Engine Design

`backend/app/payroll.py` acts as an internal calculation engine module.

Main characteristics:

- Supports both gross and net salary scenarios
- Uses parameterized tax brackets
- Applies SGK minimum and maximum base limits
- Calculates employer cost separately
- Uses an iterative approach for net-to-gross conversion
- Supports additional factors such as incentive discounts and BES deductions

This module is more testable than the endpoint layer and is the closest part of the codebase to a dedicated domain engine.

## 10. Schema Management and Startup Strategy

The project does not use a formal migration tool. Instead, on startup it:

- runs `Base.metadata.create_all(...)`
- inspects existing tables and columns
- executes `ALTER TABLE` statements for missing columns
- seeds default rule data into parameter tables

This is practical for rapid early-stage iteration, but a managed migration workflow such as Alembic would be more suitable for long-term evolution.

## 11. Test Architecture

### Backend tests

- `pytest`
- API endpoint behavior tests
- Payroll calculation scenarios
- CSV import/export tests
- period/revision and leave-rule scenarios

### Frontend tests

- `vitest`
- `@testing-library/react`
- UI interaction tests with mocked API layer
- chart components isolated with stubs

## 12. Strengths and Technical Risks

### Strengths

- Simple and understandable monolithic structure
- Parameterized payroll rule tables
- Snapshot strategy preserves historical period records
- Clear separation between frontend, backend, and database layers
- CSV-based data exchange is supported

### Technical risks

- `main.py` concentrates endpoints, validation, and orchestration logic
- The frontend is growing around a large single file with limited component decomposition
- Schema migration logic is embedded into application startup
- Authentication, authorization, and audit capabilities are not visible in the current structure
- Some business rules are partially duplicated between frontend and backend

## 13. Summary

The current system is a container-deployable monolithic web application with a clear frontend-backend-database separation, a relational data model, and a REST-based interaction style. The main technical axes of the system are:

- React SPA presentation layer
- FastAPI application and orchestration layer
- SQLAlchemy ORM data access
- Parameterized calculation engine
- Relational persistence with SQLite/PostgreSQL

This document provides the technical map of the system while intentionally excluding product-purpose narrative.
