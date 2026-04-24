# Todo App API

A clean, JWT-secured Todo REST API built on Laravel 12. Users register with email + password, verify their email via an OTP code sent through SMTP(mailtrap), then log in to manage their personal todo list.

---

## Stack

| | |
|---|---|
| **PHP** | `^8.2` |
| **Laravel** | `^12.0` |
| **Auth** | JWT via [`tymon/jwt-auth`](https://github.com/tymondesigns/jwt-auth) `^2.3` |
| **Database** | MySQL / MariaDB / PostgreSQL |
| **Queue** | Database driver (`jobs` table) |
| **Mail** | SMTP (Mailtrap recommended for local) |

---

## Architecture

Thin controller → FormRequest → Service (via Interface) → DTO → Model → API Resource — all wrapped by a transaction trait and a uniform response envelope. Single-action service classes, container-bound through `BindServicesProvider`.

```
app/
 ├─ Http/Controllers/{Auth,Todo}
 ├─ Http/Requests/{Auth,Todo}      → validation
 ├─ Http/Resources/{Auth,Todo}     → response shaping
 ├─ Contracts/{Auth,Todo}          → service interfaces
 ├─ Services/{Auth,Todo}           → one handle($request) per action
 ├─ DTOs/{Auth,Todo,System,Logs}   → typed request payloads
 ├─ Models                         → User, Todo, SystemOtp, …
 ├─ Jobs/System                    → OtpJob (queued mail dispatch)
 └─ Mail/System                    → OtpMail
```

Uniform response envelope (success or error):

```json
{
    "trace_id": "uuid-…",
    "text": "OK",
    "response": { … }
}
```

---

## Setup

### 1. Clone & install
```bash
git clone <repo>
cd todo-app
composer install
```

### 2. Environment
```bash
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Edit `.env` — minimum required:

```ini
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=todo_app
DB_USERNAME=root
DB_PASSWORD=

QUEUE_CONNECTION=database
API_PREFIX_NAME=todolist

# Mailtrap (or any SMTP)
MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=<your-mailtrap-username>
MAIL_PASSWORD=<your-mailtrap-password>
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="no-reply@todoapp.test"
```

### 3. Database
```bash
php artisan migrate --seed
```
Seeded test user: `shahrukh.imran@example.com` / `Password@123` (already verified).

### 4. Run
You need **two** terminals — the OTP email is dispatched via the queue.

```bash
# Terminal 1 — API
php artisan serve

# Terminal 2 — queue worker (processes OtpJob → sends email)
php artisan queue:work --queue=system-otp
```

API base URL: `http://localhost:8000/api/todolist`

---

## Endpoints

All routes are prefixed with `/api/todolist`.

### Auth (`/auth`)

| Method | Path | Auth | Body | Purpose |
|---|---|---|---|---|
| POST | `/auth/register`   | — | `name?, email, password, password_confirmation` | Create unverified user, email an OTP |
| POST | `/auth/verify`     | — | `email, otp` | Verify the OTP and activate the account |
| POST | `/auth/resend-otp` | — | `email` | Re-send a fresh OTP (1-min throttle) |
| POST | `/auth/login`      | — | `email, password` | Issue JWT (only if verified) |
| POST | `/auth/logout`     | JWT | — | Invalidate the current JWT |
| GET  | `/auth/user`       | JWT | — | Return the authenticated user |

### Todos (`/todos`) — JWT required

Implemented as `Route::apiResource('todos', TodoController::class)`.

| Method | Path | Body / Query | Purpose |
|---|---|---|---|
| GET    | `/todos`              | `?page=1&search=term` | Paginated list (10/page), search by title |
| POST   | `/todos`              | `title, description` | Create todo |
| GET    | `/todos/{id}`         | — | View `{ title, description }` |
| PUT    | `/todos/{id}`         | `title, description` | Update |
| DELETE | `/todos/{id}`         | — | Delete |

---

### Recommended test order

```
Auth → Register
   ↓ check Mailtrap inbox for the 6-digit OTP
Auth → Verify        (paste OTP into body)
Auth → Login         (token auto-saves to {{access_token}})
Todos → Create Todo  
Todos → List Todos
Todos → Search Todos by name
Todos → View Todo
Todos → Update Todo
Todos → Delete Todo
Auth → Logout
```

The seeded user (`shahrukh.imran@example.com` / `Password@123`) is already verified, so you can skip Register/Verify and go straight to Login if you just want to exercise the Todo endpoints.

---

## Useful commands

```bash
php artisan migrate:fresh --seed           # reset DB and re-seed
php artisan queue:work --queue=system-otp  # process OTP emails
php artisan config:clear                   # after editing .env
php artisan route:list                     # see all registered routes
```

---

## License

MIT.
