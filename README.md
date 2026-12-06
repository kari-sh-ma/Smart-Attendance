# Smart Attendance Management System

Role-based attendance platform (Flask + MySQL/SQLite) with **rotating QR codes**, **GPS geofencing**,
**live attendance feed**, **analytics dashboard** and **attendance-risk prediction**.

## Features
- **Anti-proxy QR attendance:** the QR code is HMAC-signed and changes every 30 seconds, so screenshots stop working.
- **Geofencing:** the student's GPS location is verified against the classroom (haversine distance).
- **Live class view:** present students appear in real time; teachers can also mark manually.
- **Analytics (Chart.js):** per-student attendance %, class-turnout trend, CSV export.
- **Risk prediction:** combines overall % with the last 5 classes, and tells students how many consecutive classes they need to get back to 75%.
- **Roles:** Admin / Teacher / Student, password hashing, session auth.
- **Deployment ready:** Dockerfile, MySQL support through `DATABASE_URL`, pytest test.

## Run locally
```bash
python -m venv venv && venv\Scripts\activate      # Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
flask --app app init-db        # creates tables + demo data
python app.py                  # http://localhost:5000
```
Demo logins (password `password123`): `teacher@demo.com`, `admin@demo.com`, `asha@demo.com`

**Use on a phone:** put laptop and phone on the same Wi-Fi, then set
`BASE_URL=http://<laptop-ip>:5000` before `python app.py`. The QR code will then open on the phone.
(Browsers only allow GPS on HTTPS or localhost. For real use, deploy on HTTPS, e.g. Render/Railway.)

## Use MySQL
```bash
set DATABASE_URL=mysql+pymysql://root:password@localhost/attendance
```
Create the database first: `CREATE DATABASE attendance;`

## Tech
Python, Flask, SQLAlchemy, MySQL, Flask-Login, HTML/CSS/JS, Chart.js, Docker

## Tests
`pytest -q`

## Ideas to extend
Face recognition (OpenCV), email/WhatsApp alerts for low attendance, REST API + React frontend.

