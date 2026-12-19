🛡️ PauseShield

A Deception-First, Behavioral Antivirus with "Freeze, Don't Delete" Containment

📖 Overview

Traditional signature-based antivirus software relies on massive databases of known malware hashes, leaving systems vulnerable to zero-day threats and frequently frustrating users with false positives that permanently delete safe files.

PauseShield takes a zero-signature, behavioral approach. Instead of checking what a file is, PauseShield traps what a process does using invisible decoy ("canary") files, real-time Shannon entropy analysis, and burst-speed monitoring. When suspicious activity is detected, PauseShield freezes (suspends) the offending process rather than deleting it—giving the user full control to either Kill & Quarantine or Whitelist & Resume from a live web dashboard.

Academic Context: Developed as part of 25MCC7P221 — Agile Software Development Project (MCA / M.Sc. Computer Science) using Scrum, Kanban, XP (TDD, Pair Programming), and FDD practices.

✨ Key Features

🪤 Invisible Canary (Bait) Files: Automatically plants hidden decoy files (e.g., .00_wallet_backup.txt, .env.canary) in monitored directories. Any process attempting to read, modify, or rename them triggers an immediate high-priority alert.

📊 Real-Time Shannon Entropy & Speed Detection: Calculates file randomness (entropy) and tracks rapid file-modification bursts in rolling time windows to catch ransomware-like encryption without needing virus signatures.

❄️ "Freeze, Don't Delete" Containment: Suspends suspicious processes in place (using OS process signals via psutil) instead of destroying files, eliminating accidental data loss from false positives.

🖥️ Live Security Dashboard: A React-based web interface displaying real-time threat alerts, process metadata (PID, parent process, touched files), risk scores, and one-click Kill or Whitelist & Resume controls.

🔐 Role-Based Access Control (RBAC): Supports Admin (full containment & whitelist control) and Analyst (read-only alert monitoring and report export) roles.

🧪 Built-In Safe Threat Simulator: Includes a harmless, sandboxed "Red Team Simulator" restricted to a dummy vault folder so evaluators and users can safely test and demonstrate ransomware detection live.

🐳 Sandboxed Docker Deployment: Containerized with a dedicated /app/sandbox_vault directory for reproducible local execution and live cloud hosting.

🏗️ System Architecture

+-----------------------------------------------------------------------+
|                         React Frontend (UI)                           |
|   Live Alert Feed  |  Process Controls (Kill/Resume)  |  Simulator    |
+-----------------------------------+-----------------------------------+
                                    | REST API (JWT Auth)
+-----------------------------------v-----------------------------------+
|                     Django + DRF Backend Server                       |
|  Auth & RBAC  |  Alert & Whitelist API  |  Safe Simulator Controller  |
+------------------+---------------------------------+------------------+
                   | ORM                             | IPC / Signals
+------------------v------------------+   +----------v------------------+
|           MySQL 8.0 Database        |   |   Python Monitor Daemon     |
|  Users | Canaries | Alerts | Logs   |   |  watchdog + Entropy + psutil|
+-------------------------------------+   +----------+------------------+
                                                     | Watches
                                          +----------v------------------+
                                          |     /app/sandbox_vault      |
                                          |  Dummy Files + Canary Traps |
                                          +-----------------------------+

🛠️ Tech Stack

Layer               Technologies

Frontend            React.js (HTML5, CSS3, JavaScript ES6+), Axios, Chart.js

Backend             Python 3.11+, Django, Django REST Framework (DRF), SimpleJWT

Monitoring Engine   watchdog (filesystem events), psutil (process suspend/resume/kill), math (Shannon entropy)

Database            MySQL 8.0 (mysqlclient / PyMySQL)

Testing & CI/CD     pytest / Django TestCase, GitHub Actions

Containerization    Docker, Docker Compose


📂 Project Structure

PauseShield/
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions: linting, tests, Docker build
├── backend/
│   ├── pauseshield_core/          # Django project settings & root URLs
│   ├── monitor/                   # Watchdog daemon, entropy calculator, psutil controller
│   ├── api/                       # DRF views, serializers, RBAC permissions, simulator
│   ├── tests/                     # Unit (TDD) & integration tests
│   ├── manage.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/            # AlertCard, RiskChart, ProcessModal, SimulatorPanel
│   │   ├── pages/                 # Login, Dashboard, Whitelist, AuditLogs
│   │   ├── services/              # Axios API client
│   │   ├── App.js
│   │   └── index.css
│   ├── package.json
│   └── Dockerfile
├── sandbox_vault/                 # Monitored dummy folder for safe testing & demos
├── docker-compose.yml             # Orchestrates React, Django, and MySQL
├── .env.example                   # Environment variable template
└── README.md

