# Unbound Command Gateway

Unbound Command Gateway is a web-based platform to safely execute shell commands with rule-based validations and admin oversight. It consists of a FastAPI backend and a frontend with HTML templates rendered via Jinja2.

---

Features:

- User Management: Login/register with unique API keys and credits.
- Command Execution: Commands are checked against rules (AUTO_ACCEPT / AUTO_REJECT) before execution.
- Admin Dashboard: Admins can view existing rules and add new ones.
- Command History: Users can track executed or rejected commands with reasons.
- Rule Management: Admins can define regex-based rules to control command execution.
- Starter Rules: Predefined safe and risky command patterns.

---

Tech Stack:

- Python 3.10+
- FastAPI
- SQLAlchemy
- SQLite (database)
- Jinja2 templates for frontend
- Optional: CLI client for command submission

---

Project Structure:

unbound-command-gateway/
├── main.py         # FastAPI backend routes and logic
├── models.py       # SQLAlchemy models & DB initialization
├── client.py       # CLI client to interact with API
├── templates/      # HTML templates (login, dashboard, admin)
│   ├── login.html
│   ├── dashboard.html
│   └── admin.html
├── static/         # optional static files (CSS/JS)
└── requirements.txt

---

Setup:

1. Clone the repository:

git clone https://github.com/yourusername/unbound-command-gateway.git
cd unbound-command-gateway

2. Install dependencies:

pip install -r requirements.txt

3. Run the backend server:

uvicorn main:app --reload

4. Open browser at http://127.0.0.1:8000

---

Usage:

Web Interface:

- Login/Register using a username.
- Submit commands via the dashboard.
- Admins can access /admin/ to add new rules.

CLI Client:

python client.py --key YOUR_API_KEY submit "ls -la"
python client.py --key YOUR_API_KEY credits
python client.py --key YOUR_API_KEY history

---

Database:

- users: stores users, API keys, roles, and credits.
- commands: stores submitted commands, status, reason, and timestamp.
- rules: stores regex-based rules controlling command execution.

---

Admin Access:

- Default admin is created on first run.
- API key is printed in the console.
- Admins can add/manage rules via the web interface.

---

License:

MIT License
