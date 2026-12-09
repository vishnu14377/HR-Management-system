# racedog_hr: Recruiting Coordination on Frappe HRMS

A custom [Frappe](https://frappeframework.com) app for IT staffing and consulting firms. It gives recruiters, managers, HR and consultants one shared system for the consultant bench, open client requirements, submissions, interviews and monthly timesheets, and only managers can see bill rates, pay rates and margin.

[![CI](https://github.com/vishnu14377/HR-Management-system/actions/workflows/ci.yml/badge.svg)](https://github.com/vishnu14377/HR-Management-system/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Frappe](https://img.shields.io/badge/Frappe-v15-0089FF)
![Frappe HRMS](https://img.shields.io/badge/Frappe%20HRMS-v15-0089FF)
![MariaDB](https://img.shields.io/badge/database-MariaDB-003545?logo=mariadb&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Overview

In a bench-sales staffing firm, recruiters keep asking managers the same two things: which consultants are available, and which client positions are open. `racedog_hr` makes both shared, live, filterable records. The app installs next to Frappe HRMS (`required_apps = ["frappe/hrms"]`), which itself requires ERPNext, and it does not modify HRMS core. It adds bench fields to the standard HRMS `Employee` master as Custom Fields, adds DocTypes for requirements, submissions, interviews, billing and timesheets, and adds three Desk pages: a recruiter Bench Board, a per-candidate interview history, and a self-service portal for consultants. Commercial data (bill rate, pay rate, margin) is stored in a separate DocType that only manager roles can access. Every API read uses an explicit field allowlist, and unit tests check that those allowlists never include rate fields.

## Key features

- **Bench Board** (`/app/bench-board`): three columns showing consultants, open requirements and the caller's own active submissions. You can filter by free-text search, skill, work authorization, deployment status (Working, Rolling-Off, On Bench, Marketing) and hotlist (Red, Orange, Green). Results are sorted Red first. Dragging a consultant card onto a requirement, or using the **Market** button, creates a `Submission`.
- **Double-submission guard and RTR check**: `Submission.validate` blocks a second active submission for the same consultant and requirement. It also shows a non-blocking right-to-represent warning when the consultant is already active with the same client on another requirement.
- **Submission lifecycle**: stages run from Submitted to Under Review, Interview Scheduled, Interview Done, Offer, and then Placed, Rejected or Withdrawn. When a submission reaches Interview Scheduled, the submitter gets a follow-up ToDo. When it reaches Placed, its `Client Requirement` is set to Filled and `Filled Via` records whether the hire came from the internal bench or was an external candidate.
- **External candidates**: a submission can carry an external (middle-vendor) candidate inline (name, email, phone, work authorization, employer) instead of linking a bench `Employee`.
- **Candidate Pipeline** (`/app/candidate-pipeline`): a recruiter and manager view of one consultant's submissions, with interview rounds (mode, interviewer, outcome, weak areas, client feedback). Rounds are added through `add_interview`, which numbers them automatically.
- **Consultant self-service portal** (`/app/consultant-home`): consultants see their status, work authorization and recruiter contact, and can track their own submissions. They can update availability, work authorization, phone, personal email and a note to their recruiter, and upload documents (PDF, DOC, DOCX, PNG, JPG, up to 10 MB, stored as private files). The client name is hidden while a submission is Submitted or Under Review, and interview feedback is never returned to the consultant.
- **One-click portal login**: on the Employee form, **Create Portal Login** (manager roles only) creates or links a `User` with the `Employee` role and returns a temporary password.
- **Monthly timesheets**: a consultant uploads one signed PDF per month, and a re-upload replaces the file on the same record. HR approves the timesheet or rejects it with a reason, and the consultant gets an in-app alert either way. An approved month cannot be re-uploaded or re-reviewed. The **Timesheet Compliance** report lists who has submitted for a given month, and who is missing, for each client.
- **Manager-only billing**: `Consultant Billing` stores bill rate and pay rate and computes `margin = bill_rate - pay_rate` on save. Only System Manager and Recruiting Manager (full access) and Account Manager (read) have permissions on it.
- **Row-level scoping for consultants**: `permission_query_conditions` and `has_permission` hooks limit a consultant (a user with only the `Employee` role) to their own `Employee` record and their own `File` records.
- **Scheduled alerts** (in-app Notification Log):
  - work-authorization expiry at 90, 60, 30, 14, 7 and 1 days
  - a consultant's availability date arriving
  - timesheet reminders on the 3rd, 6th and 9th of the month
- **Reports and dashboard**: Bench Health, Submission Funnel and Timesheet Compliance query reports, and a `Bench & Requirements` workspace with three number cards and three system notifications.
- **Self-healing setup**: `after_install` (on install) and `after_migrate` (on every `bench migrate`) both run the same idempotent setup. It re-applies role permissions and database indexes, loads report SQL, migrates legacy status values and rate columns, and hides ERPNext/HRMS workspaces that a recruiting team does not use.

## Architecture

```mermaid
flowchart LR
    subgraph Users["Browser: Frappe Desk"]
        REC["Recruiter / Bench Sales<br/>Bench Board, Candidate Pipeline"]
        MGR["Recruiting / Account Manager<br/>Desk forms, reports, billing"]
        HRU["HR Manager<br/>timesheet review"]
        CON["Consultant<br/>My Home portal"]
    end

    subgraph Site["Frappe v15 site"]
        API["racedog_hr.api<br/>whitelisted methods"]
        DT["DocType controllers<br/>Submission, Client Requirement,<br/>Consultant Timesheet, Consultant Billing"]
        HRMS["HRMS Employee master<br/>plus racedog custom fields"]
        HOOKS["employee_hooks.py and permissions.py<br/>status rules, row-level scoping"]
        SETUP["setup.py<br/>after_install and after_migrate"]
    end

    SCHED["Scheduler and RQ workers<br/>tasks.py daily jobs"]
    DB[("MariaDB")]
    FILES[("Private files<br/>documents, signed PDFs")]
    REDIS[("Redis<br/>cache and job queue")]

    REC --> API
    CON --> API
    HRU --> API
    MGR --> API
    MGR --> DT
    API --> DT
    API --> HRMS
    API --> FILES
    HRMS --> HOOKS
    DT --> DB
    HRMS --> DB
    SETUP --> DB
    SCHED -->|"job queue"| REDIS
    SCHED -->|"Notification Log"| DB
```

| Component | Responsibility | Key files |
|---|---|---|
| App hooks | Fixtures, scheduler events, document events, permission hooks, boot hook, form and list scripts, theme CSS | `racedog_hr/hooks.py` |
| Whitelisted API | JSON endpoints for the three Desk pages and form buttons, with role gates, field allowlists and input validation | `racedog_hr/api.py` |
| DocTypes | Requirements, submissions, interview rounds, billing, timesheets, documents and masters (client, vendor, skill, work authorization) | `racedog_hr/racedog_hr/doctype/` |
| Desk pages | Bench Board, Candidate Pipeline, My Home (consultant portal) | `racedog_hr/racedog_hr/page/` |
| Employee extensions | Bench Custom Fields, status and hotlist rules, linking an Employee to its User | `racedog_hr/fixtures/custom_field.json`, `racedog_hr/employee_hooks.py` |
| Access control | Row-level scoping of Employee and File records for consultants, roles, permission grants | `racedog_hr/permissions.py`, `racedog_hr/patches/v0_0_1/setup_roles_and_permissions.py` |
| Scheduled jobs | Work-auth expiry, availability and timesheet reminder alerts | `racedog_hr/tasks.py` |
| Install and migrate setup | Idempotent permissions, indexes, report SQL loading, legacy data migration, workspace cleanup | `racedog_hr/setup.py`, `racedog_hr/patches/v0_0_1/add_indexes.py` |
| Reports | Bench Health, Submission Funnel, Timesheet Compliance (SQL query reports) | `racedog_hr/racedog_hr/report/` |
| Demo data | Seed, verify and reset a demo dataset | `racedog_hr/demo.py` |

### Data model

| DocType | Kind | Purpose |
|---|---|---|
| `Employee` (HRMS) | Standard, extended | Consultant master. Custom fields: `deployment_status`, `hotlist`, `current_client`, `availability_date`, `bench_start_date`, `marketing_owner`, `primary_skill`, `consultant_skills`, `visa_status`, `visa_expiry`, `consultant_note`, `documents` |
| `Client Requirement` | Document | Open client position: client, skills, location, work mode, accepted work authorizations, vendor chain, and permlevel-1 rate fields. Soft-closed via status (`closed_on`, `closed_reason`, `filled_via`) |
| `Submission` | Document | Bench consultant or external candidate submitted to a requirement, with status, feedback and interview rounds |
| `Submission Interview` | Child table | Interview round: number, date, mode, interviewer, outcome, weak areas, client feedback |
| `Consultant Billing` | Document | Bill rate, pay rate and computed margin per consultant. Manager roles only |
| `Consultant Timesheet` | Document | One signed PDF per consultant per month (`TS-{consultant}-{period_month}`), with review status. No monetary fields |
| `Consultant Document` | Child table | Typed document (resume, visa, EAD/I-797, passport, and others) attached to an Employee |
| `Client`, `Vendor`, `Skill`, `Work Authorization` | Masters | Reference data |
| `Requirement Vendor Chain`, `RaceDog Skill Item`, `RaceDog Work Auth Item` | Child tables | Vendor tiers on a requirement, multi-select skills and work authorizations |

## Request and data flow

The main recruiter workflow: market a bench consultant to a requirement, then move the submission through to placement.

```mermaid
sequenceDiagram
    autonumber
    actor R as Recruiter
    participant BB as Bench Board page
    participant API as racedog_hr.api
    participant SUB as Submission controller
    participant DB as MariaDB
    actor C as Consultant

    R->>BB: Drag consultant card onto a requirement
    BB->>API: create_submission(consultant, requirement)
    API->>API: Check caller holds a recruiting role
    API->>SUB: Insert Submission with status Submitted
    SUB->>DB: Look for an active submission with same consultant and requirement
    alt Duplicate found
        SUB-->>BB: Duplicate Submission error
    else No duplicate
        SUB->>DB: Look for an active submission with the same client
        SUB-->>BB: Right-to-represent warning if one exists, non-blocking
        SUB->>DB: Save Submission and add in-app alert for the consultant
        API-->>BB: New submission name
    end
    R->>BB: Set stage to Interview Scheduled in My Pipeline
    BB->>API: update_submission_status(submission, status, feedback)
    API->>SUB: Save through the controller
    SUB->>DB: Follow-up ToDo for the submitter and alert for the consultant
    R->>BB: Set stage to Placed
    BB->>API: update_submission_status(submission, Placed)
    SUB->>DB: Set Client Requirement to Filled and record Filled Via
    C->>API: get_my_submissions()
    API-->>C: Status and interview dates and outcomes only, no feedback
```

Monthly timesheet review:

```mermaid
flowchart LR
    U["Consultant uploads signed PDF<br/>upload_my_timesheet"] --> S["Submitted"]
    S -->|"approve_timesheet"| A["Approved<br/>locked"]
    S -->|"reject_timesheet with reason"| X["Rejected"]
    X -->|"re-upload replaces the file on the same record"| S
    A -.->|"in-app alert"| N["Consultant notified"]
    X -.->|"in-app alert with reason"| N
```

## Tech stack

| Layer | Technology |
|---|---|
| Application framework | Frappe Framework v15 |
| Base HR app | Frappe HRMS v15 (`Employee` master, `HR Manager` / `Employee` roles) |
| Backend | Python 3.10+: DocType controllers, whitelisted API, scheduled jobs |
| Frontend | Frappe Desk pages and form/list scripts in JavaScript (jQuery), custom CSS theme bundle |
| Data | MariaDB (query reports use MariaDB SQL such as `field()` and `datediff()`), Redis for cache and job queue |
| Configuration as code | Frappe fixtures (Custom Field, Role, Notification, Workspace, Number Card) |
| Packaging | `pyproject.toml` with `flit_core`; Frappe/HRMS versions declared under `[tool.bench.frappe-dependencies]` |
| Deployment | `frappe_docker` custom image, Docker Compose. Oracle VM script uses the Traefik HTTPS override with Let's Encrypt |
| CI | GitHub Actions: byte-compile and unit tests |

## Project structure

```text
HR-Management-system/
├── racedog_hr/                     # Frappe app package
│   ├── hooks.py                    # fixtures, scheduler, doc_events, permission + boot hooks, assets
│   ├── api.py                      # whitelisted JSON API used by the Desk pages and form buttons
│   ├── permissions.py              # row-level scoping of Employee/File for consultants
│   ├── employee_hooks.py           # status -> hotlist/client rules, auto-link Employee to User
│   ├── tasks.py                    # daily jobs: work-auth expiry, availability, timesheet reminders
│   ├── setup.py                    # idempotent after_install / after_migrate setup
│   ├── boot.py                     # lands consultants on their portal after login
│   ├── demo.py                     # demo dataset: seed(), verify(), reset()
│   ├── fixtures/                   # custom fields, roles, notifications, number cards, workspace
│   ├── patches/v0_0_1/             # permission grants and DB indexes (invoked from setup.py)
│   ├── public/                     # Employee / timesheet form scripts, Employee list colors, theme CSS
│   ├── tests/                      # unit tests for the API field allowlists
│   └── racedog_hr/                 # the "Racedog HR" module
│       ├── doctype/                # 13 DocTypes (see Data model)
│       ├── page/                   # bench_board, candidate_pipeline, consultant_home
│       └── report/                 # bench_health, submission_funnel, timesheet_compliance (.sql)
├── deploy/
│   ├── local/                      # Dockerfile + compose stack for a local v15 bench
│   ├── oracle/                     # single-VM deploy script and nightly backup script
│   └── DEPLOY-ORACLE.md            # runbook for the Oracle Cloud deploy script
├── .github/workflows/ci.yml        # CI: compileall + unit tests
├── INSTALL.md                      # bench, Docker and VPS install, post-install setup, verification
├── RUNNING.md                      # demo walkthrough: logins, features, demo data refresh
├── SECURITY.md                     # role model and access controls
└── pyproject.toml                  # package metadata, Frappe/HRMS version constraints, ruff settings
```

## Getting started

### Prerequisites

- A Frappe **v15** bench with **ERPNext v15** and **HRMS v15** installed. `pyproject.toml` declares `frappe >=15,<16` and `hrms >=15,<16`; HRMS requires ERPNext, and both deploy paths and the demo seeder assume it.
- Python 3.10+, Node 18+, MariaDB 10.6+, Redis (see [INSTALL.md](INSTALL.md)).

### Install on an existing bench

```bash
cd frappe-bench
bench get-app --branch main https://github.com/vishnu14377/HR-Management-system.git
bench --site <your-site> install-app racedog_hr
bench --site <your-site> migrate
```

`install-app` and `migrate` trigger `racedog_hr.setup.after_install` / `after_migrate`. These apply role permissions, indexes, report SQL and workspace settings. After installing, assign the recruiting roles to users and seed the master data, as described in [INSTALL.md](INSTALL.md#post-install-setup).

### Run the full stack locally with Docker

[`deploy/local/`](deploy/local/README.md) builds a `frappe_docker` image with ERPNext, HRMS and `racedog_hr` (version-15) and starts it with `racedog.yml` on `http://localhost:8080`. Note that `deploy/local/Dockerfile.racedog` clones the `feat/racedog-hr-app` branch. Change `--branch` to `main` to build the current code.

### Load demo data (optional, demo sites only)

```bash
bench --site <your-site> console
>>> from racedog_hr.demo import seed, verify
>>> seed()      # company, masters, 8 consultants, 5 requirements, submissions, timesheets, demo users
>>> verify()    # checks which roles can read Consultant Billing and that a consultant sees only their own record
```

The demo users and what each role sees are listed in [RUNNING.md](RUNNING.md). The seeder gives every demo user the same fixed password, so run it only on a throwaway demo site.

### Production

[`deploy/oracle/deploy-oracle.sh`](deploy/oracle/deploy-oracle.sh) provisions a single Ubuntu 22.04 VM. It installs Docker, builds the image, starts MariaDB, Redis and Traefik with HTTPS, creates the site and installs the apps. [`deploy/oracle/backup.sh`](deploy/oracle/backup.sh) runs a nightly `bench backup --with-files` with 7-day retention and can optionally upload to Object Storage. The runbook is [deploy/DEPLOY-ORACLE.md](deploy/DEPLOY-ORACLE.md).

## Configuration

The Python code reads no environment variables. Runtime configuration comes from the Frappe site config (managed by `bench`) and the fixtures shipped with the app. The deploy scripts read shell variables that you edit at the top of each script:

| Name | Where | Required | Purpose |
|---|---|---|---|
| `SITE` | `deploy/oracle/deploy-oracle.sh`, `deploy/oracle/backup.sh` | Yes | Site / domain name |
| `LE_EMAIL` | `deploy-oracle.sh` | Yes | Contact email for the Let's Encrypt certificate |
| `DB_PASSWORD` | `deploy-oracle.sh` | Yes | MariaDB root password. The script exits if it is still the placeholder |
| `ADMIN_PASSWORD` | `deploy-oracle.sh` | Yes | Frappe `Administrator` password. The script exits if it is still the placeholder |
| `APP_REPO`, `APP_BRANCH` | `deploy-oracle.sh` | Yes (defaults set) | Git source of `racedog_hr` baked into the image |
| `RETAIN_DAYS` | `backup.sh` | Yes (default 7) | Days of local backups to keep |
| `OS_BUCKET`, `OS_NAMESPACE` | `backup.sh` | No | Enable off-box upload to Oracle Object Storage |

`deploy/local/racedog.yml` sets fixed database and admin passwords for local use only. Do not reuse that file for a shared or internet-facing deployment.

## Roles and access

| Role | Purpose | Rate / margin access |
|---|---|---|
| `Recruiter`, `Bench Sales` | Bench Board, requirements, submissions, pipeline | None |
| `Recruiting Manager` | Owns the consultant master and `Consultant Billing`, reviews timesheets, creates consultant logins | Read and write |
| `Account Manager` | Requirements, submissions, clients, vendors | Reads billing. Reads and writes requirement rate fields |
| `HR Manager` (HRMS) | Reviews timesheets, Timesheet Compliance report, creates consultant logins | None |
| `Employee` (consultant) | My Home portal: own record, own files, own submissions and timesheets | None |

See [SECURITY.md](SECURITY.md) for the full model and known residuals.

## API reference

All endpoints are Frappe whitelisted methods at `/api/method/racedog_hr.api.<name>`. Each response puts its payload under a `data` key, and most list endpoints also return a `meta` key. Read endpoints use `@frappe.whitelist()` and do not restrict the HTTP method. Write endpoints accept POST only.

| Method | Path | Caller | Purpose |
|---|---|---|---|
| GET | `/api/method/racedog_hr.api.get_bench` | Recruiting roles | Active consultants (non-rate fields), filterable by search, skill, visa, status, hotlist, `available_by`; paginated, max 500 |
| GET | `/api/method/racedog_hr.api.get_open_requirements` | Recruiting roles | Open client requirements (non-rate fields) |
| POST | `/api/method/racedog_hr.api.update_bench` | Recruiting roles | Update allowlisted bench fields on an Employee (not used by the bundled pages) |
| POST | `/api/method/racedog_hr.api.create_submission` | Recruiting roles | Create a bench-consultant submission (dedupe and RTR checks run) |
| GET | `/api/method/racedog_hr.api.get_my_pipeline` | Recruiting roles | Caller's own active submissions |
| POST | `/api/method/racedog_hr.api.update_submission_status` | Recruiting roles | Change a submission's status and feedback |
| GET | `/api/method/racedog_hr.api.get_candidate_pipeline` | Recruiting roles | One consultant's submissions with full interview rounds and feedback |
| POST | `/api/method/racedog_hr.api.add_interview` | Recruiting roles | Append an interview round (round number assigned automatically) |
| POST | `/api/method/racedog_hr.api.create_consultant_login` | Manager roles | Create or link a portal `User` for an Employee |
| GET | `/api/method/racedog_hr.api.get_my_profile` | Linked consultant | Own profile, skills, documents, recruiter contact |
| POST | `/api/method/racedog_hr.api.update_my_profile` | Linked consultant | Update allowlisted self-service fields and skills |
| POST | `/api/method/racedog_hr.api.upload_my_document` | Linked consultant | Upload a typed private document (base64, max 10 MB) |
| GET | `/api/method/racedog_hr.api.get_my_submissions` | Linked consultant | Own submissions: status and interview dates and outcomes only. Client name hidden while Submitted or Under Review |
| POST | `/api/method/racedog_hr.api.upload_my_timesheet` | Linked consultant | Upload or replace the signed PDF for a `YYYY-MM` period |
| GET | `/api/method/racedog_hr.api.get_my_timesheets` | Linked consultant | Own timesheets plus months owed in the last 6 |
| POST | `/api/method/racedog_hr.api.approve_timesheet` | HR roles | Approve a timesheet (terminal) |
| POST | `/api/method/racedog_hr.api.reject_timesheet` | HR roles | Reject a timesheet with a required reason |

Role sets are defined in `racedog_hr/api.py`:

- **Recruiting roles**: Recruiter, Bench Sales, Recruiting Manager, Account Manager, HR Manager, System Manager.
- **Manager roles**: Recruiting Manager, HR Manager, System Manager.
- **HR roles**: HR Manager, Recruiting Manager, System Manager.
- **Linked consultant**: the session user is the `user_id` of an Active `Employee`.

### Scheduled jobs

| Job | Schedule | Behavior |
|---|---|---|
| `racedog_hr.tasks.check_visa_expiry` | Daily | Alerts HR Managers, the marketing owner and the consultant when work authorization expires in exactly 90, 60, 30, 14, 7 or 1 days |
| `racedog_hr.tasks.check_bench_availability` | Daily | Alerts Bench Sales and the marketing owner when a marketable consultant's availability date is today |
| `racedog_hr.tasks.check_timesheet_reminders` | Daily (acts on days 3, 6, 9) | Reminds Working consultants with a client who have not uploaded last month's timesheet |

## Testing

The unit tests in `racedog_hr/tests/test_firewall_allowlists.py` cover the API's field allowlists:

- no rate or margin field in any board, self-service or timesheet read
- no privileged field in the consultant self-write set
- no interview feedback in the candidate-facing submission view
- a non-empty privileged-role gate

They need `frappe` importable but no site or database:

```bash
python -m pip install "frappe @ https://github.com/frappe/frappe/archive/refs/tags/v15.130.1.tar.gz"
python -m unittest discover -s racedog_hr/tests -t . -v
```

Inside a bench you can also run `bench --site <site> run-tests --app racedog_hr`. On a seeded demo site, `racedog_hr.demo.verify()` checks access to rate data against a live site using the demo users.

**CI** (`.github/workflows/ci.yml`) runs on pushes to `main` and on pull requests. It uses Python 3.11, runs `python -m compileall` on the app, installs Frappe pinned to the `v15.130.1` release tag (so runs are reproducible) and runs the unit tests above. The workflow has read-only `contents` permission and a 20-minute timeout.

## Design decisions and tradeoffs

- **Separate app, not an HRMS fork.** All customization ships as DocTypes, Custom Fields and fixtures, so `bench update --apps hrms` does not conflict with it. The cost is that bench state has to live in Custom Fields on `Employee` instead of first-class fields.
- **Bench state lives on the HRMS `Employee` master.** It is not in a separate consultant DocType, so HR and recruiting share one consultant record with no second copy to keep in sync.
- **Rates in their own DocType instead of permlevel fields.** `consultant_billing.py` explains why: Frappe permlevels remove a field from query output, but a user can still filter or sort on it, which leaks values. `setup.py` moves any legacy Employee rate columns into `Consultant Billing` and drops them.
- **Allowlist-first API.** API reads list their fields explicitly. Writes check a field allowlist and a role, then save with `ignore_permissions` so that controller and hook logic still runs. Because that pattern is only as safe as the allowlists, unit tests check the allowlists directly.
- **Idempotent setup on every migrate.** Permissions, indexes and report SQL are re-applied in `after_migrate` instead of once-only patches. One reason: Frappe only loads `.sql` files into Query Reports in developer mode.
- **Threshold alerts in Notification Log.** Work-auth alerts fire only on fixed day counts, so recipients are not alerted every day. All alerts are in-app, not email.

## Known limitations

- **Employee write access.** `Recruiter` and `Bench Sales` have level-0 write on `Employee`, so in Desk they can edit native Employee fields beyond the bench fields. This is documented as an open residual in [SECURITY.md](SECURITY.md).
- **Requirement rates still use permlevel 1.** `Client Requirement` rate fields (`bill_rate`, `max_bill_rate`, `pay_rate_target`) are still permlevel-1 fields. The filter/sort concern in `consultant_billing.py` applies to them as well.
- **Test coverage.** Automated tests cover the allowlist constants only. Permission hooks, controllers, reports and scheduled jobs have no automated tests against a live site.
- **MariaDB only.** Query reports use MariaDB-specific SQL, so they target MariaDB, not Postgres.
- **Local Docker branch.** `deploy/local/Dockerfile.racedog` clones the `feat/racedog-hr-app` branch, which is behind `main`.

## License

MIT. See [LICENSE](LICENSE).
