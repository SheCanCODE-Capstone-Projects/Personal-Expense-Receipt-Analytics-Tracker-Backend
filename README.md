# Personal Expense & Receipt Analytics Tracker — Backend

Spring Boot 4 (Java 21+) REST API with PostgreSQL. It handles passwordless email sign-in, a transaction ledger, CSV and text-PDF import with duplicate detection, budgets, a month-end forecast, and shared group expenses with settlement suggestions.

- Base URL: `http://localhost:8080/api`
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- All money values are **whole RWF** (integers). Other currencies are stored separately and are never mixed into the same total.
- Every ID (users, transactions, categories, groups, members, …) is a **UUID** string.
- **How to call the API** (sign-in, cookies, curl and `fetch` examples for every endpoint): **[API.md](API.md)**.
- Deployment (Docker, staging and production pipeline, rollback) is covered step by step in **[DEPLOYMENT.md](DEPLOYMENT.md)**.

**Quickest start:** `docker compose -f compose.dev.yml up --build`. This starts Postgres, the API with demo data, and an email inbox at http://localhost:8025 where sign-in codes arrive.

## Setup

1. Start PostgreSQL and create the database:
   ```bash
   createdb -U postgres ExpenseTrackerSystem
   ```
   Connection settings are in `src/main/resources/application.properties` (default `postgres`/`postgres` on `localhost:5432`). Hibernate creates the schema on startup (`ddl-auto=update`).
2. Run the API:
   ```bash
   sh mvnw spring-boot:run                                        # normal (emails codes through Brevo)
   sh mvnw spring-boot:run -Dspring-boot.run.profiles=demo        # demo data + codes printed to the console
   ```
3. Run the tests. They use a separate `ExpenseTrackerSystem_test` database, rebuilt on every run:
   ```bash
   createdb -U postgres ExpenseTrackerSystem_test   # once
   sh mvnw test
   ```

