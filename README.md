# Airline reservation system

**Engineering Lead: Alejandro Areiza Alzate**
**Technical Domain: Full-Stack Web Engineering / REST API Development / Cloud Deployment**

---

## 1. Executive Summary and Architectural Vision

This project implements a **full-stack Airline Reservation Management System (ARMS)** built on Django 4.2, exposing a REST API layer and a server-rendered web interface for end-to-end flight booking operations. The system manages the complete passenger journey: airline and flight catalog browsing, seat reservation, QR-code boarding pass generation, and PDF ticket issuance — all persisted to a PostgreSQL database and deployed serverlessly on Vercel via a Python WSGI adapter. The architecture follows a three-layer model: a Django ORM data layer (`django_arms/` models), a business logic and routing layer (`armsApp/` views and forms), and a serverless HTTP entry point (`api/index.py`) that wraps the Django WSGI application for Vercel's runtime. Static assets are served through WhiteNoise with a 1-year immutable cache TTL; media assets (airline logos) follow the same CDN routing via `vercel.json` rewrite rules.

---

## 2. Requirement Analysis and Strategic Alignment

- **Functional:** Airline and flight catalog management with admin interface; passenger registration and authentication; flight search and seat reservation flow; QR code generation per booking (`qrcode`, `segno`, `django-qr-code`); PDF boarding pass and ticket generation (`reportlab`); booking confirmation with cryptographically signed reference codes (`cryptography`); database seeding via `populate_data.py` and `populate_simple.py` for development and demo environments; user verification script (`check_users.py`); QR rendering test harness (`test_qr.py`).
- **Non-Functional:** Serverless deployment on Vercel with zero cold-start configuration via `vercel.json` routing — all requests proxied to `api/index.py`; static files served with `cache-control: public, max-age=31536000, immutable` via WhiteNoise and Vercel CDN edge; environment variable management via `python-decouple` and `.env`; PostgreSQL connection via `psycopg2-binary` with `dj-database-url` for 12-factor-compliant URL-based database configuration; Python 3.13 compatibility across all dependencies.
- **Strategic Goal:** A production-deployable full-stack reservation system demonstrating end-to-end Django engineering — from database modeling and ORM queries through REST API design, document generation, and serverless cloud deployment — applicable to travel technology, booking platform, and SaaS backend engineering roles.

---

## 3. Technical Stack and Infrastructure

- **Core Language:** Python 3.13
- **Web Framework:** Django 4.2 — ORM, admin interface, URL routing, template engine, form validation
- **Database:** PostgreSQL (production via `dj-database-url`); SQLite (`db.sqlite3`) for local development
- **API Layer:** Django REST views (`api/`) — WSGI adapter entry point for Vercel serverless runtime
- **Document Generation:** ReportLab 4.4.1 — PDF boarding pass and ticket generation
- **QR Code:** `qrcode` 8.2, `segno` 1.6.6, `django-qr-code` 3.1.1 — booking reference QR generation and template tag rendering
- **Security:** `cryptography` 45.0.3 — signed booking reference generation; `python-decouple` 3.8 — secret management from `.env`
- **Data Validation:** Pydantic 2.11.5 — structured data validation for API input and booking objects
- **Static Files:** WhiteNoise 6.9.0 — zero-configuration static file serving with compression and cache headers
- **Application Server:** Gunicorn 21.2.0 — WSGI server for production; Vercel Python runtime for serverless
- **Deployment:** Vercel (serverless) — `vercel.json` routes `/static/` and `/media/` to CDN, all other requests to `api/index.py`; `build_files.sh` / `vercel_build.sh` handle `collectstatic` and migration execution at build time
- **Design Pattern:** Django MVT (Model-View-Template) with a serverless adapter layer — the `api/index.py` entry point exposes the standard Django WSGI application to Vercel's function runtime without modifying the core application structure

---

## 4. Engineering Logic and Implementation

**Routing Architecture:** `vercel.json` defines three route rules. Requests to `/static/(.*)` are rewritten to `/staticfiles/$1` with a 1-year immutable cache header — matching WhiteNoise's `STATIC_ROOT` output directory. Requests to `/media/(.*)` are served directly from the `media/` directory with the same cache policy. All remaining requests (`/(.*)`) are routed to `api/index.py`, which imports and exposes the Django WSGI application object. This pattern allows a standard Django project to run on Vercel's serverless Python runtime with no framework modifications.

**QR Boarding Pass Pipeline:** Upon booking confirmation, the system generates a QR code encoding the booking reference using `segno` (primary) or `qrcode` (fallback). `django-qr-code` template tags render the QR inline in HTML templates. A parallel `reportlab` pipeline generates a downloadable PDF boarding pass with flight details, passenger name, seat assignment, and the QR code embedded as a vector graphic.

**Cryptographic Booking References:** Booking reference codes are generated and signed using the `cryptography` library, providing tamper-evident references that can be independently verified without a database lookup — applicable to offline boarding pass validation scenarios.

**Database Seeding:** `populate_data.py` seeds the full dataset (airlines, routes, flights, schedules) for realistic demo environments. `populate_simple.py` provides a minimal seed for rapid development setup. Both scripts use Django's ORM directly (`django.setup()`) and are idempotent — safe to run multiple times without creating duplicate records.

- **ORM Query Pattern:** Flight search queries use Django ORM `filter()` with `Q` objects for multi-field search (origin, destination, date range) — generating parameterized SQL with no raw string interpolation, preventing SQL injection at the ORM layer.
- **Data Structures:** Django model instances for all domain objects; Pydantic models for API request/response validation; ReportLab canvas for PDF document construction.

