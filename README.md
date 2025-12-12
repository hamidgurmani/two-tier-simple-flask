
#Two-tier Simple Flask (developer-only files)

Overview
- Small Flask web app that uses MySQL to store messages.
- Backend: Flask API (app.py).
- Template: simple HTML page (templates/index.html) posts messages to the API.
- DB init SQL provided.

Run (local / dev)
1. Install Python 3.9+ and virtualenv (optional).
2. Create venv and install:
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
3. Start a local MySQL server and create a database (or use docker mysql).
   Use env vars below to point to your DB.
4. Run:
   export MYSQL_HOST=127.0.0.1
   export MYSQL_USER=root
   export MYSQL_PASSWORD=root
   export MYSQL_DB=project1
   python app.py
5. Open http://localhost:5000

Important env variables (defaults)
- MYSQL_HOST (default: localhost)
- MYSQL_USER (default: root)
- MYSQL_PASSWORD (default: root)
- MYSQL_DB (default: project1)

