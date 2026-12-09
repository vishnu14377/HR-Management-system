# Security Model

The sensitive data here is **rate / margin** (business-confidential), **work-authorization
and contact PII** (compliance), and **client interview feedback** about a candidate
(internal only). This document describes how access is enforced in the current code, the
known residuals, and the go-live verification.

## Roles

| Role | Bench + requirements | Rate / margin | Edits |
|---|---|---|---|
| `Recruiter` | Yes | No | Employee (level 0), Client Requirement (incl. delete), Submission, Vendor |
| `Bench Sales` | Yes | No | Same as Recruiter |
| `Recruiting Manager` | Yes | Read + write | Employee (create/delete), masters, Submission, `Consultant Billing`, timesheet review, consultant logins |
| `Account Manager` | Yes | `Consultant Billing` read; requirement rate fields read + write | Client Requirement, Submission (incl. delete), Client, Vendor; Employee read |
| `HR Manager` (HRMS) | Employee master via HRMS | No (no permission on `Consultant Billing` or `Client Requirement`) | `Consultant Timesheet`, timesheet review, consultant logins |
| `Employee` (consultant) | Own record only | No | Allowlisted self-service fields, own documents and timesheets (via the API) |

Employee grants for the recruiting roles are applied idempotently by
`racedog_hr/patches/v0_0_1/setup_roles_and_permissions.py` (run from `racedog_hr/setup.py`
on every install/migrate). Grants on the app's own DocTypes live in each DocType JSON.

## The rate / margin firewall

1. **`Consultant Billing` DocType (bill rate, pay rate, margin).** Consultant rates live in
   their own DocType, not on `Employee`. Only `System Manager`, `Recruiting Manager` (full)
   and `Account Manager` (read) have any permission on it. The reason is documented in
   `consultant_billing.py`: permlevel hides a field from query output, but a user can still
   filter or sort on it, which can reveal values. A DocType the user cannot query at all
   closes that path. `setup._migrate_rates_to_billing()` moves any legacy Employee rate
   values into `Consultant Billing`, deletes the old Custom Fields and drops the columns.
2. **`Client Requirement` rate fields** (`bill_rate`, `max_bill_rate`, `pay_rate_target`)
   are at **permlevel 1**, granted to `System Manager`, `Recruiting Manager` and
   `Account Manager` (read + write).
3. **API allowlists.** Every read in `racedog_hr/api.py` requests an explicit field list
   (`BENCH_FIELDS`, `REQUIREMENT_FIELDS`, `MY_PROFILE_FIELDS`, `SUBMISSION_SAFE_FIELDS`,
   `TIMESHEET_SAFE_FIELDS`, ...) with no rate field. `racedog_hr/tests/test_firewall_allowlists.py`
   fails if a rate-like field is added to any of them.
4. **Timesheets carry no money.** `Consultant Timesheet` holds a signed PDF, period and
   status; it has no rate or amount field.

## Consultant self-service firewall

- **Row-level scoping.** For a "pure consultant" (holds `Employee` but none of the
  privileged roles), `permissions.employee_query_conditions` / `employee_has_permission`
  restrict `Employee` to the record whose `user_id` is the session user, and
  `file_query_conditions` / `file_has_permission` restrict `File` to files they own or that
  are attached to their own Employee.
- **Self endpoints resolve the caller, not a parameter.** `get_my_*`, `update_my_profile`,
  `upload_my_document` and `upload_my_timesheet` resolve the Employee from the session via
  `user_id` (Active only); a consultant cannot pass another Employee's ID.
- **Write allowlist.** `update_my_profile` accepts only `SELF_UPDATABLE_FIELDS` plus skills
  (no status, hotlist, client, owner or rate).
- **Feedback stays internal.** The candidate view (`get_my_submissions`) returns status,
  dates and interview outcomes only, never `feedback`, `weak_areas` or `client_feedback`,
  and hides the end-client name while a submission is Submitted / Under Review.
- **Upload validation.** Allowed document types and extensions, strict base64 decoding,
  non-empty and 10 MB maximum; files are stored private. Timesheets must be PDF; a
  replaced timesheet's previous file is deleted; through the API, an Approved month cannot
  be re-uploaded or re-reviewed.
- **Consultant login creation is manager-gated.** `create_consultant_login` requires
  `Recruiting Manager`, `HR Manager` or `System Manager`, performs the User + link writes as
  Administrator, and always restores the original session user.

Note: `setup._debloat()` sets `desk_access = 1` on the `Employee` role so linked consultants
can open the `consultant-home` Desk page. The row-level scoping above is what keeps that
Desk access limited to the consultant's own data.

## Known residuals (close or accept before go-live)

1. **Recruiters have `write` at permlevel 0 on `Employee`.** Frappe checks document-level
   write at permlevel 0, so letting recruiters change `deployment_status` /
   `availability_date` in Desk also lets them edit other level-0 native Employee fields
   (name, department, contact). Rates are not on Employee, so this does not affect the rate
   firewall. Two ways to close it:
   - Raise sensitive native fields to a manager permlevel via Property Setters shipped as
     fixtures, so recruiters keep write@0 only for the operational bench fields.
   - Make Employee read-only for recruiters and route bench edits through the existing
     role-checked, field-allowlisted `racedog_hr.api.update_bench` method.
2. **`Client Requirement` rate fields still rely on permlevel 1.** The filter/sort concern
   that motivated `Consultant Billing` applies to these fields too; they have not been
   moved to a separate DocType.
3. **Demo seeder uses a fixed password** for all demo users (`racedog_hr/demo.py`). Run
   `seed()` / `reset()` only on throwaway demo sites, never on a site with real data.

## Other protections

- **No public surface.** None of the custom DocTypes has a web view, and no endpoint
  allows Guest access; everything is behind a Frappe login.
- **Double-submission / RTR** is enforced server-side in `Submission.validate()`, backed by
  a `(consultant, requirement)` composite index (`racedog_hr/patches/v0_0_1/add_indexes.py`).
- **Soft-close.** Requirements close by status (`Filled` / `Closed`, with `closed_on` and a
  required reason for `Closed`), which preserves history. Note that `Recruiter` and
  `Bench Sales` currently also hold `delete` on `Client Requirement`.

## Go-live verification (on the deployed instance)

1. As a `Recruiter`, confirm `Consultant Billing` is not readable and requirement rate
   fields are absent in form, list, report and API. On a demo site,
   `racedog_hr.demo.verify()` reports this per role.
2. As a linked consultant, confirm only their own Employee record and files are visible and
   the Bench Board API is refused.
3. Confirm the double-submission block and RTR warning fire.
4. Confirm no custom DocType is reachable unauthenticated.
5. Rehearse a backup restore; confirm TLS before entering real rate/PII data.
6. Decide on and apply (or formally accept) the residuals above.
