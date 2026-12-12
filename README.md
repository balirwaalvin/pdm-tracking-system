# PDM Tracking System

An e-governance prototype for tracking the **Parish Development Model (PDM)** in Uganda, from the household to the ministry.

Every PDM stakeholder (households, LC I chairpersons, Parish Chiefs, Parish Development Committees, PDM SACCOs, sub-county, district and national officers, and auditors) works from one shared record. Selections, approvals and payments are signed by named officials, reports come from live data, and citizens can check their status and raise complaints by USSD.

> Student project for the course unit *E-Commerce, E-Business & E-Governance*, BSIT Year 3, Uganda Christian University. This is a prototype that uses sample data only. It is not an official government system.

## Status

Under active development: a functional prototype within 10 days. See [docs/PROGRESS.md](docs/PROGRESS.md) for the day-by-day checklist.

## Screenshots

<img src="docs/screenshots/12-loan-page-full.png" alt="A loan page with its repayment schedule, SMS alerts and history" width="49%"> <img src="docs/screenshots/20-national-dashboard.png" alt="The national dashboard with totals and charts by district" width="49%">

Thirty screenshots of the whole journey, taken on the live site with sample data, are in [docs/screenshots/](docs/screenshots/README.md), each labelled with its journey stage.

## Features so far

- **Look and feel:** a consistent design system (`static/css/app.css`) with a logo, an icon sidebar that shows only the user's own pages, a sign-in page with the demo accounts, and visual progress for each loan.

