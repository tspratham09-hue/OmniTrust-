# OmniTrust 🛡️
**A safety-first geospatial navigation platform built for the hackathon.**

## 📖 Overview
OmniTrust is an intelligent routing web application designed to prioritize user safety. By calculating Trust Scores for various routes, it dynamically suggests the safest paths and allows real-time hazard reporting to instantly reroute users away from danger. 

**Developed by:** Pratham T Sherigara (Team Samaritan)

## ✨ Key Features
* **Safe Routing:** Calculates paths using OSRM APIs with an emphasis on safe travel.
* **Interactive UI:** A highly responsive map interface centered initially on Mangaluru, built with Leaflet.js and Tailwind CSS.
* **SOS Hazard Reporting:** One-click hazard reporting that drops a critical warning marker and flashes a safety alert.
* **Voice AI Copilot:** Web Speech API integration that verbally warns users when a hazard degrades the route's Trust Score.

## 🛠️ Tech Stack
* **Backend:** FastAPI, Python, Uvicorn
* **Frontend:** HTML5, Leaflet.js, Tailwind CSS
* **APIs:** Nominatim (Geocoding), OSRM (Routing)
* **AI Tooling:** Built using LatentCode 

## 🚀 How to Run Locally
1. Clone this repository.
2. Install the required dependencies: `pip install -r requirements.txt`
3. Run the backend server: `python -m uvicorn app:app --reload`
4. Open your browser and navigate to `http://localhost:8000`.
