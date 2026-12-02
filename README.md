# Secure Login System

A beginner-friendly authentication web application built with **Python, Flask, SQLite, and Werkzeug password hashing**.

## Features

- User registration and login with username or email
- Secure salted password hashing (passwords are never stored in plain text)
- Input validation for usernames, email addresses, and passwords
- Parameterized SQL queries to help prevent SQL injection
- Login-protected dashboard and logout
- Session cookie protections (HttpOnly and SameSite)
- CSRF token validation on forms
- Clear success and error messages

## Requirements

- Python 3.9 or later
- pip

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Aigil02/secure-login-system.git
   cd secure-login-system
   ```

2. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

3. Activate it:

   **Windows PowerShell**
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   **macOS/Linux**
   ```bash
   source .venv/bin/activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Set a strong secret key before running the app.

   **Windows PowerShell**
   ```powershell
   $env:SECRET_KEY="replace-with-a-long-random-secret"
   ```

   **macOS/Linux**
   ```bash
   export SECRET_KEY="replace-with-a-long-random-secret"
   ```

6. Start the application:

   ```bash
   python app.py
   ```

7. Open **http://127.0.0.1:5000** in your browser and create an account.

The SQLite database is created automatically when the application starts.

## Project Structure

```
secure-login-system/
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── error.html
└── static/
    └── style.css
```

## Security Notes

- Passwords are stored as salted password hashes.
- SQL statements use placeholders and parameterized values.
- CSRF tokens are checked on form submissions.
- For deployment, use a strong unique `SECRET_KEY`, enable HTTPS, set `COOKIE_SECURE=true`, disable debug mode, and use a production WSGI server.
- This is an educational project and has not been security-audited.
- Optional two-factor authentication (2FA) is not included in this version.

## License

This project is intended for educational use.
