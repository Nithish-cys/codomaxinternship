# Module 03 – Web Application Security

A beginner-friendly, local-only learning repository for the Web Application Security module.

## Contents
- `learning-notes.md` – module notes and OWASP Top 10 overview
- `app/app.py` – small Flask demo using secure patterns
- `app/templates/index.html` – simple page
- `tests/test_app.py` – basic checks for the demo
- `reports/vulnerability-report-template.md` – report template
- `requirements.txt` – dependencies

## Setup (Windows PowerShell)
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app/app.py
```
Open `http://127.0.0.1:5000`.

## Run tests
```powershell
pytest -q
```

## What the demo demonstrates
- Parameterized SQLite query
- HTML template autoescaping
- Session cookie security flags (Secure is configurable for HTTPS deployments)
- Basic server-side authentication/authorization example
- Security response headers
- CSRF token pattern is discussed in the notes; for a production app use a maintained framework extension such as Flask-WTF and validate tokens on every state-changing form.

## Important
This is a teaching sample, not a production-ready authentication system. The demo login uses a clearly marked sample account and a salted password hash generated at startup. Do not deploy it publicly or reuse the sample credentials. Test only on localhost or systems where you have explicit permission.