- **Registry:** the Parish Chief profiles households (NIN checked, wealth rank recorded); the LC I chairperson verifies or rejects them, with a reason for every rejection.
- **Enterprise groups:** the sub-county CDO registers groups and links them to the parish PDM SACCO.
- **SACCOs:** a seven-point eligibility checklist; the national office records fund releases and the district confirms them.
- **Loans:** the group executive applies (up to UGX 1,000,000, verified members only); the SACCO appraises, approves or rejects with reasons, and records the disbursement. A payout cannot exceed the approved amount or the SACCO's confirmed funds.
- **Repayment:** a monthly schedule at 6% a year (flat over the term) on every paid-out loan. The SACCO records repayments; the system moves the loan to Repaying and then Closed, lists arrears, and flags a loan as Defaulted once an instalment is 90 days overdue (`python manage.py flag_defaults`, also run on every deploy).
- **USSD and SMS (Africa's Talking):** a household dials the PDM short code to see its verification and loan status (balance, next instalment, arrears). It gets an SMS when its loan is approved or rejected, paid out, and repaid. Every SMS is kept on the loan page. The menu also works in Luganda: "0" switches language and the choice is remembered (texts in `ussd/texts.py`; a native speaker should review them). Officials can try the menu at **USSD** in the navigation (`/ussd/simulator/`), only as households in their own area.
- **Complaints:** households raise complaints by USSD ("3. Report a problem") or on the web, get a reference number by SMS, and track them by USSD. The Parish Chief responds first; a complaint not resolved within 7 days moves to the sub-county and then the district (`python manage.py escalate_complaints`, also run on every deploy). Bribery complaints start at the sub-county.
- **Success stories:** the Parish Chief or CDO drafts a story and records the household's consent (and whether they may be named); the PDC checks it against the household's records and approves it or sends it back with a reason.
- **Public parish pages** (`/parishes/`, no sign-in): anonymised totals (households, loans paid out, on-time repayment rate, complaints resolved), approved stories, and the same figures as an open data CSV.
- **Dashboards:** totals and Chart.js charts for the user's own area, split one level down (national by district, district by sub-county, sub-county by parish, parish by village): households and verification, inclusion, money paid out, repaid and in arrears, and portfolio at risk.
- **Governance and sign-in security:** maker-checker on loans (the official who appraised a loan cannot approve or reject it; `saccochair` decides what `sacco` appraised), one phone number per household, a sign-in log for the auditor, lockout after 5 failed sign-ins in 15 minutes, password change for every user, each user's previous sign-in shown on their workspace, and sessions that end after 30 idle minutes.
- **Receipts:** every repayment gets a numbered receipt (RCPT-000001), sent in the SMS and printable by the SACCO or the household.
- **Reports and exports:** a quarterly report for sub-county, district and national officials (`/reports/quarterly/`, printable to PDF from the browser), and CSV downloads of households, loans, arrears and complaints that keep the page's filters and area.
- **Audit trail:** every change is logged with who made it and when. The auditor has a read-only audit log page (`/audit/`) with filters and a CSV download.

Every page checks the user's role and shows only records in the user's own area.

## Run it locally

Requirements: Python 3.12+ and PostgreSQL 16.

```bash
git clone https://github.com/balirwaalvin/pdm-tracking-system.git
cd pdm-tracking-system
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # then edit DATABASE_URL if needed
createdb pdm_tracker
python manage.py migrate
python manage.py seed_demo     # sample parish and one user per role
python manage.py runserver
```

Open http://127.0.0.1:8000.

### Environment variables

Settings are read from the environment (or `.env`) in `config/settings.py`. Never commit `.env` or any key.

| Variable | Purpose | Default when unset |
| --- | --- | --- |
| `SECRET_KEY` | Django secret key (Render generates one) | an insecure development key |
| `DEBUG` | `True` for local work | `False` |
| `ALLOWED_HOSTS` | Comma-separated host names | `localhost,127.0.0.1` |
| `CSRF_TRUSTED_ORIGINS` | Comma-separated origins with scheme, for example `https://pdm.treez.tech` | none |
| `DATABASE_URL` | PostgreSQL connection string | `postgres://postgres@localhost:5432/pdm_tracker` |
| `AT_USERNAME`, `AT_API_KEY`, `AT_SENDER_ID` | Africa's Talking account for SMS (see below) | `sandbox`, no key, no sender ID |
| `USSD_CALLBACK_TOKEN` | Secret that the USSD callback address must carry (see below) | none: the callback is open |
| `SECURE_SSL_REDIRECT` | `True` in production to redirect HTTP to HTTPS | `False` |
| `SECURE_HSTS_SECONDS` | HSTS max-age in production | `0` (off) |

## Demo accounts

`seed_demo` creates a sample parish (Mukono › Goma › Seeta) and these users. Every password is `pdm12345` unless you pass `--password`.

| Username | Role | Area |
| --- | --- | --- |
| `household` | Household | Seeta Central village |
| `groupexec` | Enterprise group executive | Seeta parish |
| `lc1` | LC I Chairperson | Seeta Central village |
| `parishchief` | Parish Chief | Seeta parish |
| `pdc` | Parish Development Committee | Seeta parish |
| `sacco` | PDM SACCO official | Seeta parish |
| `saccochair` | PDM SACCO official (Board chair: approves or rejects loans that `sacco` appraised) | Seeta parish |
| `subcounty` | Sub-county Chief and CDO | Goma sub-county |
| `district` | District official | Mukono district |
| `national` | PDM Secretariat and MoFPED | Whole country |
| `auditor` | Auditor | Whole country |
| `admin` | Administrator (Django admin) | Whole country |

The seed also adds a second district (Wakiso › Nsangi › Kyengera, with no demo users) so national figures compare two districts, and 14 sample households, 3 enterprise groups, 2 SACCOs (Seeta is eligible; Nantabulirwa still lacks its Supervisory Board) and a loan at each stage: submitted, appraised, approved, rejected, disbursed, repaying with arrears, and defaulted.

Each of these sample households also has its own login (same password), at a different stage: `florence` (waiting for LC I), `isaac` (submitted), `ronald` (approved), `sylvia` (rejected), `moses` (repaying), `henry` (in arrears), `joyce` (defaulted), and `christine` and `patrick` (verified, no loan yet, ready for a new application). Each sees only their own household.

These are sample people and places for demonstration only.

## Access by role

Access follows least privilege. One policy table, `accounts/access.py`, decides which role may open each page and take each action. The menu, each user's home page and every view read from it, and a test checks the whole matrix (every allowed page opens, every other page is refused). On top of this, everyone sees only records in their own area.

| Role | My household | Dashboard | Households | Groups | SACCOs | Loans | Arrears | USSD | Audit log | Can do |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| Household | ✓ |  |  |  |  |  |  | ✓ |  | raise complaints; use USSD with own number |
| Enterprise group executive |  |  | ✓ | ✓ |  | ✓ |  |  |  | start a loan application |
| LC I Chairperson |  |  | ✓ |  |  |  |  | ✓ |  | verify households |
| Parish Chief |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | register a household |
| Parish Development Committee |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |  | read only |
| PDM SACCO official |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |  | update the sacco checklist, appraise, decide and pay out loans |
| Sub-county Chief and CDO |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | register an enterprise group |
| District official |  | ✓ |  |  | ✓ | ✓ | ✓ |  |  | confirm fund releases |
| PDM Secretariat and MoFPED |  | ✓ |  |  | ✓ | ✓ | ✓ |  |  | record fund releases |
| Auditor |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ | read only |

After signing in, each user lands on their own workspace: the work waiting for their role (for example, loans to appraise for the SACCO, or households to verify for the LC I chairperson), the pages and actions they may use, and what is outside their role. A household user sees only their own household, loan and SMS alerts.

## Africa's Talking (USSD and SMS)

The USSD callback is `POST /ussd/callback/` (no login; Africa's Talking sends `sessionId`, `serviceCode`, `phoneNumber` and `text`). In the Africa's Talking sandbox, create a USSD channel and set its callback URL to `https://pdm.treez.tech/ussd/callback/?token=<USSD_CALLBACK_TOKEN>`. The Render blueprint generates `USSD_CALLBACK_TOKEN` (copy it from the service's Environment tab), and when it is set any callback without the matching `token` is refused with 403, so strangers cannot look up a household by posting its phone number. Leave it empty locally.

SMS alerts need `AT_USERNAME`, `AT_API_KEY` and (optionally) `AT_SENDER_ID`. Without `AT_API_KEY` the alerts are saved and logged but not sent, so the system works fully without an account.

## Guides

- [Demo script](docs/DEMO.md): the ten-stage journey for the presentation, with the account to use at each step.
- [User guide](docs/USER_GUIDE.md): one section per role.
- [Security check](docs/SECURITY_CHECK.md) and [roadmap](docs/ROADMAP.md).
- [Design documents](docs/design/README.md): problem, process models, journey map, personas, test cases, accessibility, architecture, ERD, threats and backup (exam phases 1–4).
- [Report draft](docs/report/REPORT.md) with appendices: AI-use declaration, role matrix, task log and contribution statements.

**Reset the demo data** before a rehearsal: `python manage.py reset_demo --yes`, or sign in as `admin` and choose **Reset demo data** in the menu under your name (this is how to do it on the live site). A scheduled GitHub Action keeps the live site awake on 25 and 26 November.

## Management commands

| Command | What it does |
| --- | --- |
| `python manage.py seed_demo [--password <password>]` | Creates or updates the sample places, households, loans and demo users. Safe to run again: it updates the same records instead of making duplicates. |
| `python manage.py reset_demo --yes` | Deletes everything done during a demo, including the audit trail, and rebuilds the sample data. |
| `python manage.py flag_defaults [--as-of YYYY-MM-DD]` | Moves loans with an instalment 90 or more days overdue to Defaulted. |
| `python manage.py escalate_complaints` | Moves complaints not resolved within 7 days up a level (parish to sub-county, sub-county to district). |

On Render, `build.sh` runs `seed_demo`, `flag_defaults` and `escalate_complaints` after `migrate` on every deploy.

## Run the tests

```bash
python manage.py test
```

## Deploy

Live at **https://pdm.treez.tech** (custom domain; the Render address https://pdm-tracking-system.onrender.com also works). The DNS is a CNAME in Cloudflare, set to DNS only so Render can issue the TLS certificate.

The repository includes a Render blueprint (`render.yaml`). In Render, choose **New → Blueprint**, connect this repository, and Render creates the web service and a free PostgreSQL database.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Python 3.12, Django 5.2, server-rendered templates |
| Database | PostgreSQL 16 (through `dj-database-url` and `psycopg`) |
| Front end | Bootstrap 5.3.3 and Bootstrap Icons from a CDN, `django-crispy-forms` with `crispy-bootstrap5`; Chart.js 4 on the dashboard |
| Audit trail | `django-auditlog` |
| USSD and SMS | Africa's Talking (`africastalking`) |
| Serving | `gunicorn`, with static files from `whitenoise` |
| Settings | Environment variables, read with `python-dotenv` locally |
| Hosting and CI | Render (`render.yaml` blueprint, `build.sh`), and GitHub Actions running the tests against PostgreSQL 16 |
