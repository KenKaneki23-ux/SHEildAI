# 🛡️ SHEildAI: AI-Powered Personal Safety Ecosystem

SHEildAI is a comprehensive safety solution designed to provide proactive protection and real-time assistance through AI-driven monitoring, community alerts, and secure emergency response systems.

---

## 🌟 Key Features

| Feature | Description |
| :--- | :--- |
| **Live Sentinel** | AI-driven continuous monitoring that analyzes your route and surroundings in real-time. |
| **Safe Path AI** | Intelligent route suggestion engine that compares routes based on safety scores, not just distance. |
| **Voice SOS Trigger** | Hands-free emergency activation using custom wake-word detection (Voice-to-SOS). |
| **Community Alerts** | Real-time crowd-sourced safety reports and a volunteer network ("Be the Shield"). |
| **Secure Backend** | JWT-authenticated user profiles, encrypted data storage, and persistent safety logs. |

---

## 📂 Project Structure

```
SHEildAI/
├── SHEILDAI/
│   ├── backend/               # Node.js Express API & MongoDB models
│   ├── front-end UI/          # React Native Mobile Application
│   │   └── SHEildAI1.O-ui-updates/
│   ├── ML_model_extracted/    # Python AI/ML Core (Scikit-Learn/FastAPI)
│   └── wakeword-lab/          # Voice trigger research & training
└── README.md                  # This file
```

---

## 🚀 Getting Started

### 1. Backend Setup (Node.js/Express)
1. Navigate to `SHEILDAI/backend`.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure your `.env` file with `MONGODB_URI` and `JWT_SECRET`.
4. Start the server:
   ```bash
   npm start
   ```

### 2. Mobile Frontend (React Native)
1. Navigate to `SHEILDAI/front-end UI/SHEildAI1.O-ui-updates`.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run on Android:
   ```bash
   npx react-native run-android
   ```
4. Run on iOS:
   ```bash
   npx react-native run-ios
   ```

### 3. AI Core & ML Model (Python/FastAPI)
1. Navigate to `SHEILDAI/ML_model_extracted/ML model`.
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```
3. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the ML server:
   ```bash
   uvicorn main:app --reload
   ```

---

## 🛠️ Tech Stack

- **Frontend**: React Native, TypeScript, React Navigation, Google Maps SDK.
- **Backend**: Node.js, Express, MongoDB (Mongoose), JWT.
- **AI/ML**: Python, Scikit-Learn, Pandas, FastAPI.
- **Design**: Navy & Accent Pink/Red premium UI theme.

---

## 📌 Development Notes
- **Maps**: Ensure you have a valid Google Maps API Key for the mobile application.
- **ML Training**: Use `train_model.py` in the ML directory to update the safety scoring model with new datasets.
- **SOS Button**: The physical/software SOS triggers are integrated with the `wakeword-lab` logic.

---

🛡️ **Developed by Team Nexus** | *Empowering safety through intelligence.*
