# Student Performance Analyzer

A full-stack web application designed to manage student academic records, calculate academic performance, and visualize student results through an interactive dashboard.

## Project Overview

The Student Performance Analyzer helps manage student records and analyze academic performance across multiple subjects. It provides automated grade calculation, pass/fail classification, performance summaries, and interactive data visualizations.

The application combines a Python-based FastAPI backend with a responsive frontend and an SQLite database.

## Features

- Add, view, update, and delete student records.
- Automatically calculate total marks and percentages.
- Assign grades based on percentage.
- Automatically classify students as PASS or FAIL.
- Display total students, average performance, and pass/fail statistics.
- Visualize grade distribution and subject averages.
- Search students by name or ID.
- Filter records by grade and result.
- Sort student records by performance or name.
- Validate marks before saving records.

## Technology Stack

**Backend**
- Python
- FastAPI
- SQLite
- Pandas

**Frontend**
- HTML5
- CSS3
- JavaScript
- Chart.js

**Tools**
- Visual Studio Code
- Git
- GitHub

## Project Structure

```text
student-performance-analyzer/
│
├── backend/
│   ├── main.py
│   ├── api.py
│   ├── database.py
│   ├── import_excel.py
│   ├── view_students.py
│   ├── analytics.py
│   └── charts.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── student_performance_dummy_data.xlsx
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd student-performance-analyzer
```

### 2. Install dependencies

```bash
pip install fastapi uvicorn pandas openpyxl matplotlib
```

### 3. Initialize the database

If the database has not been created yet, run:

```bash
python -m backend.import_excel
```

### 4. Start the backend

```bash
python -m uvicorn backend.api:app --host 127.0.0.1 --port 8001 --reload
```

### 5. Open the frontend

Open `frontend/index.html` using the VS Code Live Server extension.

Backend API:

`http://127.0.0.1:8001`

API documentation:

`http://127.0.0.1:8001/docs`

## Academic Purpose

This project was developed as a practical full-stack development project to strengthen skills in Python programming, REST API development, database management, frontend development, and data visualization.

## Future Improvements

- User authentication and role-based access.
- Student performance prediction using machine learning.
- Exportable academic reports.
- Advanced analytics and predictive dashboards.

## Author

**Sumaya Irum**

Data Science Researcher | Machine Learning | Explainable & Fair AI

GitHub: Add your GitHub profile URL

LinkedIn: Add your LinkedIn profile URL
