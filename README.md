# Attendly - Smart QR-Based Attendance Management System

Attendly is a web-based attendance management system designed to simplify classroom attendance through QR code verification.
 
Developed as a collaborative project, Attendly provides dedicated teacher and student portals with attendance management, session tracking and subject-wise attendance insights.

**Live Demo:** https://attendly-id.onrender.com/

## Features

### Teacher Portal
- Dedicated teacher dashboard.
- Class and subject management.
- Create QR-based attendance sessions.
- Configure attendance session duration.
- Manually mark students Present or Absent.
- View attendance records and reports.
- Access control for teacher-specific records.

### Student Portal
- Dedicated student dashboard.
- Scan QR codes to mark attendance.
- View overall and subject-wise attendance.
- Track Present and Absent records.
- Monitor attendance shortage against the 75% requirement.
- Calculate how many consecutive classes are needed to reach 75%.
- Logout restriction during active attendance sessions.

### Additional Features
- Light and Dark modes.
- Time-limited QR codes with automatic rotation.
- Authentication and password protection.
- Login attempt protection.
- Password reset functionality.
- CSRF protection and security headers.
## Application Screenshots

### Homepage
![Attendly Homepage LightMode](static/screenshots/homepage-lightmode.png)
![Attendly Homepage DarkMode](static/screenshots/homepage-darkmode.png)

### Teacher Dashboard
![Teacher Dashboard](static/screenshots/teacher-dashboard.png)

### QR Attendance Sessions
![QR Attendance](static/screenshots/qr-session.png)

### Student Dashboard
![Student Dashboard](static/screenshots/student-dashboard.png)

### Attendance Reports
![Attendance](static/screenshots/attendance.png)
## Technology Stack

| Category | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | PostgreSQL |
| Database Hosting | Supabase |
| QR Generation | Python qrcode |
| Database Connectivity | Psycopg 3 |
| Connection Pooling | psycopg_pool |
| Deployment | Render |
| Application Server | Gunicorn |

## How It Works

1. Teachers log in to their faculty portal.
2. Teachers create classes and subjects.
3. Teachers start an attendance session.
4. Attendly generates a QR code for the session.
5. Students log in and scan the QR code.
6. Attendance is recorded in the database.
7. Teachers and students can view relevant attendance information through their dashboards.

## Security

Attendly incorporates several application security measures:

- Password hashing.
- Login attempt tracking and account lockout.
- CSRF protection.
- Security headers.
- Content Security Policy.
- Session-based authentication.
- Teacher-specific data access.


## Project Structure

```text
attendly/
│
├── app.py
├── config.py
├── database.py
├── requirements.txt
│
├── templates/
│
├── static/
│
├── tests/
│
├── legacy/
│
├── check_db.py
├── check_roles.py
└── create_teacher.py
```

## Team

Developed collaboratively by:

- Sahajpreet Kaur
- Jaspreet Singh
- Ramandeep Singh

## Project Links

- **GitHub Repository:** https://github.com/sahajcodes/attendly
- **Live Application:** https://attendly-id.onrender.com/

---

Developed as a practical project to explore full-stack web development, database management, authentication, application security and deployment.