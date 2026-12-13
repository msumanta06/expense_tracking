# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spendly is a Flask expense tracker built step by step, like a tutorial. Most features are placeholders: route stubs return strings such as "coming in Step N", and those step numbers set the planned build order. When you implement a step, replace its stub in place rather than adding a parallel route.

## Commands

The project uses a Python virtual environment in `venv/` and runs on Windows:

```bash
python -m venv venv
venv\Scripts\activate            # PowerShell/cmd; Git Bash: source venv/Scripts/activate
pip install -r requirements.txt
python app.py                    # dev server, debug mode, http://localhost:5001
```

Tests use pytest with pytest-flask. None exist yet.

```bash
pytest                                   # all tests
pytest tests/test_auth.py::test_login    # a single test
```

pytest-flask needs an `app` fixture in `conftest.py` that returns the Flask app.

## Architecture

- **`app.py`** holds the Flask app and all routes in one module; there are no blueprints. Port 5001 is hard-coded in `app.run`.
- **`database/db.py`** is a stub for Step 1. It should provide `get_db()` (a SQLite connection to `expense_tracker.db` with `row_factory` set and `PRAGMA foreign_keys` on), `init_db()` (`CREATE TABLE IF NOT EXISTS …`) and `seed_db()` (sample data). Queries are raw SQL through `sqlite3`, with no ORM. `expense_tracker.db` is gitignored.
- **Templates** use Jinja inheritance from `templates/base.html`, which provides the `title`, `head`, `content` and `scripts` blocks plus the shared nav and footer. Links use `url_for(...)` with the view function names, so keep those names stable: `landing`, `login`, `register`, `logout`, `profile`, `add_expense`, `edit_expense`, `delete_expense`.
- **Auth templates** (`login.html`, `register.html`) already render an `{{ error }}` variable and submit `method="POST"`. The `/login` and `/register` routes accept only GET so far, and form submits return 405 until the routes take `methods=["GET", "POST"]`. Werkzeug is listed in the requirements for password hashing.
- **Static files:** all styling lives in `static/css/style.css`. It uses CSS custom properties such as `--font-body` and `--font-display`, with DM Sans and DM Serif Display loaded from Google Fonts. `static/js/main.js` is an empty placeholder. There is no frontend build step.
- The UI copy targets rupees (₹): "Track every rupee."
