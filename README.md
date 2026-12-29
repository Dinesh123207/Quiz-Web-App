<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="Quiz-Web-App — Project Banner" />
</p>

# Quiz Web Application (Django)

## Detailed Summary

Full-stack quiz web application built with **Django 3.0.8**, featuring user authentication (`authentication/`, `django-allauth`), crispy-forms UI, quiz creation/attempt management (`quiz/`, `QuizUp/`), SQLite local database (`db.sqlite3`), and Heroku deployment config (`Procfile`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  USER["Browser Client"] --> DJ["Django Server (manage.py / QuizUp)"]
  DJ --> AUTH["Authentication (django-allauth / authentication/)"]
  DJ --> QUIZ["Quiz Engine (quiz/)"]
  DJ --> DB["SQLite / PostgreSQL (db.sqlite3)"]
  DJ --> TPL["HTML Templates (templates/)"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. User signs up / logs in via django-allauth"] --> B["2. Browses available quizzes"]
  B --> C["3. Submits quiz answers via Django forms"]
  C --> D["4. Backend scores attempt & persists result in database"]
  D --> E["5. Renders score summary via Django templates"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Python, Django 3.0.8, `django-allauth`, `django-crispy-forms` |
| **Security** | `argon2-cffi`, `django-environ` |
| **Database** | SQLite (`db.sqlite3`) / Heroku PostgreSQL-ready |
| **Deployment** | `Procfile` |

## Getting Started

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
