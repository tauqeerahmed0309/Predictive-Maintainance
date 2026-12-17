⚙️ AI-Based Predictive Maintenance & Component Failure Risk Analysis

An intelligent, machine learning-based predictive maintenance system that predicts industrial machine failures within the next 24 hours, identifies component-level failure risks, and generates alerts through an interactive web dashboard.

📌 Project Overview

Unexpected industrial machine failures can cause production downtime, increased maintenance costs, and operational delays.

This project uses Artificial Intelligence and Machine Learning to analyse historical machine data and predict potential failures before they occur.

The system uses LightGBM models to estimate overall machine failure probability and individual component failure risks. A web-based dashboard provides machine monitoring, risk visualisation, alerts, analytics, and historical simulation.

🎯 Key Objectives

- Predict machine failure probability within the next 24 hours.
- Identify potential component-level failures.
- Analyse historical sensor, error, and maintenance data.
- Generate early warnings using prediction thresholds.
- Visualise machine health and failure risks through a web dashboard.
- Support data-driven maintenance planning.

✨ Key Features

- Machine Failure Prediction: Estimates the probability of machine failure within 24 hours.
- Component-Level Risk Analysis: Predicts failure risks for four individual component categories.
- Machine Monitoring: Displays machine status and risk information.
- Intelligent Alerts: Generates alerts when predicted risk crosses the selected threshold.
- Highest-Risk Component Identification: Highlights components requiring attention.
- Analytics Dashboard: Visualises failure patterns, risk distribution, and historical trends.
- Historical Simulation: Allows exploration of historical machine behaviour.
- Probability Calibration: Uses Isotonic Regression to improve probability estimates.

🧠 Machine Learning Approach

LightGBM

LightGBM is the primary machine learning algorithm used in this project.

Five binary classification models are trained:

1. One overall machine failure prediction model.
2. Four component-specific failure prediction models.

Overall Risk Prediction Strategies

Three strategies are evaluated:

Strategy| Description
Direct| Uses the overall failure model prediction.
Noisy-OR| Combines four component failure probabilities.
Blend| Combines overall and component-based predictions.

The Noisy-OR formula is:

"P(Any Failure) = 1 - ∏(1 - Pᵢ)"

Probability Calibration & Alerts

- Isotonic Regression for probability calibration.
- F2-oriented threshold for recall-focused alert generation.
- Configured alert threshold: approximately 0.333.

📊 Dataset & Feature Engineering

Dataset: Microsoft Azure Predictive Maintenance Synthetic Dataset.

The project integrates five CSV files:

Dataset| Purpose
telemetry.csv| Machine sensor readings
errors.csv| Historical machine error events
failures.csv| Failure events and component labels
maintenance.csv| Maintenance history
machines.csv| Machine information and attributes

Dataset Statistics

Parameter| Value
Machines| 100
Telemetry records| ~876,100
Source CSV files| 5
Prediction horizon| 24 hours
Engineered features| 112
Prediction models| 5

Feature Distribution

- 80 Sensor features
- 22 Error-history features
- 8 Maintenance features
- 2 Machine attributes

Temporal Rolling Windows:

"3h, 6h, 12h, 24h, 48h, 168h"

These windows capture both recent machine behaviour and long-term operating patterns.

🏗️ System Architecture

The application follows a layered architecture:

1. Data Layer: Historical machine CSV datasets.
2. Data Preparation: Cleaning, integration, and preprocessing.
3. Feature Engineering: Generation of 112 features.
4. Machine Learning: Five LightGBM classification models.
5. Risk Processing: Direct, Noisy-OR, Blend, calibration, and thresholding.
6. Backend: FastAPI serves prediction APIs and model inference.
7. Frontend: React dashboard displays predictions and analytics.

Application Modules

- Home Dashboard
- Machines
- Machine Details
- Alerts
- Analytics
- Simulation
- System Status

🛠️ Technology Stack

Category| Technologies
Programming Language| Python
Data Processing| Pandas, NumPy
Machine Learning| LightGBM, Scikit-learn
Backend| FastAPI
Frontend| React 18, Vite
Styling| Tailwind CSS
Data Visualization| Recharts
API Communication| Axios
Animations| Framer Motion
Icons| Lucide

📈 Model Performance

The following results were recorded on the held-out test period.

Evaluation Metric| Result
PR-AUC| 0.9952
ROC-AUC| 0.9989
Precision| 99.73%
Recall| 98.17%
F1 Score| 98.94%
Brier Score| 0.0003
Accuracy| 99.96%

Confusion Matrix

Actual / Predicted| Failure| No Failure
Actual Failure| 1,819| 34
Actual No Failure| 5| 90,042

Event-Level Performance

- Failure events warned: 76 out of 76
- Median warning lead time: 24 hours
- Alert episodes: 80
- False-alert episodes: 4

Feature Ablation: The full 112-feature model achieved a PR-AUC of 0.9952, compared with 0.8704 for the sensor-only model.

Note: These results are based on a synthetic dataset and should not be interpreted as guaranteed performance on real industrial machinery.

🚀 Getting Started

Prerequisites

Install the following before running the application:

- Python 3.10 or compatible project environment
- Node.js and npm
- Git

1. Clone the Repository

git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git

cd YOUR-REPOSITORY

2. Backend Setup

Navigate to the backend directory:

cd backend

Create a virtual environment:

python -m venv venv

Activate it on Windows:

venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Start the FastAPI server:

uvicorn main:app --reload

API documentation:

"http://127.0.0.1:8000/docs"

3. Frontend Setup

Open another terminal:

cd frontend

Install dependencies:

npm install

Start the development server:

npm run dev

Open the local URL displayed in your terminal.

Note: The commands assume the repository uses "backend/main.py", a "backend/requirements.txt" file, and a Vite frontend. Adjust paths and the ASGI module if your actual project structure differs.

📁 Suggested Repository Structure

Predictive-Maintenance/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── models/
│   ├── services/
│   └── api/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── EDA.ipynb
│
├── .gitignore
└── README.md

Suggested structure only; update it to match the actual repository.

🔮 Future Enhancements

- Integration of live industrial sensor telemetry and IoT data streams.
- Validation and retraining using real industrial datasets.
- Individual prediction explanations using SHAP.
- Model monitoring and data drift detection.
- Automated maintenance scheduling and recommendations.
- Authentication and role-based access control.
- Audit logging for production deployment.

👥 Project Team

Department of Computer Science and Engineering
Atria Institute of Technology
Academic Year: 2026–2027

Team Member| USN| Contribution
Tauqeer Ahmed| 1AT24CS237| Model Training and Benchmarking
Tejaswini V C| 1AT24CS238| Feature Engineering and Validation
Udayshankar Mahato| 1AT24CS240| EDA, Analytics and Visualization
Umam Khan| 1AT24CS241| AI Integration, FastAPI and System Integration

Project Guides:

- Prof. Hajeera Nikhat Khanam
- Prof. Geetha N

⚠️ Limitations

- The current implementation uses historical synthetic data.
- Live industrial sensor integration is not implemented.
- Real-world machine validation is still required.
- Predictions are intended for decision support and do not replace engineering inspections.

📚 References

- Microsoft Azure Predictive Maintenance Dataset
- LightGBM Documentation: https://lightgbm.readthedocs.io/
- Scikit-learn Documentation: https://scikit-learn.org/
- FastAPI Documentation: https://fastapi.tiangolo.com/
- React Documentation: https://react.dev/
- Vite Documentation: https://vite.dev/
