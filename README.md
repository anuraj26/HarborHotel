HarborHotel — Mini Hotel Management (Landing + Login/Signup)
A clean landing page plus login/sign-up that stores accounts and bookings in a real backend (Node.js + SQLite). Pure HTML/CSS/JS on the frontend.

Quick Start
1) Backend
Bash

cd hotel-management-auth
cp .env.example .env   # (optional) edit JWT_SECRET or CLIENT_ORIGIN
npm install
npm run init-db        # initialize tables (optional; they are auto-created on first run)
npm start
Server runs at http://localhost:3000.

If you're opening your HTML files with a simple static server (recommended), keep the default CLIENT_ORIGIN=http://127.0.0.1:5500 in .env. You can switch it to your own origin later.

2) Frontend
Use any static server for this folder (so cookies work correctly). For example with VS Code Live Server or Python:

Bash

# Using Live Server (recommended): Right click index.html -> "Open with Live Server"
# OR using Python 3 (from project folder):
python3 -m http.server 5500
# then open http://127.0.0.1:5500/index.html
3) Try it
Click Sign Up on the landing nav, create a user.

You'll be logged in (httpOnly cookie) and also cached in localStorage for the welcome text.

Click Book Now to make a (protected) booking.

Use Login to sign in existing users.

API Overview
POST /api/auth/signup { name, email, password } → creates user, sets httpOnly token cookie

POST /api/auth/login { email, password } → verifies user, sets cookie

POST /api/auth/logout → clears cookie

GET /api/auth/me (auth) → current user profile

GET /api/hotels → demo hotels list

POST /api/bookings (auth) → create booking

GET /api/bookings/me (auth) → list my bookings

Notes
Uses SQLite (hotel.db) for persistence; tables auto-create on boot.

Passwords are hashed with bcryptjs.

Auth via JWT (7 days) stored in httpOnly cookie; frontend also keeps a simple hh_user for greeting text.

Styling is custom CSS (no frameworks).
