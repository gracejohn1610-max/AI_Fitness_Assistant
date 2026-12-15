# FitAI — AI Gym & Fitness Assistant

A full-stack fitness companion built with **React, FastAPI, and MediaPipe**. FitAI brings workout tracking, browser-based squat counting, habit summaries, meal-plan examples, and a fitness guidance chatbot into one web application.

<p align="center">
  <a href="https://ai-fitness-assistant-tau.vercel.app/"><img src="https://img.shields.io/badge/Live%20Frontend-Open%20FitAI-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live frontend"></a>
  <a href="https://ai-fitness-assistant-ftc3.onrender.com/docs"><img src="https://img.shields.io/badge/API-Swagger%20Docs-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="API docs"></a>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/MediaPipe-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe">
</p>

## Overview

FitAI is a learning-focused full-stack project that connects a React frontend to a Python FastAPI backend. Users can explore workout features, view simple habit summaries, request example meal plans, and interact with a rule-based fitness chatbot. The workout camera uses MediaPipe Pose Landmarker in the browser to estimate body landmarks and count squat movements.

## Features

- **Interactive dashboard:** Navigation across workout, meal-planning, chatbot, and habit sections.
- **Browser-based pose detection:** Uses MediaPipe Tasks Vision to detect pose landmarks from the camera.
- **Squat repetition counter:** Estimates knee angles from pose landmarks and counts a squat cycle.
- **Workout summary:** Calculates a demonstration performance score using entered repetition and form counts.
- **Habit summary:** Calculates a completion percentage from planned and completed workouts and displays a consistency message.
- **Meal-plan examples:** Returns sample meal suggestions and a corresponding grocery list based on the selected preference.
- **Fitness chatbot:** Provides predefined responses to common workout, food, motivation, and recovery topics.
- **Backend API:** Exposes REST endpoints through FastAPI, with interactive API documentation.

## Application Architecture

```text
React + Vite Frontend
        |
        | Axios HTTP requests
        v
FastAPI Backend
        |
        +---- Workout summary
        |
        +---- Habit summary
        |
        +---- Meal-plan examples
        |
        +---- Fitness chatbot
        |
        +---- Calculator endpoints

Browser Camera
        |
        v
MediaPipe Pose Landmarker
        |
        v
Pose landmarks and squat repetition estimate
```

The pose detection workflow runs in the browser using MediaPipe. The frontend communicates with the backend API for the other application features.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Component-based frontend |
| Vite | Frontend development and build tooling |
| JavaScript | Frontend application logic |
| Axios | HTTP requests to the backend |
| Lucide React | Interface icons |
| Python | Backend application logic |
| FastAPI | REST API framework |
| Pydantic | Request data validation |
| MediaPipe Tasks Vision | Browser-based pose landmark detection |
| Vercel | Frontend deployment |
| Render | Backend deployment |

## Project Structure

```text
AI_Fitness_Assistant/
├── backend/
│   ├── main.py              # FastAPI app and API endpoints
│   ├── chatbot.py           # Rule-based fitness chatbot
│   ├── diet.py              # Sample meal-plan and grocery-list logic
│   ├── fitness.py           # BMI and calorie estimation functions
│   ├── habit.py              # Habit completion summary
│   ├── workout.py            # Workout performance summary
│   └── requirements.txt      # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── App.jsx           # Main React application
│   │   ├── WorkoutCamera.jsx # MediaPipe pose detection and squat counter
│   │   ├── App.css           # Application styles
│   │   ├── index.css         # Global styles
│   │   └── main.jsx          # React entry point
│   ├── package.json          # Frontend dependencies and scripts
│   └── vite.config.js        # Vite configuration
└── render.yaml               # Render backend deployment configuration
```

## Run Locally

### Prerequisites

- Python installed
- Node.js and npm installed
- A modern browser with camera support for the pose-detection feature

### 1. Clone the repository

```bash
git clone https://github.com/gracejohn1610-max/AI_Fitness_Assistant.git
cd AI_Fitness_Assistant
```

### 2. Start the backend

```bash
cd backend
python -m venv .venv
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install dependencies and start FastAPI:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`.

Interactive API documentation: `http://127.0.0.1:8000/docs`.

### 3. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will display the local frontend URL, usually `http://localhost:5173`.

> **API URL note:** The current frontend source points to the deployed Render API. For local development, update the `API` constant in `frontend/src/App.jsx` to `http://127.0.0.1:8000`.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API welcome and status response |
| GET | `/health` | Health check |
| POST | `/bmi` | BMI calculation endpoint |
| POST | `/calories` | Basal and estimated energy calculation |
| POST | `/workout` | Workout summary and demonstration score |
| POST | `/diet` | Sample meal plan and grocery list |
| POST | `/habit` | Habit completion summary |
| POST | `/chat` | Rule-based chatbot response |

## Deployment

- **Frontend:** [Vercel deployment](https://ai-fitness-assistant-tau.vercel.app/)
- **Backend:** [Render API](https://ai-fitness-assistant-ftc3.onrender.com)
- **API documentation:** [FastAPI Swagger UI](https://ai-fitness-assistant-ftc3.onrender.com/docs)

The backend deployment configuration is defined in `render.yaml`.

## Implementation Notes & Limitations

- The chatbot currently uses keyword-based rules and predefined responses; it is not connected to a generative AI model.
- Meal suggestions are predefined examples, not individualized nutrition advice.
- The squat counter estimates movement from pose landmarks and simple knee-angle thresholds. It is a prototype, not a certified exercise-form assessment system.
- The workout performance score is a project-specific calculation based on entered repetition counts; it is not a validated fitness or health metric.
- Calculator outputs are simplified estimates and should not be used to make health, nutrition, or training decisions. The BMI and calorie calculations are not appropriate for assessing the health or nutritional needs of children and teenagers.
- Camera access requires browser permission and a supported device. Pose detection runs on the client side.

## Future Improvements

- Add automated backend tests and frontend component tests.
- Move the frontend API URL into environment-based configuration.
- Improve camera error handling and pose-detection feedback.
- Add secure user accounts and persistent progress storage.
- Expand accessibility and mobile-device testing.

---

<p align="center">
  Built as a full-stack AI and computer-vision learning project · Created by <a href="https://github.com/gracejohn1610-max">Grace Mary</a>
</p>
