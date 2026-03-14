# 🔐 Cyber Forensics Toolkit
### CIRG · CFEMS — Integrated Digital Forensics & Incident Response Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Flask-2.3-green?style=for-the-badge&logo=flask" />
  <img src="https://img.shields.io/badge/PostgreSQL-15-blue?style=for-the-badge&logo=postgresql" />
  <img src="https://img.shields.io/badge/NIST%20SP%20800--61-Compliant-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ACPO-Compliant-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Ghana%20CSA%202020-Aligned-gold?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" />
</p>

---

A two-application integrated platform for **digital forensic evidence management** and **cyber incident report generation**, built for IT security practitioners, SOC analysts, and digital forensics investigators.

Both tools share a single PostgreSQL database (`cfems`) and are designed to work together — CIRG pulls live case and evidence data directly from CFEMS, ensuring every incident report is backed by properly managed forensic evidence.

---

## 🗂️ Applications

| App | Port | Description |
|---|---|---|
| **CFEMS** | `5000` | Cyber Forensic Evidence Management System — chain of custody, case management, evidence hashing |
| **CIRG** | `5001` | Cyber Incident Report Generator — six-step wizard, PDF report output, live CFEMS integration |

---

## 📸 Screenshots

> _See the `/screenshots` folder for full UI previews._

| CFEMS — Evidence Dashboard | CIRG — Incident Wizard | CIRG — PDF Report Output |
|---|---|---|
| ![CFEMS](screenshots/cfems-dashboard.png) | ![CIRG Wizard](screenshots/cirg-wizard.png) | ![PDF](screenshots/cirg-report.png) |

---

## 🔬 CFEMS — Cyber Forensic Evidence Management System

**Port:** `5000` | **Stack:** Flask · PostgreSQL · Flask-Login

CFEMS provides a structured, audit-ready environment for managing digital evidence throughout an investigation or incident lifecycle.

### Key Features
- **Case Management** — Create and track cases with unique reference numbers (`CFEMS-YYYY-0001`)
- **Evidence Register** — Log evidence with SHA-256/MD5 hash values for integrity verification
- **Chain of Custody** — Full audit trail of every access, transfer, and action on each evidence item
- **Evidence Type Classification** — Supports PCAP files, disk images, log files, documents, email exports, and more
- **File Upload** — Attach evidence files directly to records with server-side storage
- **Role-Based Access** — Investigator and admin roles with full audit logging
- **API Endpoints** — RESTful API consumed by CIRG for live evidence pulling

### Compliance Alignment
- **ACPO Good Practice Guide** — Chain of custody and evidence integrity principles
- **ISO/IEC 27037:2012** — Digital evidence identification, collection, and preservation
- **Ghana Cybersecurity Act 2020** — Evidence handling for CSA reporting

---

## 🔐 CIRG — Cyber Incident Report Generator

**Port:** `5001` | **Stack:** Flask · PostgreSQL · ReportLab · Flask-Login

CIRG guides an analyst through a six-step structured incident documentation wizard and generates a professionally formatted, standards-compliant PDF report.

### Key Features
- **Six-Step Wizard** — Detection → Containment → Eradication → Recovery → Lessons Learned → Post-Incident Review
- **Live CFEMS Integration** — Pulls open cases and evidence records from CFEMS in real time; no duplicate data entry
- **PDF Report Generation** — ReportLab-powered reports with organisation branding, incident timeline, and evidence references
- **11 API Endpoints** — RESTful backend for all wizard steps
- **Dark-Themed SPA Frontend** — Single-page application with step navigation
- **Report Archive** — All generated reports stored and retrievable
- **Incident Reference Numbering** — `CIRG-YYYY-0001` format

### Standards Compliance
| Standard | Application |
|---|---|
| **NIST SP 800-61 Rev. 2** | Incident handling lifecycle — all six phases mapped |
| **ACPO Good Practice Guide** | Evidence handling, chain of custody references |
| **Ghana CSA Guidelines (2020)** | Section 34 incident reporting requirements |

---

## 🗄️ Shared Database Architecture

Both applications use a **single shared PostgreSQL database** (`cfems`). This is intentional — it eliminates data silos and allows CIRG to reference actual evidence records from CFEMS directly in incident reports.

```
cfems (PostgreSQL)
├── users              ← shared login across both apps
├── cases              ← CFEMS case records
├── evidence           ← evidence items with hash values
├── custody_log        ← chain of custody audit trail
├── incidents          ← CIRG incident records
├── incident_steps     ← wizard step data
└── reports            ← generated PDF report metadata
```

---

## ⚙️ Quick Start

