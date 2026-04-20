# TaskFlow - Task Management Application 🚀

TaskFlow adalah aplikasi manajemen tugas (To-Do List) sederhana yang dibangun dengan arsitektur terpisah antara *Backend* dan *Frontend*. Proyek ini juga dilengkapi dengan implementasi *Software Quality Assurance* (SQA) yang komprehensif, mencakup *Automation Testing* (API, UI, Performance) dan integrasi *Continuous Integration/Continuous Deployment* (CI/CD).

## 🛠️ Teknologi yang Digunakan

**Aplikasi:**
* **Backend:** FastAPI (Python)
* **Frontend:** PHP (Built-in Server) & HTML/CSS/Vanilla JS
* **Database:** SQLite

**Quality Assurance & Testing:**
* **API Testing:** Postman & Newman CLI
* **UI/End-to-End Testing:** Selenium WebDriver & Pytest (menggunakan pola *Page Object Model*)
* **Performance/Load Testing:** Locust
* **CI/CD:** GitHub Actions

---

## 📂 Struktur Direktori

```text
taskflow/
├── .github/
│   └── workflows/
│       └── test.yml                 # Konfigurasi GitHub Actions CI/CD
├── backend/
│   └── main.py                      # Endpoint API FastAPI
├── frontend/
│   ├── index.php                    # Antarmuka Pengguna Utama
│   ├── style.css
│   └── script.js
├── tests/
│   ├── postman/                     # Skrip Newman & Environment
│   ├── selenium/                    # Skrip Pytest & Konfigurasi Selenium
│   │   ├── pages/                   # Page Object Model (POM)
│   │   ├── conftest.py              # Konfigurasi WebDriver
│   │   └── test_frontend.py         # Test Cases UI
│   └── performance/
│       └── locustfile.py            # Skrip Load Testing
├── reports/                         # Folder hasil generate laporan HTML (Newman, Pytest, Locust)
└── README.md

⚙️ Persyaratan Sistem (Prerequisites)

Sebelum menjalankan aplikasi, pastikan Anda telah menginstal:

    Python 3.x (Untuk Backend, Selenium, dan Locust)

    PHP 8.x (Untuk menjalankan Frontend)

    Node.js & npm (Untuk menjalankan Newman)

    Google Chrome/Edge (Untuk pengujian Selenium)

🚀 Cara Menjalankan Aplikasi Lokal

Buka terminal dan navigasikan ke folder utama proyek taskflow.
1. Menjalankan Backend (FastAPI)

Aktifkan virtual environment Python Anda, lalu jalankan server backend:
Bash

# Instalasi dependensi backend (jika belum)
pip install fastapi uvicorn

# Jalankan server (berjalan di port 8000)
cd backend
uvicorn main:app --reload --port 8000

Dokumentasi API (Swagger UI) dapat diakses di: http://127.0.0.1:8000/docs
2. Menjalankan Frontend (PHP)

Buka tab terminal baru, lalu jalankan built-in server PHP:
Bash

# Jalankan server (berjalan di port 8080)
cd frontend
php -S 127.0.0.1:8080

Aplikasi web dapat diakses melalui browser di: http://127.0.0.1:8080
🧪 Cara Menjalankan Pengujian Otomatis

Pastikan server Backend dan Frontend dalam keadaan menyala sebelum menjalankan skrip pengujian di bawah ini. Buka tab terminal baru di root direktori.
1. API Testing (Newman)
Bash

# Instalasi Newman & Reporter HTML (jika belum)
npm install -g newman newman-reporter-htmlextra

# Jalankan tes API
npx newman run tests/postman/TaskFlow_API_Collection.json -e tests/postman/TaskFlow_Local_Environment.json -r cli,htmlextra --reporter-htmlextra-export ./reports/api-test-report.html

2. UI Testing (Selenium & Pytest)
Bash

# Instalasi dependensi testing (jika belum)
pip install pytest pytest-html selenium webdriver-manager

# Jalankan tes UI
cd tests/selenium
pytest test_frontend.py -v --html=../../reports/frontend-test-report.html --self-contained-html

3. Performance Testing (Locust)
Bash

# Instalasi Locust (jika belum)
pip install locust

# Jalankan uji beban (100 users, durasi 60 detik)
cd tests/performance
locust -f locustfile.py --host=[http://127.0.0.1:8000](http://127.0.0.1:8000) --headless --users 100 --spawn-rate 10 --run-time 60s --html=../../reports/performance-report.html

🤖 Continuous Integration (GitHub Actions)

Proyek ini terintegrasi dengan GitHub Actions. Setiap kali kode baru di-push ke branch main, pipeline secara otomatis akan:

    Membangun lingkungan virtual Python dan Node.js.

    Menjalankan server Backend dan Frontend di latar belakang.

    Mengeksekusi pengujian Newman (API) dan Pytest (UI).

    Menyimpan laporan hasil pengujian HTML sebagai Artifacts yang dapat diunduh di tab Actions repositori ini.

Proyek ini dibuat untuk keperluan Laporan Praktikum Automation Testing.