| Variable | Purpose | Default |
|---|---|---|
| `BREVO_API_KEY` | Sends sign-in emails through the [Brevo](https://app.brevo.com) HTTP API (`xkeysib-…`). Recommended on Railway, which blocks SMTP on its smaller plans | none |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` | Brevo SMTP relay, used when `BREVO_API_KEY` is empty. The username is your Brevo SMTP login and the password an SMTP key (`xsmtpsib-…`) | `smtp-relay.brevo.com:587` |
| `SMTP_FROM`, `MAIL_FROM_NAME` | Sender address (must be verified in Brevo) and display name | `Expense Tracker` |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | PostgreSQL connection | `jdbc:postgresql://localhost:5432/ExpenseTrackerSystem`, `postgres`/`postgres` |
| `CORS_ALLOWED_ORIGINS` | Comma-separated browser origins allowed to call `/api/**` | `http://localhost:5173,http://127.0.0.1:5173` |
| `JWT_SECRET` | HS256 key that signs access and refresh tokens (at least 32 bytes; `openssl rand -base64 48`) | dev-only value; **required** in staging/prod |
| `AUTH_COOKIE_SECURE`, `AUTH_COOKIE_SAME_SITE`, `AUTH_COOKIE_DOMAIN` | Session cookie flags. Use `SameSite=None` only when the frontend is on a different site from the API | `true`, `Strict`, none |
| `SPRING_PROFILES_ACTIVE` | `dev`, `demo`, `staging` or `prod`. The `staging` and `prod` profiles have **no defaults** for the variables above, so a missing value stops startup | none |

See `.env.example`, `deploy/env.staging.example` and `deploy/env.production.example`. Check a file before using it with `sh deploy/check-env.sh development|staging|production <file>`; the full requirement table is in [DEPLOYMENT.md](DEPLOYMENT.md#environment-requirements-checked-before-every-deploy).

> **Never enable the `demo` profile in production.** It sets `app.auth.log-codes=true`, which writes sign-in codes to the log so anyone with log access can sign in as any user.

## Demo data (`demo` profile or `APP_DEMO_SEED=true`)

On first start, seeding creates five users. They all sign in with `POST /api/auth/login` and the password **`Demo12345`**:

| User | Role | Data |
|---|---|---|
| `amina@demo.local` (Amina Uwase) | OWNER | 4 months of salary, rent, groceries, transport, utilities, data, TV subscription (recurring), shopping and health. Budgets this month: food (past its warning level), transport, entertainment and an overall budget, plus last month's budgets |
| `jean@demo.local` (Jean Habimana) | TREASURER | 4 months of salary, rent, groceries, course fees and tutoring income. His food budget is exceeded. Owns **Office Lunch Club** |
| `grace@demo.local` (Grace Ingabire) | MEMBER | 4 months of tailoring-business income, fabric stock, rent and groceries. Has a shopping budget |
| `eric@demo.local` (Eric Mugabo) | MEMBER | Freelance income and a bus ticket this month |
| `patrick@demo.local` (Patrick Niyonzima) | Guest | One expense this month |

Groups:
- **Kigali Flatmates** (Amina, Jean, Eric): *Dinner, RWF 30,000, paid by Amina, split equally*. Balances are +20,000 / −10,000 / −10,000.
- **Musanze Weekend Trip** (Amina, Grace, Patrick, Jean): car hire with a **percentage** split (40/20/20/20), the lodge with **exact amounts**, and lunch split **equally**. Jean has already paid Grace 12,000.
- **Office Lunch Club** (Jean, Eric, Grace): three lunches, one of them shared by only two people.

Seeding runs once. If Amina already exists, nothing is changed. To reload it into a fresh database, start once with `APP_DEMO_SEED=true`.

Shared categories (Food & Groceries, Transport, Rent & Housing, Utilities, Airtime & Data, Health, Education, Entertainment, Shopping, Other; Salary, Business, Gifts, Other Income) are seeded on **every** start, in every profile, so a fresh database can record transactions immediately.

## Live demo script

Use Swagger UI, or curl with a cookie jar as shown in [API.md](API.md#from-the-command-line-curl) (`$C` holds those curl options).

1. **Sign in.** Either `POST /api/auth/login {"email":"amina@demo.local","password":"Demo12345"}`, or request a code with `POST /api/auth/otp/request` and verify it with `POST /api/auth/otp/verify`. The session is set as HttpOnly cookies, so the other Swagger calls work straight away.
2. **Dashboard.** `GET /api/dashboard` shows income, expenses, net, category totals, budget warnings, and the forecast with its explanation.
3. **Import a CSV.**
   ```bash
   curl "${C[@]}" -F file=@samples/statement-october-2026.csv http://localhost:8080/api/imports/preview
   ```
   Correct any rows, then send them to `POST /api/imports/confirm`. **Repeat both steps:** every row in the second preview is flagged `"Already in your transactions"`, and the confirm call returns `importedCount: 0`.
4. **Import a PDF.** Upload `samples/statement-november-2026.pdf` (5 statement lines; balances are ignored) or `samples/receipt-simba.pdf` (one row taken from the TOTAL line). A scanned PDF or a photo is rejected with **415** and an explanation.
5. **Settle up.** `GET /api/groups` → `GET /api/groups/{id}/balances` → `GET /api/groups/{id}/settlements/suggestions` returns two transfers of 10,000 to Amina. Record each with `POST /api/groups/{id}/settlements`; the balances then read 0 / 0 / 0.

## API overview

| Area | Endpoints |
|---|---|
| Auth (public) | `POST /auth/otp/request`, `POST /auth/otp/verify` (first time also takes `fullName`, `password`, `role`), `POST /auth/login {email, password}`, `POST /auth/refresh` (uses the refresh cookie) |
| Auth (signed in) | `GET /auth/me`, `PUT /auth/me {fullName}`, `POST /auth/logout` (this session), `POST /auth/logout-all` (every device) |
| Health (public) | `GET /actuator/health` |
| Categories | `GET /categories?kind=EXPENSE\|INCOME`, `POST /categories {name, kind}`, `DELETE /categories/{id}` (your own, unused ones only) |
| Transactions | `GET /transactions?from&to&type&currency&categoryId&accountId&recurring`, `POST`, `GET/PUT/DELETE /transactions/{id}`, `POST /transactions/recurring/generate` |
| Import | `POST /imports/preview` (multipart `file`, JSON `{csvContent}`, or `text/plain`), `POST /imports/confirm` |
| Budgets | `GET /budgets?month=YYYY-MM`, `POST /budgets`, `GET/DELETE /budgets/{id}` |
| Dashboard | `GET /dashboard?month=YYYY-MM&currency=RWF` (any signed-in user; always scoped to the caller) |
| Groups | `POST/GET /groups`, `POST/GET /groups/{id}/members`, `POST/GET /groups/{id}/expenses`, `GET /groups/{id}/balances?currency=`, `GET /groups/{id}/settlements/suggestions?currency=`, `POST/GET /groups/{id}/settlements` |

Notes for clients:
- Tokens are never in a response body. Sign-in sets HttpOnly `access_token` and `refresh_token` cookies (signed JWTs) and returns the profile `{userId, email, fullName, role, createdAt}`. Browsers must send `credentials: "include"`; use `GET /auth/me` to find out who is signed in.
- The first `otp/verify` for a new email registers the account. `fullName` and `password` are required (8–72 characters, with a letter and a digit, stored as a BCrypt hash). `role` is optional and defaults to `MEMBER`; any role except `ADMIN` can be chosen.
- Access tokens last 15 minutes. When a call returns 401, call `/auth/refresh` once; each refresh token works only once. If that also fails, sign in again. Cookie-authenticated writes must come from an origin in `CORS_ALLOWED_ORIGINS` (otherwise 403). Scripts may send `Authorization: Bearer` instead.
- `categoryId` on a transaction is optional and defaults to **Other** / **Other Income**. The category must match the transaction type.
- CSV columns: `date,amount[,type,merchant,description]`. Dates may be `YYYY-MM-DD`, `DD/MM/YYYY`, or `14 Nov 2026`. Files can be UTF-8 (with or without a BOM), UTF-16 with a BOM, or Windows-1252, which Excel uses by default.
- When a confirm request omits `skipDuplicates`, it defaults to `true`. Set `allowDuplicate: true` on a row to import a genuine repeat.
- Group expenses, balances, suggestions and settlements take a `currency` (default `RWF`). Each currency is settled on its own.

## Forecast formula

```
projectedTotal = round_half_up(spentSoFar / daysElapsed × daysInMonth)
```
The daily average is kept exact (`averageDailySpend` is reported to two decimals), and only the final total is rounded. Example: spending 10,001 by 10 November gives 30,003. Rounding the average down first would give 30,001. `ForecastCalculatorTests` checks the calculation against known figures.

## Entity relationships

```mermaid
erDiagram
    USERS ||--o{ ACCOUNTS : owns
    USERS ||--o{ CATEGORIES : "creates (null user = shared default)"
    USERS ||--o{ TRANSACTIONS : records
    USERS ||--o{ BUDGETS : sets
    USERS ||--o{ IMPORT_BATCHES : uploads
    USERS ||--o{ AUTH_SESSIONS : "signs in"
    ACCOUNTS ||--o{ TRANSACTIONS : holds
    CATEGORIES ||--o{ TRANSACTIONS : classifies
    CATEGORIES ||--o{ BUDGETS : "limits (null = overall)"
    IMPORT_BATCHES ||--o{ TRANSACTIONS : created
    TRANSACTIONS ||--o{ RECEIPTS : attaches
    EXPENSE_GROUPS ||--o{ GROUP_MEMBERS : has
    USERS ||--o{ GROUP_MEMBERS : joins
    EXPENSE_GROUPS ||--o{ SHARED_EXPENSES : records
    USERS ||--o{ SHARED_EXPENSES : pays
    SHARED_EXPENSES ||--o{ EXPENSE_SHARES : "split into"
    USERS ||--o{ EXPENSE_SHARES : owes
    EXPENSE_GROUPS ||--o{ SETTLEMENTS : settles
    USERS ||--o{ SETTLEMENTS : "pays / receives"
    EMAIL_CHALLENGES }o--|| USERS : "by email"
```

Every transaction stores a SHA-256 `fingerprint` of user, date, amount, currency, type, merchant and description. The import preview and confirm steps both check it to find duplicates.

## Tests

| Class | What it proves |
|---|---|
| `BriefOutcomeTests` | Importing the same statement twice adds nothing. Text-PDF import works, and scanned or image uploads get 415. Settling a three-way RWF 30,000 split leaves 0/0/0. Group balances keep currencies apart. A brand-new member can use categories and open a dashboard whose totals reconcile. |
| `ForecastCalculatorTests` | The forecast matches the formula on known figures, including rounding. |
| `ImportParsingTests` | Statement and receipt PDF parsing, charset detection, the bundled sample files, and image rejection. |
| `DemoDataSeederTests` | The demo seed is complete (5 users, 4 months, 3 groups, every split type, balances sum to zero) and runs only once (inside a rolled-back transaction). |
| `SwaggerBehindProxyTests` | Behind an HTTPS proxy, Swagger calls the same `https` origin, its own requests pass the CORS/CSRF check, and other origins are still refused. |
| `AuthenticationTests` | OTP single use, attempt limits, token rotation, profile, logout, logout on every device, the public health check, and the Swagger security docs. |
