# FastAPI Auth Service (RS256)

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.x-D71F00?logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![JWT](https://img.shields.io/badge/JWT-RS256-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)

FastAPI authentication service with `bcrypt` password hashing, asymmetric JWT (`RS256`) signing and verification, admin-only user creation, and SQLite persistence via SQLAlchemy.

## Architecture & Flow

```text
                ┌──────────────────────────┐
                │   FastAPI (main.py)      │
                │   HTTPBearer + RS256     │
                └────┬───────────────┬─────┘
     sign / verify   │               │  ORM / session
                     ▼               ▼
             RSA / RSA.pub   database.py + users_table.py
                                     │
                                     ▼
                                users.sqlite
