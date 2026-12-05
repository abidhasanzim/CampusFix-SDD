# CampusFix

CampusFix is a mobile-friendly web application for reporting and tracking
maintenance problems in University of Nebraska Omaha residence halls (Dodge
and Scott campuses). Instead of different forms, portals, and phone contacts
per building, residents get one place to submit a request, follow its
progress, control when staff may enter their room, and reopen a request if
the repair didn't actually fix the problem.

## Who it's for

- **Residents** — submit a problem, track it by tracking number, set entry
  preferences, reopen unresolved repairs.
- **Facilities supervisors** — triage incoming requests (confirm category
  and priority), merge duplicate reports, assign technicians.
- **Maintenance technicians** — see assigned jobs, record diagnosis/work
  performed/parts used, mark work complete, hold, or transfer.
- **Housing administrators** — view workload and response-time reports,
  spot equipment that keeps failing.
- **Front-desk/RA staff** — record a maintenance issue reported by phone on
  a resident's behalf.

CampusFix does not handle actual emergencies (those go to the front desk,
RA on duty, or the Scott Campus 24-hour line), billing, building access, or
parts purchasing — it's the tracking layer, not a replacement for those
systems.

## What's implemented so far

This is a Django/PostgreSQL JSON API, built slice by slice from the specs
below. Implemented end to end and covered by tests:

1. **Submit a request** — a resident (or front-desk staff on their behalf)
   submits a complete request and gets a tracking number.
2. **Supervisor triage** — confirm or override category/priority, which
   creates the work order.
3. **Dispatch** — assign a technician and visit window, subject to the
   campus's entry-notice policy.
4. **Technician fieldwork** — start a visit, record entry, and complete the
   work order, which completes every linked resident request.

There is no web page UI yet — this is an API-only implementation so far.

## Project documents

| File | What it is |
|---|---|
| `spec.md` | Functional/nonfunctional requirements and acceptance criteria |
| `architecture.md` | Module decomposition and design decisions |
| `contracts.md` | Function-level contracts and REST routes |
| `test_plan.md` | Test cases derived from the acceptance criteria |
| `plan.md` | Ordered implementation slices (the project backlog) |

## Running it

```bash
source .venv/bin/activate
python manage.py migrate
python manage.py runserver
```

Every protected route requires a stub auth header (real SSO isn't built
yet): `X-Debug-Person-Id: <numeric Person id>`.

## Running the tests

```bash
source .venv/bin/activate
pytest -v
```