### Prerequisites
- Python 3.10+
- PostgreSQL 15+
- `pip`

### 1 — Clone the repository
```bash
git clone https://github.com/Alvindag/cyber-forensics-toolkit.git
cd cyber-forensics-toolkit
```

### 2 — Create the PostgreSQL database
```sql
CREATE DATABASE cfems;
CREATE USER cfems_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE cfems TO cfems_user;
```

### 3 — Configure environment variables

Create a `.env` file in **both** `cfems/` and `cirg/` directories:

```env
# cfems/.env
SECRET_KEY=your-secret-key-here
DATABASE_URL=postgresql://cfems_user:your_password@localhost/cfems

# cirg/.env  (same database — shared)
SECRET_KEY=your-secret-key-here
DATABASE_URL=postgresql://cfems_user:your_password@localhost/cfems
```

> ⚠️ **Never commit `.env` files.** They are excluded by `.gitignore`.

### 4 — Install dependencies & initialise CFEMS first

```bash
# CFEMS must start first — it creates all shared DB tables
cd cfems
pip install -r requirements.txt
python app.py
# CFEMS now running on http://localhost:5000
```

### 5 — Start CIRG in a separate terminal

```bash
cd cirg
pip install -r requirements.txt
python app.py
# CIRG now running on http://localhost:5001
```

### 6 — Default login (both applications)
```
Username: admin
Password: admin123
```

> ⚠️ **Change the default password immediately after first login.**

---

## 🗂️ Repository Structure

```
cyber-forensics-toolkit/
│
├── cfems/                     ← CFEMS application
│   ├── app.py                 ← Flask app — routes, models, API
│   ├── requirements.txt
│   ├── templates/             ← Jinja2 HTML templates
│   ├── static/                ← CSS, JS, assets
│   └── README.md              ← CFEMS-specific documentation
│
├── cirg/                      ← CIRG application
│   ├── app.py                 ← Flask app — wizard, PDF generation
│   ├── requirements.txt
│   ├── templates/
│   ├── static/
│   └── README.md              ← CIRG-specific documentation
│
├── docs/                      ← Extended documentation
│   ├── WORKFLOW.md            ← End-to-end operational workflow
│   ├── EVIDENCE_COLLECTION_SOP.md
│   └── API_REFERENCE.md
│
├── screenshots/               ← UI screenshots
├── .gitignore
├── LICENSE
└── README.md                  ← This file
```

---

## 🔄 Operational Workflow

```
Incident Occurs
      ↓
Open CFEMS → Create Case → Log Evidence (with SHA-256 hash)
      ↓
CFEMS assigns: CFEMS-2026-0001 / CFEMS-2026-0001-E001
      ↓
Open CIRG → New Incident Report → Wizard Step 1 (Detection)
      ↓
CIRG pulls open CFEMS cases live → Link evidence to incident
      ↓
Complete all 6 wizard steps
      ↓
Generate PDF Report (NIST · ACPO · Ghana CSA compliant)
      ↓
Submit to Ghana Cyber Security Authority if required
```

---

## 🛡️ Security Notes

- All passwords hashed with `werkzeug.security` (PBKDF2-SHA256)
- `.env` files excluded from version control
- Session management via Flask-Login with secure cookies
- File uploads validated server-side (type + size limits)
- SQL injection prevention via SQLAlchemy ORM parameterised queries
- Rate limiting on authentication endpoints

---

## 📋 Dependencies

### CFEMS
```
flask>=2.3.0
flask-login>=0.6.0
flask-sqlalchemy>=3.0.0
psycopg2-binary>=2.9.0
werkzeug>=2.3.0
python-dotenv>=1.0.0
```

### CIRG (additional)
```
reportlab>=4.0.0
requests>=2.31.0
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. This project was built as a practical cybersecurity portfolio tool — feedback from practitioners is especially valued.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add: your feature description'`)
4. Push to branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 Disclaimer

This toolkit is developed for **legitimate cybersecurity operations, academic research, and professional training purposes only**. It is designed to assist IT security practitioners, SOC analysts, and digital forensics investigators in lawful incident response activities.

The authors do not condone or support any illegal use of this software. Use responsibly and in accordance with applicable laws and regulations in your jurisdiction.

---

## 👤 Author

**Alvin E.J. Dagbui**
IT Officer & Systems Administrator — DAS Plc (Dannex · Ayrton · Starwin)
MSc Digital Forensics & Cybersecurity — GIMPA
Google Cybersecurity Certificate

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/alvin-e-j-dagbui-9b4027a1)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/Alvindag/cyber-forensics-toolkit)

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.
