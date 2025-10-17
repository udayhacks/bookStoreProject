🚀 Featured Projects
🛒 Book Store — Full‑Stack System Design (React + Django)

Project with client and server interaction using REST API

              ┌───────────────┐
              │   GitHub Push │
              └───────┬───────┘
                      │
                      ▼
          ┌─────────────────────────┐
          │   Backend (Django) CI   │
          └─────────────────────────┘
                 │    │
                 │    └─> Install Python
                 │    └─> Install deps (pip)
                 │    └─> Run migrations
                 │    └─> Run tests
                 ▼
          ┌─────────────────────────┐
          │  Frontend (React) CI    │
          └─────────────────────────┘
                 │
                 └─> Install Node.js
                 └─> npm install
                 └─> npm run build
                      ▼
           ┌─────────────────────────┐
           │  Deployment (Optional)  │
           └─────────────────────────┘
                 │
     ┌───────────┴───────────┐
     ▼                       ▼
 Backend Deploy          Frontend Deploy
 (Render/Heroku)         (Vercel/Netlify)

Overview:
A complete book store system built with a React frontend and Django backend (Django REST Framework). Implements end-to-end features for browsing, searching, JWT authentication, cart, checkout, and an admin interface.

Tools & Tech: React, Django, Django REST Framework, PostgreSQL, JWT, Axios, Docker, GitHub
Highlights:

Designed RESTful APIs and reusable React components for filtering, browsing, and detailed book views.

Secure JWT authentication with role-based access and protected routes.

Persistent cart, order creation, and mock checkout system.

Includes setup guide, local environment configs, and CI/CD pipeline.
