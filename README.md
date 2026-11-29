# AutoFix Workshop — Remediated (Task 3)

The AutoFix Workshop service desk is a Flask + SQLite application. This repository
(`task 3/`) is the **remediated and verified** copy of the Task 2 baseline
(`task 2/`), with all identified access-control vulnerabilities fixed and every
Proof-of-Concept exploit confirmed **blocked with HTTP 403 Forbidden**.

The two Insecure Direct Object Reference (IDOR) flaws from Task 2 — reading and
cancelling another customer's service ticket — are now closed with a reusable,
fail-closed authorization layer.

---

## Directory structure

```
task 3/
├── app/
│   ├── auth.py            # reusable decorators: login_required, roles_required,
│   │                      #   owner_or_403, current_user  (functools.wraps, fail-closed)
│   ├── workshop.py        # patched shipped app (decorators, 401/403 handlers,
│   │                      #   hardened secret key + session cookie)
│   ├── store.py           # data layer incl. ownership-scoped ticket_for() / cancel()
│   └── templates/
│       └── desk.html      # service-desk UI (unchanged)
├── idor-d/
│   ├── vulnerable_app.py  # IDOR demonstration variant, NOW PATCHED
│   └── demonstrate.py     # re-runs the Task 2 PoC exploits -> asserts 403
├── tests/
│   ├── check_roles.py             # workflow test (Customer->Admin->Mechanic)
│   └── test_ticket_permissions.py # 8 data-layer ownership regression tests
├── evidence/
│   └── verification.txt           # Task 2 verification record (baseline)
├── verify_security.py             # ONE-COMMAND security verification suite
├── SECURITY_REPORT.md             # full remediation + re-test report
├── report.md                      # original Task 2 IDOR findings (baseline)
├── requirements.txt
└── .gitignore
```

---

## Setup

Requires Python 3.10+ (tested on 3.13.17) and the packages in `requirements.txt`.

```text
pip install -r requirements.txt
```

On Windows you may use `py -3` in place of `python`.

---

## Running the application

Initialize a fresh data directory (creates `tickets.sqlite`, a strong `session.key`,
and demo accounts):

```text
python app/workshop.py init
```

Serve it (production-style, via `waitress`):

```text
python app/workshop.py
```

Then open `http://127.0.0.1:5000/`. Sign in with an account printed in
`<WORKSHOP_DATA>/demo-accounts.txt` (roles: `admin`, `mechanic`, `customer`).

> `WORKSHOP_DATA` defaults to `/var/lib/workshop`; set the environment variable to
> choose another location, e.g. `WORKSHOP_DATA=./data python app/workshop.py init`.

---

## Verification & PoC re-test (one command)

```text
python verify_security.py
```

This runs three layers and exits `0` only if **all** checks pass:

1. **Shipped app** — vertical (role) access control and unauthenticated access:
   authorized requests return `302`, cross-role requests return `403`, anonymous
   requests return `401`.
2. **Patched IDOR variant** — the original Task 2 PoC exploits are replayed and must
   now be **blocked with `403`** (previously `200`/`302`).
3. **Data-layer regression tests** — 8 ownership-scoping tests.

Run the individual PoC re-test directly:

```text
python idor-d/demonstrate.py
```

Expected output ends with:

```text
VERDICT: PASS - every Task 2 IDOR exploit is now BLOCKED (403); authorized access still returns 200.
```

Run the standalone suites:

```text
python tests/test_ticket_permissions.py   # 8 data-layer tests -> OK
python tests/check_roles.py               # workflow -> PASS
```

---

## Client Security Maintenance Guide

### 1. Enforce the decorators on every new route (by default)

Every protected route **must** carry a decorator from `app/auth.py`. Fail-closed means
a route with *no* decorator is a review failure:

```python
from app import auth

@app.post("/admin/something")
@auth.roles_required("Admin")      # vertical: role gate
def admin_something():
    ...

@app.get("/my-ticket/<int:number>")
@auth.login_required                # horizontal: authenticated + ownership
def my_ticket(number):
    row = store.ticket_for(db(), auth.current_user(), number)
    if row is None:
        abort(403)
    ...
```

Rule of thumb:
- **Public** (login form, home) → no decorator.
- **Any authenticated user** → `@auth.login_required`.
- **Specific role(s)** → `@auth.roles_required("Admin")`, `...("Mechanic", "Admin")`.
- **Owned resource** → `@auth.login_required` **plus** an ownership-scoped data call.

### 2. Server-side ownership checks — never trust the client

Identity, role, and ownership come **only** from server-side state:

- Identity comes from `session["name"]`, set exclusively by the login handler after a
  password-hash check. Never read a user/role from a form field, header, cookie, or
  URL/body ID.
- Role is loaded from the database (`SELECT ... FROM users WHERE name = ?`).
- Object ownership is enforced **inside the SQL** (`WHERE id = ? AND owner = ?`), so an
  unauthorized row is never selected or updated. Treat a zero-row / `None` result as
  `403`, not "silently succeed".

### 3. Secret & session management

- The session-signing key is generated on first run and stored in `session.key`
  (excluded from git). Rotate it on a schedule and after any suspected compromise.
- Keep `SESSION_COOKIE_HTTPONLY=True` and `SESSION_COOKIE_SAMESITE="Strict"`; add
  `SESSION_COOKIE_SECURE=True` **when served over HTTPS**.
- Never hardcode a `SECRET_KEY`. Generate with `secrets.token_hex(32)` or load from a
  secret manager.
- Delete `demo-accounts.txt` (and the `init` seeding step) before production.

### 4. Regression testing before every deployment

Run the full suite and block the release if anything fails:

```text
python verify_security.py
```

Add a negative test for **every new object endpoint** that asserts a *different* user
is denied with `403` (mirroring `idor-d/demonstrate.py` and
`tests/test_ticket_permissions.py`).

---

## Short submission note

Remediated every access-control vulnerability identified in Task 2 and verified the
fixes. Two IDOR flaws (read/cancel another customer's ticket) are closed with a
reusable `functools.wraps` authorization layer (`app/auth.py` + ownership-scoped
`app/store.py`); the shipped app now uses `@roles_required` decorators with `401`/`403`
handlers and a hardened secret/session. `python verify_security.py` re-runs the Task 2
PoC exploits and proves they now fail with **HTTP 403** while authorized access still
works.
