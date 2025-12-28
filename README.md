# 📅 Scheduler App (Calendly-Inspired)

A simple appointment scheduling application inspired by **Calendly**, built using **Laravel (Backend)** and **React + Vite + Tailwind CSS (Frontend)**.

Users can select a date, view available time slots, and book a meeting by entering their name and email.

---

## 🚀 Tech Stack

### Backend
- Laravel
- MySQL
- REST APIs

### Frontend
- React (Vite)
- Tailwind CSS
- Axios

---

## ✨ Features

- 📆 Date selection
- ⏰ Dynamic time slots (9 AM – 6 PM)
- ❌ Past slots disabled
- ✅ Book available slots
- 🔄 Change selected time
- 📩 Name & email validation (frontend + backend)
- 🎉 Booking confirmation screen
- 📱 Mobile-first responsive UI
- 🧼 Clean UX inspired by Calendly

---

## 🧠 Architecture Decisions

- Time slots are generated dynamically instead of being stored in the database
- Booked slots are removed from availability for simplicity and stability
- Frontend validation improves UX while backend validation ensures data integrity
- UI is built using Tailwind CSS to avoid instability from heavy UI libraries

---

## 📂 Project Structure

### Backend (Laravel)
```
scheduler-backend/
├── app/
│   ├── Http/Controllers/
│   │   ├── SlotController.php
│   │   └── BookingController.php
│   ├── Models/
│   │   └── Booking.php
├── routes/
│   └── api.php
└── database/migrations/
```

### Frontend (React)
```
scheduler-frontend/
├── src/
│   ├── components/
│   │   ├── DatePicker.jsx
│   │   ├── SlotList.jsx
│   │   └── BookingForm.jsx
│   ├── api.js
│   ├── App.jsx
│   └── main.jsx
```

---

## 🔧 Backend Setup (Laravel)

1. Navigate to backend directory
```
cd scheduler-backend
```

2. Install dependencies
```
composer install
```

3. Setup environment
```
cp .env.example .env
php artisan key:generate
```

4. Configure database in `.env`
```
DB_DATABASE=scheduler_db
DB_USERNAME=root
DB_PASSWORD=
```

5. Run migrations
```
php artisan migrate
```

6. Start backend server
```
php artisan serve
```

Backend will run at:
```
http://localhost:8000
```

---

## 🎨 Frontend Setup (React)

1. Navigate to frontend directory
```
cd scheduler-frontend
```

2. Install dependencies
```
npm install
```

3. Start development server
```
npm run dev
```

Frontend will run at:
```
http://localhost:5173
```

---

## 🔗 API Endpoints

### Get Available Slots
```
GET /api/slots?date=YYYY-MM-DD
```

Response:
```
[
  {
    "start_time": "09:00",
    "end_time": "09:30"
  }
]
```

---

### Book a Slot
```
POST /api/book
```

Request body:
```
{
  "date": "2026-01-09",
  "start_time": "10:00",
  "end_time": "10:30",
  "name": "John Doe",
  "email": "john@example.com"
}
```

Responses:
- 201 – Booking confirmed
- 409 – Slot already booked
- 422 – Validation error

---

## 📸 Screenshots (Optional)

Create a folder:
```
screenshots/
```

Add screenshots and reference them like:
```
![Booking Page](screenshots/booking.png)
```

---

## 🧪 Validation Rules

### Frontend
- Name & email required
- Email format validation
- Prevent booking past slots

### Backend
- Required field validation
- Prevent double booking
- Database integrity checks

---

## 🧠 Interview Talking Points

- Why slots are generated dynamically
- Why booked slots are removed instead of disabled
- Frontend vs backend validation responsibilities
- UX decisions inspired by Calendly
- Stability-first design approach

---

## 🚧 Future Enhancements

- Email notifications
- Time zone support
- Admin configuration for slot duration
- Cancel / reschedule booking
- Calendar integrations (Google / Outlook)

---

## 👨‍💻 Author

**Harshavardhini**  
PHP / Laravel Developer (2.5+ years experience)

---

## ⭐ Final Note

This project focuses on clean architecture, practical UX decisions, and interview-ready implementation.
