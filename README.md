# 🌿 Indian Journeys — Eco-Tourism & Smart AI Travel Guide

[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.0.0-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115.0-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Deployed with Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?logo=vercel&logoColor=white)](https://vercel.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **"Travel India with a lighter footprint and a richer story."**  
> Indian Journeys is a full-stack modern eco-tourism web application offering curated sustainable stays across 30 scenic destinations, an interactive map of India, vibe matching, travel guides, instant UPI checkout, and an intelligent multi-turn AI Travel Assistant.

---

## 📸 Key Features

- 🌴 **30 Handpicked Eco Stays**: Verified solar-powered heritage palaces, mountain tea retreats, backwater houseboats, and coastal sanctuaries.
- 🤖 **Smart AI Travel Assistant (Chatbot)**:
  - **Multi-Turn Conversational Memory**: Remembers context across follow-up queries (best season, stay prices, food recommendations, and day-by-day itineraries).
  - **Dual Engine**: Powered by Google Gemini Flash models with an intelligent local domain NLP fallback.
  - **Interactive Mini-Cards**: Renders destination preview cards directly inside chat bubbles with instant booking links.
  - **Voice-to-Text & Audio Narration**: Integrated Web Speech API for hands-free queries and speech playback.
  - **One-Click Prompt Chips**: Suggests instant contextual follow-up actions.
- 🗺️ **Interactive India Map**: Visual SVG map with live GPS distance calculations, state filter pills, and quick popups.
- 🧭 **Vibe Matcher**: Multi-attribute recommendation engine (Coasts, Hills, Heritage, Wildlife, Serenity, Adventure).
- 💳 **Seamless Booking & Instant UPI Payments**: Dynamic QR codes, UPI VPA (`9391862579@axl`), and 100% full refund policy (free cancellation up to 48 hours prior to check-in).
- 📱 **Responsive & Accessible UI**: Fluid glassmorphic aesthetics, dark/light harmonious color tokens, micro-animations, and toast alerts.

---


## 💻 Local Development Setup

### Prerequisites
- **Node.js** (v18.0.0 or higher)
- **Python** (v3.10 or higher)
- **Git**

### 1. Clone the Repository
```bash
git clone https://github.com/siddu050/Eco-Tourism.git
cd Eco-Tourism
```

### 2. Start the Frontend
```powershell
cd frontend
npm install
npm run dev
```
The frontend will start at **`http://localhost:5173/`**.

### 3. Start the Backend
```powershell
cd backend
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
python seed.py
python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```
The backend API will start at **`http://127.0.0.1:8000/`** (Interactive Swagger docs at `http://127.0.0.1:8000/docs`).

### 4. One-Click Startup Scripts (Windows PowerShell)
From the repository root directory:
```powershell
# Start Backend in one window
.\start-backend.ps1

# Start Frontend in another window
.\start-frontend.ps1
```

---

## ⚙️ Environment Variables

### Frontend (`frontend/.env`)
| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `VITE_API_URL` | No | `http://127.0.0.1:8000` | Base URL of the backend FastAPI server |

### Backend (`backend/.env`)
| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `GEMINI_API_KEY` | No | `""` | Google Gemini API key for live AI generation |
| `GEMINI_MODEL` | No | `gemini-2.5-flash` | Gemini model to use (`gemini-2.5-flash`, `gemini-2.0-flash`) |
| `PORT` | No | `8000` | Port for the backend server |
| `HOST` | No | `127.0.0.1` | Host address for the backend server |

---

## 📂 Project Architecture

```
Eco-Tourism/
├── backend/                  # FastAPI Python Backend
│   ├── .env.example          # Environment variable template
│   ├── config.py             # App configurations
│   ├── database.py           # SQLite connection & session management
│   ├── gemini_client.py      # Dual Gemini API & Local Domain NLP Engine
│   ├── main.py               # FastAPI application entrypoint
│   ├── models.py             # SQLAlchemy ORM models (Locations, Reviews, Bookings)
│   ├── requirements.txt      # Python dependencies
│   ├── routes.py             # API endpoints (CRUD, AI, Auth, Bookings)
│   ├── seed.py               # Seed database with 30 destinations & reviews
│   └── tourism.db            # SQLite database file
├── frontend/                 # React 19 + Vite Frontend
│   ├── public/               # Static assets & favicons
│   │   └── favicon.svg       # Custom Eco-Tourism Favicon
│   ├── src/
│   │   ├── assets/           # Vector logos and illustrations
│   │   │   └── eco-tourism-logo.svg
│   │   ├── components/       # Reusable UI components
│   │   │   ├── Chatbot.jsx   # AI Travel Assistant with Markdown & Voice
│   │   │   ├── InteractiveIndiaMap.jsx # Interactive SVG Map of India
│   │   │   ├── ImageLightbox.jsx       # Fullscreen photo viewer
│   │   │   ├── QuickViewModal.jsx      # Modal destination preview
│   │   │   ├── ScrollProgress.jsx      # Page scroll indicator
│   │   │   ├── SkeletonCard.jsx        # Loading skeleton states
│   │   │   ├── Toast.jsx               # Notification toasts
│   │   │   └── VibeMatcher.jsx         # Travel style matcher
│   │   ├── context/          # React Context providers (ToastContext)
│   │   ├── data/             # Offline fallback data (30 locations)
│   │   ├── pages/            # Main application routes
│   │   │   ├── About.jsx
│   │   │   ├── Auth.jsx
│   │   │   ├── BookingConfirmation.jsx
│   │   │   ├── BookingPage.jsx
│   │   │   ├── Discover.jsx
│   │   │   ├── Favorites.jsx
│   │   │   ├── Guides.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── LocationDetails.jsx
│   │   │   ├── Maps.jsx
│   │   │   └── MyTrips.jsx
│   │   ├── services/         # API client & offline NLP resolution
│   │   │   └── api.js
│   │   ├── App.jsx           # Main layout & router
│   │   ├── index.css         # Complete design system & custom CSS
│   │   └── main.jsx          # React DOM entrypoint
│   ├── package.json          # Frontend dependencies
│   ├── vercel.json           # Vercel SPA routing rewrites
│   └── vite.config.js        # Vite build configuration
├── start-backend.ps1         # Windows PowerShell launcher for backend
├── start-frontend.ps1        # Windows PowerShell launcher for frontend
├── vercel.json               # Root Vercel build configuration
└── README.md                 # Project documentation
```

---

## 📡 API Endpoint Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/locations` | List all 30 destinations with search & category filters |
| `GET` | `/locations/{id}` | Get single destination details, pricing, and coordinates |
| `POST` | `/locations/{id}/reviews` | Submit verified traveler review |
| `POST` | `/bookings` | Create new eco-stay booking |
| `GET` | `/bookings/user/{email}` | Retrieve user bookings & trip vouchers |
| `POST` | `/bookings/{id}/cancel` | Cancel booking with 100% refund (48h policy) |
| `POST` | `/ai/chat` | Multi-turn conversational AI travel guidance |
| `POST` | `/ai/match-vibe` | Multi-criteria vibe & destination matching |
| `GET` | `/health` | Healthcheck endpoint |

---

## 🛡️ Cancellation & Concierge Support

- **100% Full Refund**: Free cancellation for all bookings when requested at least **48 hours prior to check-in**.
- **UPI Payments**: Instant payment via VPA `9391862579@axl`.
- **24/7 Helpline**: `9347466496` (Available 7 days a week, 8:00 AM – 10:00 PM IST).

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, customize, and build upon it!

---

Made with 💚 for mindful, sustainable travel across India.
