# Customer Segmentation & Analytics Platform

A premium full-stack customer analytics dashboard that segments customers based on demographics and behavioral patterns using Machine Learning (K-Means clustering & PCA). Built using React, Tailwind CSS, Python Flask, SQLAlchemy, scikit-learn, and SQLite/PostgreSQL/MySQL.

---

## Folder Structure

```text
customer-segmentation-platform/
├── backend/
│   ├── .venv/                  # Python Virtual Environment
│   ├── app.py                  # Flask REST API server (Endpoints, Auth gates, PDF/CSV Exports)
│   ├── auth.py                 # Authentication helpers & role-based middleware
│   ├── database.py             # SQLAlchemy engine & SQLite seeding defaults
│   ├── generate_mock_data.py   # Utility script to generate a synthetic customer CSV
│   ├── ml_module.py            # Machine Learning engine (K-Means, Elbow Method, PCA)
│   ├── models.py               # Database schemas (Users, Customers, Segments, AuditLogs)
│   ├── requirements.txt        # Backend dependencies
│   ├── seed_customers.py       # ML Pipeline seeding script for local environment
│   ├── test_ml.py              # ML Module unit test suite
│   └── platform.db             # Local SQLite database (auto-generated)
├── frontend/
│   ├── public/                 # Static assets
│   ├── src/
│   │   ├── assets/             # Brand logos & graphics
│   │   ├── views/
│   │   │   ├── Admin.jsx       # Admin Panel (Re-clustering, audit log records)
│   │   │   ├── CustomerProfile.jsx # Detail view (Demographics, behavioral graphs, business strategy recommendations)
│   │   │   ├── Customers.jsx   # List view (Search, pagination, segment/gender/location filters)
│   │   │   ├── Dashboard.jsx   # Interactive charts (PCA 2D, Pie distribution, Revenue bar chart)
│   │   │   ├── Layout.jsx      # Navigation sidebar, theme toggles, user profiling container
│   │   │   ├── Login.jsx       # JWT authentication login page
│   │   │   ├── Register.jsx    # User registration screen
│   │   │   └── Upload.jsx      # Drag-and-drop CSV/Excel uploader
│   │   ├── App.css
│   │   ├── App.jsx             # Main Router and Theme Context
│   │   ├── index.css           # Custom CSS layer styles (glassmorphism details)
│   │   └── main.jsx            # React mounting hook
│   ├── postcss.config.js       # CSS processor setup
│   ├── tailwind.config.js      # Custom theme palettes
│   ├── vite.config.js          # Vite configuration with API Proxy setup
│   └── package.json            # Node project requirements
└── README.md                   # Setup and instruction manual
```

---

## Tech Stack

- **Frontend**: React (v19), Tailwind CSS (v3), Recharts, Axios, Lucide Icons, Vite.
- **Backend**: Python (3.10+), Flask, Flask-Cors, Flask-JWT-Extended, SQLAlchemy.
- **Machine Learning**: Scikit-Learn (K-Means Clustering, PCA Dimensionality Reduction), Pandas, NumPy.
- **Database**: SQLite (local development), extensible to PostgreSQL / MySQL via SQLAlchemy connection string.

---

## Core REST APIs

### Auth Endpoints
- `POST /api/auth/register` - Register a new User or Admin.
- `POST /api/auth/login` - Authenticate user credentials, return JWT and user info.
- `GET /api/auth/me` - Fetch authenticated user info from JWT header.

### Customer Management APIs
- `GET /api/customers` - Fetch paginated, filterable customer list.
- `POST /api/customers` - Add a new customer profile manually (auto-added to "New Customers").
- `GET /api/customers/<id>` - Fetch a single customer's profile details.
- `PUT /api/customers/<id>` - Modify a customer's demographic or behavioral values.
- `DELETE /api/customers/<id>` - Remove a customer record from the database.

### Segmentation & Dashboard APIs
- `POST /api/upload` - Upload a CSV/Excel dataset, wipe database, run K-Means, and save assignments.
- `POST /api/admin/recluster` - Re-cluster all customers in database with manual choice of K clusters (Admin only).
- `GET /api/segments` - Retrieve all available segments and customer counts.
- `GET /api/dashboard/stats` - Fetch aggregate platform KPI metrics.
- `GET /api/analytics/charts` - Fetch chart coordinates (PCA scatter, distribution, revenue, comparisons).
- `GET /api/admin/logs` - Fetch system audit trail records (Admin only).

### Export APIs
- `GET /api/reports/export/csv` - Export structured dataset with segment labels.
- `GET /api/reports/export/pdf` - Export formatted PDF Executive Analytics report.

---

## Setup & Running Instructions

### 1. Backend Setup

1. Open a terminal and navigate to the `backend` folder:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   - **Windows**:
     ```bash
     python -m venv .venv
     .\.venv\Scripts\activate
     ```
   - **macOS/Linux**:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Seed the database with K-Means generated clusters from mock data:
   ```bash
   python seed_customers.py
   ```
5. Run the Flask development server:
   ```bash
   python app.py
   ```
   *The server runs at `http://localhost:5000` by default.*

### 2. Frontend Setup

1. Open a second terminal and navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```
2. Install the node packages:
   ```bash
   npm install
   ```
3. Start the Vite dev server:
   ```bash
   npm run dev
   ```
   *The application opens at `http://localhost:5173`. Development server routes `/api` requests to the Flask server (`http://localhost:5000`) automatically.*

---

## DB Integration: MySQL or PostgreSQL Setup

SQLAlchemy makes swapping the database simple. Follow these steps to connect MySQL or PostgreSQL:

### A. Install Driver Package
Activate the backend virtual environment (`.venv`) and install the appropriate database driver:
- **For PostgreSQL**:
  ```bash
  pip install psycopg2-binary
  ```
- **For MySQL**:
  ```bash
  pip install pymysql
  ```

### B. Update Database URL
Set the `DATABASE_URL` environment variable before running the Flask application, or modify `backend/database.py` to point to your connection string.

- **PostgreSQL Format**:
  ```bash
  # Windows PowerShell:
  $env:DATABASE_URL="postgresql://username:password@localhost:5432/db_name"
  
  # Linux / macOS:
  export DATABASE_URL="postgresql://username:password@localhost:5432/db_name"
  ```
- **MySQL Format**:
  ```bash
  # Windows PowerShell:
  $env:DATABASE_URL="mysql+pymysql://username:password@localhost:3306/db_name"
  
  # Linux / macOS:
  export DATABASE_URL="mysql+pymysql://username:password@localhost:3306/db_name"
  ```

Once set, running `seed_customers.py` or launching `app.py` will automatically create the database tables in your MySQL/PostgreSQL server and import seed data.