---

## 5. Quality Assurance and Systematic Testing

- **Analytical Testing:** `check_users.py` validates the authentication data model post-migration — confirms user records, permissions, and group assignments are correctly seeded; `test_qr.py` validates QR code generation output across all supported formats (SVG, PNG, terminal) before deployment.
- **Constructive Testing:** Booking flow end-to-end validated across the full reservation pipeline: flight search → seat selection → booking confirmation → QR generation → PDF download; database seeding scripts validated for idempotency — confirmed safe to re-run on an already-populated database.
- **Edge Case Handlers:** Flight with no available seats — reservation form disabled at template level and validated server-side before ORM write; duplicate booking attempt — unique constraint on `(passenger, flight)` enforced at database level; PDF generation failure — graceful error response with booking confirmation displayed in HTML as fallback; `.env` variable missing — `python-decouple` raises a structured `UndefinedValueError` at startup, preventing silent misconfiguration in production.

---

## 6. Security Governance and Compliance

Implementation follows Django's built-in security hardening and SSDLC principles:

- **Secret Management:** All sensitive configuration (database URL, secret key, API keys) managed via `python-decouple` from `.env` — never hardcoded in source. The `.env` file is listed in `.gitignore` and `.vercelignore` to prevent accidental credential exposure.
- **SQL Injection Prevention:** All database queries use Django ORM parameterized queries. No raw SQL strings constructed from user input anywhere in the application.
- **CSRF Protection:** Django's built-in `CsrfViewMiddleware` is active on all POST endpoints — all booking forms include `{% csrf_token %}`.
- **Authentication:** Django's `AUTH_USER_MODEL` and session-based authentication manage passenger identity. Password hashing uses Django's default PBKDF2-SHA256 with configurable iterations.
- **Cryptographic Integrity:** Booking references are cryptographically signed, enabling server-side verification without database lookups and preventing reference forgery.
- **OWASP Alignment:** Mitigates A03 (Injection) via ORM parameterization; A07 (Identification and Authentication Failures) via Django session management and CSRF; A05 (Security Misconfiguration) via `python-decouple` secret isolation and `.vercelignore` credential exclusion.

---

## 7. Deployment and Initialization

**Prerequisites:** Python 3.13, PostgreSQL (production) or SQLite (development)

```bash
# Clone the repository
git clone https://github.com/alejandroareiza2346/airline-landing.git

cd airline-landing

# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
.venv\Scripts\Activate.ps1      # Windows PowerShell

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
# Create a .env file with the following keys:
# SECRET_KEY=your-django-secret-key
# DEBUG=True
# DATABASE_URL=sqlite:///db.sqlite3   (development)
# DATABASE_URL=postgresql://...        (production)
# ALLOWED_HOSTS=localhost,127.0.0.1

# Run migrations
python manage.py migrate

# Seed the database
python populate_data.py        # Full dataset
# or
python populate_simple.py      # Minimal dataset

# Collect static files
python manage.py collectstatic --noinput

# Start development server
python manage.py runserver
```

**Verify users and QR:**

```bash
python check_users.py
python test_qr.py
```

**Deploy to Vercel:**

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy (uses vercel.json configuration automatically)
vercel --prod

# Set environment variables in Vercel dashboard:
# SECRET_KEY, DATABASE_URL, DEBUG=False, ALLOWED_HOSTS
```

**Vercel build process** (`build_files.sh` / `vercel_build.sh`):

```bash
pip install -r requirements.txt
python manage.py collectstatic --noinput
python manage.py migrate
```

---

## 8. Repository Structure

```
airline-landing/
├── api/
│   └── index.py                # Vercel serverless entry point — Django WSGI adapter
├── armsApp/                    # Core Django application — views, forms, templates, URLs
├── django_arms/                # Django project settings, root URL configuration, WSGI/ASGI
├── media/
│   └── airlines/               # Airline logo uploads
├── static/assets/              # Source static files (CSS, JS, images)
├── staticfiles/                # Collected static files (WhiteNoise / Vercel CDN target)
├── .env                        # Environment variables (not committed — local only)
├── .gitignore                  # Git exclusions
├── .hintrc                     # webhint accessibility/compatibility linting config
├── .vercelignore               # Vercel deployment exclusions
├── build_files.sh              # Vercel build script (collectstatic + migrate)
├── vercel_build.sh             # Alternative Vercel build script
├── check_users.py              # Post-migration user validation script
├── populate_data.py            # Full database seed script
├── populate_simple.py          # Minimal database seed script
├── test_qr.py                  # QR code generation test harness
├── manage.py                   # Django management CLI entry point
├── db.sqlite3                  # Local SQLite database (development only)
├── vercel.json                 # Vercel routing configuration
└── requirements.txt            # Python dependencies (Python 3.13 compatible)
```

---

## 9. Professional Background

Project designed and developed by **Alejandro Areiza Alzate**, Computer Engineering student at Universidad Autónoma Latinoamericana (UNAULA), Medellín, and GitHub Developer Program member.

- **LinkedIn:** [linkedin.com/in/alejandro-areiza-alzate-8a73a53b4](https://www.linkedin.com/in/alejandro-areiza-alzate-8a73a53b4)
- **Research (ORCID):** [0009-0002-2116-6918](https://orcid.org/0009-0002-2116-6918)
- **Certifications:** Microsoft Learn Level 6 — 26,950 XP (Azure Identity, Network Security & SQL Security); Cisco; Google; IBM; OWASP Top 10

---

## 10. License

Distributed under the **MIT License**. See `LICENSE` for full terms.
