# 🏥 Clinic Pro — Appointment Booking System

**A clinic management system that replaces paper appointments and scattered patient records with one dashboard — from patient registration to invoice generation.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔐 **Secure Authentication** | Role-based access control (Admin, Doctor, Secretary) with SHA-256 password hashing |
| 📊 **BI Dashboard** | Real-time analytics with revenue trends, cancellation rates, and doctor performance charts |
| 🩺 **Doctor Console** | Dedicated view for doctors to manage consultations, diagnoses, and prescriptions |
| 📅 **Smart Booking** | Appointment scheduling with automatic double-booking prevention |
| 👥 **Patient Management** | Complete patient registry with search and filtering |
| 💊 **Prescription System** | Digital prescription generation linked to consultations |
| 💰 **Auto-Invoicing** | Automatic invoice creation when consultations are completed |

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Streamlit, Plotly Express |
| **Backend** | Python 3.10+ |
| **Database** | MySQL 8.0+ |
| **Auth** | SHA-256 hashing |
| **Styling** | Custom CSS, Inter font |

## 🚀 Quick Start

**Prerequisites:** Python 3.10+, MySQL 8.0+, pip

```bash
# 1. Clone the repository
git clone https://github.com/7efnawi/Appointment-Booking-System.git
cd Appointment-Booking-System

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set up the database
mysql -u root -p < ClinicDB.sql

# 4. Launch the application
streamlit run app.py
```

### Default Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | `admin` | `admin123` |

> ⚠️ Change the default admin password after first login. Create Doctor and Secretary users through the Admin → Users panel.

## 📁 Project Structure

```
Appointment-Booking-System/
├── app.py              # Main Streamlit application
├── ClinicDB.sql        # Database schema
├── requirements.txt    # Python dependencies
├── DOCS.md             # Full system documentation
└── screenshots/        # Application screenshots
```

## 📖 Documentation

For detailed system documentation, workflows, and architecture, see **[DOCS.md](DOCS.md)**.
