# FastApi-Backend

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Practice%20Scripts-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQLAlchemy-4169E1?logo=postgresql&logoColor=white)

A collection of standalone FastAPI, SQLAlchemy, and Python practice scripts created during coursework. The repository contains three independent single-file APIs (`main.py`, `main1.py`, `userauth.py`), two beginner Python exercise scripts, and an empty `notes.py` file — not a unified production backend service.

---

## File Summary

| File | Description |
|---|---|
| `main.py` | In-memory FastAPI demo with `GET /products` and `POST /login` against hardcoded accounts |
| `main1.py` | FastAPI + SQLAlchemy API targeting PostgreSQL (`studentportal`) with `GET /`, `POST /signup`, `POST /login` |
| `userauth.py` | FastAPI + SQLAlchemy + `psycopg2` API targeting PostgreSQL (`TaskHub2`, auto-created at import time) with `GET /`, `/products`, `/welcome`, `POST /login`, `POST /add_user` |
| `sec913py1.py` | CLI product price filter/sort exercise |
| `sec913py2.py` | Introductory Python basics script (mostly commented) |
| `notes.py` | Empty file (0 bytes) |

---

## Technology Stack

Python 3, FastAPI, Pydantic, Uvicorn, SQLAlchemy, `psycopg2`, PostgreSQL. *(No `requirements.txt` or `pyproject.toml` is present; versions are unpinned.)*

---

## Prerequisites & Setup

```bash
git clone https://github.com/tarunkartikeya/FastApi-Backend.git
cd FastApi-Backend
pip install fastapi uvicorn pydantic sqlalchemy psycopg2-binary
```

Set `DATABASE_URL` before running `userauth.py` (with your own local PostgreSQL database):

```bash
uvicorn main:app --reload       # In-memory demo
# or (requires local PostgreSQL and removing hardcoded fallbacks):
uvicorn userauth:app --reload
```

*(Note: Not executed during this audit; `pydantic`/`sqlalchemy`/`psycopg2` setup and PostgreSQL were not configured.)*

---

## Environment Variables

- `DATABASE_URL` (read in `userauth.py` only, currently with a hardcoded fallback URI).

---

## Testing and Validation

- No automated tests exist.

---

## Known Security Issues and Limitations

1. **Exposed Database Credentials & Demo Passwords:** Hardcoded PostgreSQL connection strings with passwords appear in `main1.py` and `userauth.py`. Hardcoded plaintext demo credentials appear in `main.py` and `userauth.py`. Rotate any reused local passwords.
2. **Plaintext Passwords & Session Leaks:** Passwords are stored and compared in plaintext. Manual `db.close()` calls omit `try/finally` blocks, risking leaked DB sessions on errors.
3. **Permissive CORS:** All three FastAPI scripts configure `allow_origins=["*"]` with `allow_credentials=True`.
4. **Unreachable Error Handling:** `userauth.py:157` places `raise HTTPException(401)` after an unconditional `return`, making it unreachable.
5. **PII & Hygiene:** `sec913py2.py` contains commented student ID/name metadata. `__pycache__/` and `.vscode/settings.json` are committed, and `.gitignore` / `requirements.txt` are missing.

---

## Future Improvements

- Archive or separate coursework practice scripts from portfolio repositories.
- Remove hardcoded database URLs/passwords, hash passwords with Argon2/BCrypt, add `try/finally` or dependency-injected SQLAlchemy sessions, and add `requirements.txt` + `.gitignore`.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (1 commit).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
