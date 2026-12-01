# Student Placement Management System

A web-based Student Placement Management System designed to simplify and organize campus placement activities. The platform provides separate portals for students and administrators to manage student information, company recruitment, job applications, interviews, and placement results.

## Features

### Student Portal
- Student registration and login
- Student dashboard
- Browse available job opportunities
- Apply for eligible jobs
- Track job applications
- View interview schedules
- Manage personal skills
- View recommended job opportunities

### Admin Portal
- Secure admin login
- Admin dashboard with placement statistics
- Manage company information
- Create and manage job postings
- Review student applications
- Schedule and manage interviews
- Manage student skills
- Update placement results
- View placement reports
- Placement optimization dashboard

### Placement Intelligence
- Job matching based on eligibility criteria
- CGPA and active backlog analysis
- Skill matching and skill-gap analysis
- Student ranking
- Placement statistics
- Job recommendation support

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS |
| Database | MySQL |
| Database Connectivity | MySQL Connector |
| Authentication | Flask Sessions |
| Password Security | Werkzeug Password Hashing |

## Project Structure

```text
StudentPlacementSystem/
│
├── app.py
├── placement_intelligence.py
├── advanced_algorithms.py
├── requirements.txt
├── README.md
│
├── static/
│   └── css/
│       ├── style.css
│       └── premium.css
│
└── templates/
    ├── admin_dashboard.html
    ├── admin_login.html
    ├── companies.html
    ├── dashboard.html
    ├── jobs.html
    ├── login.html
    └── register.html
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shubham01107/StudentPlacementSystem.git
cd StudentPlacementSystem
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure MySQL Database

- Install and start MySQL Server.
- Create the database named `placementmanagement`.
- Create the database tables required by the application.
- Configure your database connection using environment variables.

**Note:** A database schema or SQL export is not currently included in this repository.

### 5. Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## Application Modules

- Student Registration and Authentication
- Student Dashboard
- Company Management
- Job Posting Management
- Job Application Tracking
- Interview Management
- Skills Management
- Placement Results
- Placement Reports
- Placement Intelligence and Optimization

## Future Scope

- Resume upload and analysis
- Email notifications for placement updates
- Advanced analytics and reporting
- Improved job recommendation mechanisms
- Integration with external recruitment platforms

## Author

**Shubham Gautam**

B.Tech – Computer Science and Engineering (AI & ML)

## Repository

[StudentPlacementSystem – GitHub](https://github.com/Shubham01107/StudentPlacementSystem)

---

*Developed as an academic project to streamline campus placement management and recruitment activities.*
