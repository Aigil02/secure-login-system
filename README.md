# Secure Login System

A beginner-friendly authentication web application built with **Python, Flask, SQLite and bcrypt**.

## Project requirements and completed features

- **Registration and login:** Users can create an account with a unique username and sign in.
- **Secure password storage:** Passwords are hashed using bcrypt with a random salt. Plain-text passwords are never stored.
- **Input validation:** Usernames must be 3–30 characters using letters, numbers and underscores. Passwords must be at least 8 characters and fit bcrypt's 72-byte limit.
- **SQL injection prevention:** All database values are passed through parameterized SQL queries.
- **Session management:** Successful login creates a session, the dashboard is protected, and logout clears the session.
- **CSRF protection:** POST forms require a session-bound CSRF token.
- **Brute-force protection:** Five failed login attempts in a 15-minute window trigger a temporary lockout.
- **Feedback:** The application displays success and error messages.

**Optional 2FA:** Two-factor authentication is optional in the project brief and is not implemented in this version.

## Requirements

- Python 3.9+
- pip

## Installation (Windows)

```powershell
git clone https://github.com/Aigil02/secure-login-system.git
cd secure-login-system
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
python app.py
```

Open http://127.0.0.1:5000 in your browser. Register a username and password, log in, view the dashboard, and test logout.

## Installation (macOS/Linux)

```bash
git clone https://github.com/Aigil02/secure-login-system.git
cd secure-login-system
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python app.py
```

## Project structure

```
secure-login-system/
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── templates/
│   ├── base.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   └── error.html
└── static/
    └── style.css
```

## Security notes

- Set a long, random `SECRET_KEY` before deployment. The development fallback in the code is not suitable for production.
- Serve over HTTPS and set `COOKIE_SECURE=true` in production.
- Keep debug mode off and use a production WSGI server.
- This is an educational project, not a security-audited production service. Add email verification, account recovery, 2FA and professional security testing before real-world deployment.

## License

Educational use.
