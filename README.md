# FastAPI + MySQL CRUD API

A clean and structured backend project demonstrating how to build a RESTful CRUD API using **FastAPI** and **MySQL** with **SQLAlchemy ORM**.

This project is designed to help beginners understand proper backend structure while keeping the implementation production-ready and scalable.

---

## Features

- FastAPI application setup
- MySQL database integration
- SQLAlchemy ORM configuration
- Full CRUD operations
- Pydantic request/response validation
- Modular folder structure

---

## Tech Stack

- Python 3.10+
- FastAPI
- MySQL
- SQLAlchemy
- Pydantic
- Uvicorn
- PyMySQL

---

## Project Structure

```
.
├── main.py
├── mysql/
│   ├── model.py
│   ├── mysql.py
│   └── schema.py
├── requirements.txt
└── README.md
```

---

## Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/ssayan9k/fastapi-mysql-crud.git
cd fastapi-mysql-crud
```

### Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Linux / Mac**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure MySQL Database

Update the database connection URL inside your database configuration file:

```python
DATABASE_URL = "mysql+pymysql://username:password@host:port/database_name"
```

Example:

```python
DATABASE_URL = "mysql+pymysql://root:password@localhost:3306/testdb"
```

Make sure:
- MySQL server is running
- Database is created beforehand

---

## Run the Application

```bash
uvicorn main:app --reload
```

The API will run at:

```
http://127.0.0.1:8000
```

---

## API Documentation

Interactive Swagger UI:

```
http://127.0.0.1:8000/docs
```

ReDoc Documentation:

```
http://127.0.0.1:8000/redoc
```

---

## Example API Endpoints

| Method | Endpoint        | Description        |
|--------|----------------|--------------------|
| POST   | /items         | Create a new item  |
| GET    | /items         | Get all items      |
| GET    | /items/{id}    | Get item by ID     |
| PUT    | /items/        | Update item        |
| DELETE | /items/        | Delete item        |

---

## Learning Objectives

This project helps you understand:

- How FastAPI connects to MySQL
- How SQLAlchemy ORM works
- How to structure backend projects properly
- How to implement clean CRUD operations
- How to test APIs using Swagger UI

---

## Related Tutorial

YouTube Tutorial: https://youtu.be/L_NykzivZuo

---

## Author

Sayan Sarkar  
Backend & AI Development