🚀 Getting Started (Local Development)

Prerequisites

Python 3.11+
Node.js 18+ & npm
MySQL 8.0+
Docker & Docker Compose (optional, for containerized setup)

1. Clone the Repository
git clone https://github.com/<your-username>/PauseShield.git
cd PauseShield

2. Configure Environment Variables
Copy the example environment file and update it with your local MySQL credentials and secret key:

**cp .env.example .env**

Example .env variables:
DEBUG=True
SECRET_KEY=your-django-secret-key
DB_NAME=pauseshield_db
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=127.0.0.1
DB_PORT=3306
MONITOR_TARGET_DIR=./sandbox_vault

3. Backend Setup (Django + MySQL)

cd backend
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt

# Apply database migrations & create an admin user
python manage.py migrate
python manage.py createsuperuser

# Start the Django server
python manage.py runserver

4. Frontend Setup (React)

Open a new terminal window:

cd frontend
npm install
npm start

The React dashboard will be available at http://localhost:3000 and the Django API at http://localhost:8000/api/.

🐳 Running with Docker Compose

To run the entire stack (React + Django + MySQL + Sandboxed Vault) with a single command:

docker-compose up --build

Frontend Dashboard: http://localhost:3000

Backend API: http://localhost:8000

MySQL Database: Port 3306 (internal network)

To stop and clean up containers:

docker-compose down

🧪 Safe Demo Mode (Testing Without Real Malware)

PauseShield includes a built-in Safe Threat Simulator restricted strictly to /sandbox_vault:

Log into the React dashboard as an Admin.

Click "Plant Canaries" to generate hidden decoy files inside sandbox_vault/.

Click "Run Safe Ransomware Simulator" — this spawns a harmless Python child process that rapidly scrambles dummy .txt files inside the vault.

Watch PauseShield detect the high-entropy burst and canary hit, freeze the simulator process, and surface a real-time alert on the dashboard.

Test both containment actions: click Kill & Quarantine or Whitelist & Resume.

🔌 Core API Endpoints

Method            Endpoint            Role                        Description

POST          /api/auth/login/        Public                Obtain JWT access & refresh tokens

GET              /api/alerts/     Admin, Analyst       List all behavioral threat alerts & risk scores

POST      /api/alerts/<id>/kill/       Admin             Terminate a frozen process and log incident

POST     /api/alerts/<id>/resume/      Admin              Whitelist process and resume execution

GET/POST      /api/canaries/           Admin              View or regenerate hidden canary files

POST       /api/simulator/run/         Admin        Trigger the safe ransomware simulation in the vault

GET       /api/reports/export/    Admin, Analyst             Export incident & audit logs as CSV

✅ Testing & CI/CD

Automated tests cover Shannon entropy math (TDD), burst-speed thresholds, RBAC permissions, and API endpoints.

Run backend tests locally:

cd backend
python manage.py test

Every push and pull request to main triggers the GitHub Actions pipeline (.github/workflows/ci.yml), which runs code linting, spins up a MySQL test service, executes the Django test suite, and verifies the Docker build.

🔄 Agile Development & Team

Built over 15 weeks (3 Sprints) following the 25MCC7P221 Agile framework:

Sprint 1: Role-based Auth (JWT), MySQL schema, Canary generator, watchdog monitor, GitHub Actions CI.

Sprint 2: Shannon Entropy & Risk Scorer (TDD), psutil Freeze/Resume/Kill controller.

Sprint 3: React Live Dashboard, Whitelist Manager, Safe Threat Simulator, Docker & Cloud Deployment.

⚠️ Security & Ethical Disclaimer

PauseShield is an educational and defensive cybersecurity project. The built-in threat simulator operates exclusively on dummy files inside the isolated sandbox_vault directory and does not contain real malware. Never commit .env files, database credentials, or JWT secrets to version control.

📄 License

This project is licensed under the MIT License — see the LICENSE file for details.
