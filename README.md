# NEXUS — Traffic Intelligence Platform

**Traffic Congestion Classification and Short-Term Prediction Using Data Mining and Machine Learning Techniques**

> *Understand Traffic. Predict Tomorrow. Move Smarter.*

An immersive, cinematic **3D Traffic Intelligence & Digital Twin** web platform combining a **Next.js 14 + Three.js / React Three Fiber + GSAP ScrollTrigger + Lenis + Framer Motion + Recharts** frontend with a **FastAPI + Pandas + NumPy / Scikit-learn** machine learning backend.

---

## Features

- **Monumental Sunset Highway 3D Hero:** Giant sculptural circular steel rings, sweeping S-curve elevated highway, intersecting upper flyover, dusk horizon backdrop, animated headlights and amber tail-light trails, mouse parallax, scroll push-in, and interactive **`Drift` / `Aerial` / `Street`** camera presets.
- **Interactive 3D Digital Twin Corridor Grid:** Six selectable urban corridors (`NX-101`–`NX-106`), vertical holographic beacons, expanding radar rings, floating telemetry pills, `Isometric / Focus / Top View / Wide` fly-to presets, and a `Labels` toggle.
- **AI Congestion Classification Engine:** Trains and runs real inference for **Decision Tree**, **Random Forest**, **Support Vector Machine (RBF)**, and **K-Nearest Neighbors (KNN)** across `LOW`, `MEDIUM`, and `HIGH` congestion states with live feature sliders and full confusion matrices.
- **15-Minute Short-Term Speed Forecast:** Actual vs. predicted corridor speed curves with a `+15m` forecast horizon using **Linear Regression** and **Random Forest Regressor** (zero invented confidence percentages).
- **Advanced Analytics & Model Performance Studio:** 24-hour speed/occupancy profile, weekly stacked congestion patterns, peak-hour windows, corridor comparisons, real `Accuracy / Precision / Recall / F1 / MAE / RMSE / R²` metrics, and Random Forest feature importances.
- **Data Intelligence & CSV Upload:** Sample records explorer, raw missing-value audit, data cleaning report, and interactive CSV dataset upload (`POST /api/dataset/upload`).
- **Honest Data Governance:** Strictly separates offline benchmark data (`DEMO_SYNTHETIC` / `DEMO MODE`) from optional live traffic API providers (`TOMTOM_API_KEY` or `MAPBOX_LIVE_TRAFFIC_KEY`).

---

## Verified Model Results (`DEMO_SYNTHETIC`, 6,447 Train / 1,611 Test Rows)

| Classification Model | Accuracy | Precision | Recall | F1 Score |
| --- | :---: | :---: | :---: | :---: |
| **Random Forest** | **98.88%** | 98.88% | 98.88% | 98.88% |
| Decision Tree | 98.63% | 98.65% | 98.63% | 98.64% |
| Support Vector Machine (RBF) | 92.36% | 92.30% | 92.36% | 92.30% |
| K-Nearest Neighbors (`k=7`) | 91.99% | 92.04% | 91.99% | 92.00% |

| Regression Model (`+15m` Speed) | MAE | RMSE | R² |
| --- | :---: | :---: | :---: |
| **Random Forest Regressor** | **5.198 km/h** | **7.090 km/h** | **0.7365** |
| Linear Regression | 5.774 km/h | 7.682 km/h | 0.6907 |

---

## Technologies Used

- **Frontend:** Next.js 14, React 18, TypeScript, Tailwind CSS, Three.js, React Three Fiber, Drei, GSAP ScrollTrigger, Lenis, Framer Motion, Recharts, Lucide React.
- **Backend & ML:** Python 3.10+, FastAPI, Uvicorn, Pydantic, Pandas, NumPy, Scikit-learn (with automatic pure-NumPy fallback when OS policies block compiled DLLs), Joblib.

---

## Project Structure

```text
nexus-traffic-intelligence/
├── backend/
│   ├── main.py              # FastAPI REST API server
│   ├── ml_pipeline.py       # Data cleaning, feature eng, training & inference
│   ├── requirements.txt     # Python dependencies
│   ├── data/                # Traffic CSV dataset (DEMO_SYNTHETIC / uploaded)
│   └── artifacts/           # Persisted joblib model bundle
├── frontend/
│   ├── package.json         # Node dependencies & scripts
│   ├── vercel.json          # Vercel deployment configuration
│   ├── tailwind.config.ts   # Sunset architectural design tokens
│   └── src/
│       ├── app/             # Next.js App Router (layout, globals, page)
│       ├── lib/             # API client, TypeScript types & corridor geometry
│       └── components/
│           ├── three/       # SmartCityHero & TrafficTwinScene
│           ├── sections/    # DigitalTwin, Monitor, Classification, Forecast, Analytics, Models, Narrative
│           ├── ui/          # Navbar, SceneRail, CustomCursor, MagneticButton, TiltCard, AnimatedCounter
│           └── NexusExperience.tsx
├── .gitignore
└── README.md
```

---

## Installation & Running Locally

### 1. Start the FastAPI ML Backend
```powershell
cd backend
uv venv
.venv\Scripts\activate
uv pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
API docs are served at `http://localhost:8000/docs`.

### 2. Start the Next.js 3D Frontend
```powershell
cd frontend
npm install
npm run dev
```
Open **`http://localhost:3000`**.

### 3. Environment Variables (Optional)

Frontend (`frontend/.env.local`):
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Backend (`backend/.env` — optional live traffic provider):
```env
TOMTOM_API_KEY=your_key_here
# or
MAPBOX_LIVE_TRAFFIC_KEY=your_key_here
```

---

## Deployment Architecture (Vercel + Python Backend)

- **Frontend (`frontend/`)** deploys directly to **Vercel** (Next.js preset, `Root Directory: frontend`).
- **Backend (`backend/`)** runs a stateful FastAPI + Joblib + Pandas service; deploy it on **Render**, **Railway**, or **Fly.io** and set `NEXT_PUBLIC_API_URL` in Vercel to the backend's public HTTPS URL.
