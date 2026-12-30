# 🏢 Employee Management Mini ERP API  
A lightweight **ERP-style REST API** for managing employees and departments, built using **FastAPI**, **SQLite**, and **SQLAlchemy**.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-API-green)
![SQLite](https://img.shields.io/badge/Database-SQLite-lightgrey)
![License](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 🚀 Features

### 🧩 Employees
- Add new employees  
- View all employees  
- View employee by ID  
- Update employee details  
- Soft-delete employees  
- Filter by:
  - Active / inactive  
  - Department  

### 🏬 Departments
- Create departments  
- View all departments  
- View department by ID  
- Delete department  

### 🛠 Technology Used
- **FastAPI** (Backend API)
- **SQLite** (Database)
- **SQLAlchemy ORM**
- **Pydantic** (Schema validation)
- **Uvicorn** (Server)

---

### 🕒 Attendance
- Employee check-in / check-out
- Worked-hours tracking

## ▶️ Run locally
```bash
pip install -r requirements.txt
uvicorn main:app --reload
```
API docs at http://127.0.0.1:8000/docs

## 📁 Project Structure
FastAPI app (`main.py`), SQLAlchemy models, SQLite database (auto-created, not committed).


