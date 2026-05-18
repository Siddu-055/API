# Github-API
# 🚌 Bus Management System(Chigari)

Normal User Interface :-
<img width="1365" height="610" alt="image" src="https://github.com/user-attachments/assets/cbf9cbe0-8c33-4363-a010-8238fae66c4f" />
Admin Panel Interface :-
<img width="1361" height="577" alt="image" src="https://github.com/user-attachments/assets/888bdfc5-63a2-434a-acaa-d630c9bbe440" />


A comprehensive Django REST API application for managing bus routes, schedules, bookings, and real-time tracking. Built with Django, Django REST Framework, and integrated with SQLite database for seamless bus fleet management.

![Django](https://img.shields.io/badge/Django-6.0.5-092E20?style=flat-square&logo=django)
![DRF](https://img.shields.io/badge/DRF-REST%20API-092E20?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776ab?style=flat-square&logo=python)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Running the Project](#running-the-project)
- [API Documentation](#api-documentation)
- [Applications & Modules](#applications--modules)
- [Database Models](#database-models)
- [Usage Examples](#usage-examples)
- [Development](#development)

---

## 🎯 Overview

The Bus Management System is a full-featured application designed to streamline bus operations, including:

- **Real-time Fleet Management**: Track buses, routes, and schedules
- **Passenger Booking System**: Manage bookings and reservations
- **Route Optimization**: Organize bus stops with GPS coordinates
- **Alert System**: Send notifications about delays, cancellations, and updates
- **Admin Dashboard**: Comprehensive backend management interface
- **REST API**: Complete API endpoints for third-party integrations

---

## ✨ Features

✅ **Bus Management**
- Add, edit, delete, and monitor buses
- Track bus status (Active, Inactive, Maintenance)
- View real-time GPS location data
- Filter and search buses by number and registration

✅ **Route Management**
- Create and manage bus routes
- Define multiple stops per route with GPS coordinates
- Drag-and-drop route ordering
- Set custom route colors for easy identification

✅ **Schedule Management**
- Define departure and arrival times
- Assign buses to specific routes
- Track schedule history

✅ **Trip Management**
- Create and manage individual trips
- Real-time trip status tracking
- Dynamic pricing per trip
- Filter by date, route, and status

✅ **Booking System**
- Passenger booking management
- Multiple payment status options
- Seat availability tracking
- Booking confirmation system

✅ **Alert System**
- Real-time alerts for route changes
- Notifications for delays and cancellations
- Alert priority levels

✅ **Web Interface**
- User-friendly homepage
- Interactive dashboard
- Static assets (CSS, JavaScript)

---

## 📁 Project Structure

```
bus_system/
├── manage.py                          # Django management script
├── db.sqlite3                         # SQLite database
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
│
├── bus_system/                        # Main project settings
│   ├── __init__.py
│   ├── settings.py                    # Django configuration
│   ├── urls.py                        # Project URL routing
│   ├── asgi.py                        # ASGI config
│   └── wsgi.py                        # WSGI config
│
└── Chigari/                           # Main application
    ├── migrations/                    # Database migrations
    │   ├── __init__.py
    │   ├── 0001_initial.py
    │   └── 0002_alert_alter_bus_options...
    ├── static/
    │   └── Chigari/
    │       ├── css/
    │       │   └── style.css          # Frontend styling
    │       └── js/
    │           └── app.js             # Frontend logic
    ├── templates/
    │   └── Chigari/
    │       └── index.html             # Homepage template
    ├── __init__.py
    ├── admin.py                       # Django admin configuration
    ├── apps.py                        # App configuration
    ├── models.py                      # Data models
    ├── serializers.py                 # DRF serializers
    ├── views.py                       # API views and business logic
    ├── urls.py                        # App URL routing
    └── tests.py                       # Unit tests
```

---

## 🚀 Installation & Setup

### Prerequisites

- **Python 3.8 or higher**
- **pip** (Python package manager)
- **Git** (optional, for version control)
- **Virtual Environment** (recommended)

### Step 1: Clone the Repository

```bash
# Navigate to your desired directory
cd /path/to/your/workspace

# Clone the repository (if using Git)
git clone https://github.com/yourusername/bus_system.git
cd bus_system
```

### Step 2: Create Virtual Environment

#### On Windows (PowerShell):
```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1
```

#### On Windows (Command Prompt):
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

#### On macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install required packages
pip install Django==6.0.5
pip install djangorestframework
pip install django-filter
```

Or install all dependencies from requirements.txt:
```bash
pip install -r requirements.txt
```

### Step 4: Run Migrations

```bash
# Apply database migrations
python manage.py migrate
```

### Step 5: Create Superuser (Optional)

```bash
# Create admin user
python manage.py createsuperuser

# Follow prompts to set username, email, and password
```

---

## ▶️ Running the Project

### Start Development Server

```bash
# Make sure virtual environment is activated
python manage.py runserver

# Server will start at http://127.0.0.1:8000/
```

### Access the Application

- **Homepage**: http://127.0.0.1:8000/
- **Dashboard**: http://127.0.0.1:8000/dashboard/
- **API Root**: http://127.0.0.1:8000/api/
- **Admin Panel**: http://127.0.0.1:8000/admin/

---

## 🔌 API Documentation

The API uses **Django REST Framework** with a RESTful architecture. All endpoints require proper HTTP methods and return JSON responses.

### Base API URL
```
http://127.0.0.1:8000/api/
```

### Authentication
Currently, the API operates in open mode (suitable for development). For production, implement token-based authentication.

---

## 🚌 **1. Buses Endpoint**

Manage bus information, status, and real-time location data.

### List All Buses
```
GET /api/buses/
```

**Response:**
```json
{
  "count": 2,
  "results": [
    {
      "id": 1,
      "bus_number": "BUS001",
      "registration_number": "KA-01-AB-1234",
      "capacity": 50,
      "status": "active",
      "current_route": 1,
      "latitude": 12.9716,
      "longitude": 77.5946,
      "last_updated": "2026-05-18T10:30:00Z",
      "created_at": "2026-05-01T08:00:00Z"
    }
  ]
}
```

### Get Single Bus
```
GET /api/buses/{id}/
```

### Create Bus
```
POST /api/buses/
```

**Request Body:**
```json
{
  "bus_number": "BUS002",
  "registration_number": "KA-01-AB-1235",
  "capacity": 50,
  "status": "active",
  "current_route": 1
}
```

### Update Bus
```
PUT /api/buses/{id}/
PATCH /api/buses/{id}/
```

### Delete Bus
```
DELETE /api/buses/{id}/
```

### Filter Active Buses
```
GET /api/buses/active/
```

### Filter by Status
```
GET /api/buses/?status=active
```

---

## 🛣️ **2. Routes Endpoint**

Manage bus routes, destinations, and stops.

### List All Routes
```
GET /api/routes/
```

**Response:**
```json
{
  "count": 1,
  "results": [
    {
      "id": 1,
      "route_name": "City Express",
      "route_number": "R101",
      "origin": "Central Station",
      "destination": "Airport",
      "distance_km": 25.5,
      "status": "active",
      "color": "#4F46E5",
      "order": 0,
      "created_at": "2026-05-01T08:00:00Z"
    }
  ]
}
```

### Get Single Route
```
GET /api/routes/{id}/
```

### Create Route
```
POST /api/routes/
```

**Request Body:**
```json
{
  "route_name": "Express Route",
  "route_number": "R102",
  "origin": "Downtown",
  "destination": "Suburbs",
  "distance_km": 15.0,
  "status": "active",
  "color": "#FF6B6B"
}
```

### Update Route Order (Drag-Drop)
```
POST /api/routes/{id}/reorder/
```

**Request Body:**
```json
{
  "order": 2
}
```

### Filter Routes by Status
```
GET /api/routes/?status=active
```

### Search Routes
```
GET /api/routes/?search=Express
```

---

## 🛑 **3. Bus Stops Endpoint**

Manage individual stops on routes with GPS coordinates.

### List All Stops
```
GET /api/stops/
```

**Response:**
```json
{
  "count": 3,
  "results": [
    {
      "id": 1,
      "name": "Central Station",
      "route": 1,
      "order": 1,
      "latitude": 12.9716,
      "longitude": 77.5946,
      "status": "active",
      "created_at": "2026-05-01T08:00:00Z"
    }
  ]
}
```

### Create Stop
```
POST /api/stops/
```

**Request Body:**
```json
{
  "name": "Bus Terminal",
  "route": 1,
  "order": 2,
  "latitude": 12.9850,
  "longitude": 77.6245,
  "status": "active"
}
```

### Filter Stops by Route
```
GET /api/stops/?route=1
```

---

## ⏰ **4. Schedules Endpoint**

Manage bus schedules and timing information.

### List All Schedules
```
GET /api/schedules/
```

**Response:**
```json
{
  "count": 2,
  "results": [
    {
      "id": 1,
      "bus": 1,
      "route": 1,
      "departure_time": "08:00:00",
      "arrival_time": "08:45:00",
      "duration_minutes": 45
    }
  ]
}
```

### Create Schedule
```
POST /api/schedules/
```

**Request Body:**
```json
{
  "bus": 1,
  "route": 1,
  "departure_time": "09:00:00",
  "arrival_time": "09:45:00"
}
```

### Filter Schedules by Bus/Route
```
GET /api/schedules/?bus=1
GET /api/schedules/?route=1
```

---

## 🚗 **5. Trips Endpoint**

Manage individual trips with pricing and status.

### List All Trips
```
GET /api/trips/
```

**Response:**
```json
{
  "count": 5,
  "results": [
    {
      "id": 1,
      "route": 1,
      "bus": 1,
      "date": "2026-05-18",
      "departure_time": "08:00:00",
      "arrival_time": "08:45:00",
      "status": "scheduled",
      "price": 250.00,
      "available_seats": 45
    }
  ]
}
```

### Get Upcoming Trips
```
GET /api/trips/upcoming/
```

### Create Trip
```
POST /api/trips/
```

**Request Body:**
```json
{
  "route": 1,
  "bus": 1,
  "date": "2026-05-20",
  "departure_time": "10:00:00",
  "arrival_time": "10:45:00",
  "status": "scheduled",
  "price": 250.00
}
```

### Filter Trips
```
GET /api/trips/?date=2026-05-18&status=scheduled
GET /api/trips/?route=1
GET /api/trips/?bus=1
```

---

## 🎫 **6. Bookings Endpoint**

Manage passenger bookings and reservations.

### List All Bookings
```
GET /api/bookings/
```

**Response:**
```json
{
  "count": 3,
  "results": [
    {
      "id": 1,
      "trip": 1,
      "passenger_name": "John Doe",
      "passenger_email": "john@example.com",
      "passenger_phone": "9876543210",
      "seat_number": "A1",
      "price": 250.00,
      "payment_status": "confirmed",
      "booking_date": "2026-05-15T14:30:00Z"
    }
  ]
}
```

### Create Booking
```
POST /api/bookings/
```

**Request Body:**
```json
{
  "trip": 1,
  "passenger_name": "Jane Smith",
  "passenger_email": "jane@example.com",
  "passenger_phone": "9876543211",
  "seat_number": "A2",
  "price": 250.00,
  "payment_status": "pending"
}
```

### Update Booking
```
PUT /api/bookings/{id}/
```

### Cancel Booking
```
DELETE /api/bookings/{id}/
```

---

## 🔔 **7. Alerts Endpoint**

Manage system alerts and notifications.

### List All Alerts
```
GET /api/alerts/
```

**Response:**
```json
{
  "count": 2,
  "results": [
    {
      "id": 1,
      "trip": 1,
      "message": "Bus delayed by 15 minutes",
      "alert_type": "delay",
      "priority": "high",
      "created_at": "2026-05-18T09:30:00Z"
    }
  ]
}
```

### Create Alert
```
POST /api/alerts/
```

**Request Body:**
```json
{
  "trip": 1,
  "message": "Schedule changed",
  "alert_type": "schedule_change",
  "priority": "medium"
}
```

### Filter Alerts by Priority
```
GET /api/alerts/?priority=high
```

---

## 📱 API Response Codes

| Code | Status | Meaning |
|------|--------|---------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 204 | No Content | Request successful, no content |
| 400 | Bad Request | Invalid request parameters |
| 404 | Not Found | Resource not found |
| 500 | Server Error | Internal server error |

---

## 📦 Applications & Modules

### **Chigari Application**

The main application containing all bus management functionality.

**Components:**

1. **models.py** - Database models
   - `Bus` - Bus information and status
   - `Route` - Bus routes and destinations
   - `BusStop` - Individual stops on routes
   - `Schedule` - Bus schedules
   - `Trip` - Individual trip instances
   - `Booking` - Passenger bookings
   - `Alert` - System alerts

2. **views.py** - API ViewSets
   - `BusViewSet` - Bus management API
   - `RouteViewSet` - Route management API
   - `BusStopViewSet` - Bus stop management API
   - `ScheduleViewSet` - Schedule management API
   - `TripViewSet` - Trip management API
   - `BookingViewSet` - Booking management API
   - `AlertViewSet` - Alert management API

3. **serializers.py** - Data serialization
   - Converts Django models to JSON format
   - Validates incoming data

4. **urls.py** - URL routing
   - REST API endpoint configuration
   - Home and dashboard views

5. **admin.py** - Django admin interface
   - Admin panel customization

6. **templates/** - HTML templates
   - Frontend pages

7. **static/** - Static assets
   - CSS stylesheets
   - JavaScript files

---

## 🗄️ Database Models

### Bus Model
```python
- bus_number (CharField, unique)
- registration_number (CharField, unique)
- capacity (IntegerField)
- status (CharField: active/inactive/maintenance)
- current_route (ForeignKey to Route)
- latitude (FloatField, nullable)
- longitude (FloatField, nullable)
- last_updated (DateTimeField, auto-updated)
- created_at (DateTimeField, auto-created)
```

### Route Model
```python
- route_name (CharField)
- route_number (CharField, unique)
- origin (CharField)
- destination (CharField)
- distance_km (FloatField)
- status (CharField: active/inactive/suspended)
- color (CharField, hex color)
- order (IntegerField)
- created_at (DateTimeField, auto-created)
```

### BusStop Model
```python
- name (CharField)
- route (ForeignKey to Route)
- order (IntegerField)
- latitude (FloatField)
- longitude (FloatField)
- status (CharField: active/inactive)
- created_at (DateTimeField, auto-created)
```

### Schedule Model
```python
- bus (ForeignKey to Bus)
- route (ForeignKey to Route)
- departure_time (TimeField)
- arrival_time (TimeField)
- duration_minutes (IntegerField)
```

### Trip Model
```python
- route (ForeignKey to Route)
- bus (ForeignKey to Bus)
- date (DateField)
- departure_time (TimeField)
- arrival_time (TimeField)
- status (CharField: scheduled/in_progress/completed/cancelled)
- price (DecimalField)
- available_seats (IntegerField)
```

### Booking Model
```python
- trip (ForeignKey to Trip)
- passenger_name (CharField)
- passenger_email (EmailField)
- passenger_phone (CharField)
- seat_number (CharField)
- price (DecimalField)
- payment_status (CharField: pending/confirmed/cancelled)
- booking_date (DateTimeField, auto-created)
```

### Alert Model
```python
- trip (ForeignKey to Trip)
- message (TextField)
- alert_type (CharField: delay/cancellation/schedule_change/maintenance)
- priority (CharField: low/medium/high/critical)
- created_at (DateTimeField, auto-created)
```

---

## 💡 Usage Examples

### Example 1: Get All Active Buses

```bash
curl -X GET http://127.0.0.1:8000/api/buses/active/
```

### Example 2: Create a New Route

```bash
curl -X POST http://127.0.0.1:8000/api/routes/ \
  -H "Content-Type: application/json" \
  -d '{
    "route_name": "Metro Express",
    "route_number": "R201",
    "origin": "City Center",
    "destination": "Railway Station",
    "distance_km": 8.5,
    "status": "active",
    "color": "#00FF00"
  }'
```

### Example 3: Create a Booking

```bash
curl -X POST http://127.0.0.1:8000/api/bookings/ \
  -H "Content-Type: application/json" \
  -d '{
    "trip": 1,
    "passenger_name": "Alice Johnson",
    "passenger_email": "alice@example.com",
    "passenger_phone": "9876543212",
    "seat_number": "A5",
    "price": 250.00,
    "payment_status": "confirmed"
  }'
```

### Example 4: Get Upcoming Trips

```bash
curl -X GET http://127.0.0.1:8000/api/trips/upcoming/
```

---

## 🛠️ Development

### Common Django Commands

```bash
# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver

# Run tests
python manage.py test

# Collect static files
python manage.py collectstatic

# Access Django shell
python manage.py shell
```

### Deactivating Virtual Environment

```bash
# On Windows (PowerShell)
deactivate

# On Windows (Command Prompt)
deactivate.bat

# On macOS/Linux
deactivate
```

---

## 📋 Requirements

```
Django==6.0.5
djangorestframework==3.14.0
django-filter==23.1
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Commit with descriptive messages
5. Push to the branch
6. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📞 Support & Contact

For issues, questions, or contributions, please:

- Open an issue on GitHub
- Contact the development team

---

## 📚 Additional Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [RESTful API Best Practices](https://restfulapi.net/)

---

**Last Updated**: May 18, 2026

**Version**: 1.0.0

**Status**: Production Ready ✅
