# Online Movie Booking System (PHP + MySQL)

## Features
- Visitor movie browsing, trailers, reviews, ratings, theatres and show filters
- User registration/login, profile, booking history and booking details
- Booking flow: movie → theatre/show → class → quantity → kids discount → dummy/counter payment → confirmation ID
- Admin dashboard with movie, theatre and show CRUD; user and booking management
- Gold, Platinum and Box ticket classes
- 25% discount per child ticket (ages 3–12)

## Setup (XAMPP/WAMP)
1. Copy this folder into `htdocs` (XAMPP) or `www` (WAMP).
2. Start Apache and MySQL.
3. Open phpMyAdmin and import `database.sql`.
4. Check database credentials in `config/database.php`.
5. Open `http://localhost/Online-Movie-Booking-System/`.

## Demo Logins
- User: `user@example.com` / `user123`
- Admin: `admin` / `admin123`
- Admin URL: `/admin/`

## Notes
- Payment is intentionally a dummy/cash-on-counter workflow for a college MVP.
- Poster URLs use online demo images. Replace them from the admin panel if desired.
- For production, add CSRF tokens, email verification, real payment integration and seat-level inventory/locking.
