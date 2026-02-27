# OneFamily Assist – Blood Donation Management System

## Project Overview

**OneFamily Assist** is a full-stack web application built to connect blood donors with recipients in need.  
The platform allows users to register as donors, search for blood groups, and raise blood requests during emergencies.

The objective of this project is to reduce response time in critical situations by providing a centralized and user-friendly system.

---

## Features

- Donor Registration
- Blood Group Search
- Location-based Filtering
- Blood Request Submission
- User Authentication (Login / Register)
- Admin Panel for Managing Donors and Requests
- Responsive UI using Bootstrap

---

## Tech Stack

### Frontend
- HTML5
- CSS3
- Bootstrap
- JavaScript

### Backend
- Django (Python)
- Django ORM

### Database
- SQLite (Default Django Database)

---

## Application Flow

1. User registers as a donor.
2. Data is processed through Django views.
3. Information is stored in the database.
4. Users can search donors by blood group.
5. Results are dynamically fetched and displayed on the UI.

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/onefamily-assist.git
cd onefamily-assist
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Database Migrations

```bash
python manage.py migrate
```

### 5. Start the Development Server

```bash
python manage.py runserver
```

Open in browser:

```
http://127.0.0.1:8000/
```

---

## Project Structure

```
onefamily-assist/
│
├── manage.py
├── db.sqlite3
├── requirements.txt
│
├── onefamily_assist/
│   ├── settings.py
│   ├── urls.py
│
├── donor_app/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   ├── static/
│
└── README.md
```

---

## Security Features

- CSRF Protection (Django default)
- Form validation
- Password hashing via Django Authentication System

---

## Future Improvements

- Email notifications for urgent blood requests
- SMS integration
- Deployment on AWS / Azure
- REST API integration
- PostgreSQL database
- Role-based access control

---

## Skills Demonstrated

- Full-Stack Development
- Django Backend Development
- Database Management
- Form Handling & Validation
- Responsive Web Design
- Real-world problem solving

---

