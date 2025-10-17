# bookStoreProject
project with client and server interaction using REST API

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
 
A complete book store system built with a React frontend and Django backend (Django REST Framework). Implemented end-to-end features for browsing, searching, user authentication (JWT), cart & checkout flows, and an admin interface for managing inventory.
Tools & Tech: React, Django, Django REST Framework, PostgreSQL, JWT, Axios, Docker (optional), GitHub.
Highlights:

Designed RESTful APIs and React components for product listing, filtering (by author, genre, price), and detailed book pages.

Implemented secure authentication with JWT, role-based access for admin users, and protected routes on the frontend.

Cart persistence, order creation, and basic checkout flow (mock payment integration).

Clear project structure, README with setup & run instructions, and environment configuration for local development.
    Designed RESTful APIs and React components for product listing, filtering (by author, genre, price), and detailed book pages.
    Implemented secure authentication with JWT, role-based access for admin users, and protected routes on the frontend.
    Cart persistence, order creation, and basic checkout flow (mock payment integration).
    Clear project structure, README with setup & run instructions, and environment configuration for local development.

