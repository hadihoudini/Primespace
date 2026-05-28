# PrimeSpace — Corporate Venue Booking Platform

A full-stack web application for booking corporate event venues across the UK. Built with vanilla HTML, CSS and JavaScript on the frontend and Python FastAPI with SQLite on the backend.

---

## Tech Stack

**Frontend**
- HTML, CSS, JavaScript (no frameworks)
- Leaflet.js with OpenStreetMap for interactive maps
- Unsplash CDN for venue photography

**Backend**
- Python 3.12 with FastAPI
- SQLite database via SQLAlchemy ORM
- JWT authentication with bcrypt password hashing
- Uvicorn ASGI server

---

## Features

- 12 corporate venues across 12 UK cities
- Customer and provider role based access control
- Live availability system — booked dates disappear automatically
- Full booking flow with server side price calculation and double booking prevention
- Cancel booking — frees the date back up immediately
- Provider dashboard with real booking stats and revenue tracking
- Conversational booking assistant chatbot
- Dark themed responsive UI throughout
- Toast notifications, inline form validation and offline detection

---

## Project Structure

```
PrimeSpace/
├── primespace_backend/
│   ├── app.py          # FastAPI routes and endpoints
│   ├── models.py       # SQLAlchemy database models
│   ├── schemas.py      # Pydantic request/response schemas
│   ├── seed.py         # Database seeding with 12 venues
│   ├── security.py     # JWT and bcrypt utilities
│   ├── db.py           # Database connection setup
│   ├── .env.example    # Environment variable template
│   └── requirements.txt
└── primespace_frontend/
    ├── index.html
    ├── venues.html
    ├── venue.html
    ├── payment.html
    ├── my-bookings.html
    ├── profile.html
    ├── provider-dashboard.html
    ├── login.html
    ├── customer-register.html
    ├── provider-login.html
    ├── provider-register.html
    ├── providers.html
    ├── register.html
    ├── 404.html
    └── assets/
        ├── css/styles.css
        └── js/
            ├── app.js
            └── data.js
```

---

## Setup and Installation

### Prerequisites
- Python 3.10 or higher
- Git

### Backend Setup

```powershell
cd primespace_backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a `.env` file in `primespace_backend/` with the following:

```
DATABASE_URL=sqlite:///./primespace_demo.db
SECRET_KEY=your-long-random-secret-key-here
FRONTEND_ORIGINS=http://127.0.0.1:5500,http://localhost:5500
```

### Run the Backend

```powershell
python -m uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

The database will be created automatically and seeded with 12 venues on first run.

### Run the Frontend

Open a second terminal:

```powershell
cd primespace_frontend
python -m http.server 5500
```

Then open `http://127.0.0.1:5500/index.html` in your browser.

---

## API Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | /auth/register | Register new account | None |
| POST | /auth/login | Login and get JWT token | None |
| GET | /auth/me | Get current user | Any |
| PATCH | /auth/me | Update display name | Any |
| GET | /venues | List all venues | None |
| GET | /venues/{id} | Get venue details | None |
| GET | /venues/{id}/availability | Get live available dates | None |
| POST | /bookings | Create a booking | Customer |
| GET | /bookings/me | Get my bookings | Any |
| GET | /bookings/all | Get all bookings | Provider |
| PATCH | /bookings/{id}/cancel | Cancel a booking | Customer |

---

## Demo Accounts

Register your own accounts at:
- Customer: `http://127.0.0.1:5500/customer-register.html`
- Provider: `http://127.0.0.1:5500/provider-register.html`

For payment testing any card details work in demo mode.

---

## Database

The app uses SQLite with three tables:

- **users** — name, email, hashed password, role, timestamp
- **venues** — venue details including availability dates
- **bookings** — links users to venues with date, guests, total and status

To reset the database and reseed all 12 venues:

```powershell
del primespace_demo.db
python -m uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

---

## Git Workflow

```powershell
git pull                          # get latest changes
git add .                         # stage your changes
git commit -m "what you changed"  # save point
git push                          # push to GitHub
```

---

## Author

Abdul Hadi — hadihoudini
