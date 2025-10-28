🛡️ CyberRisk – Demo Version (Full AI + Web Integration)

An advanced AI-powered cybersecurity risk analysis platform built with Node.js, H2 Database, and Python, featuring real-time threat detection, data visualization, and intelligent risk scoring.

🎯 What's Special in This Version

✅ AI Integration: Python ML model for predicting threat severity
✅ Backend: Node.js + Express with H2 in-memory database
✅ Frontend: HTML, CSS, JavaScript, and Bootstrap — fully responsive
✅ Visualization: Dynamic dashboard with live risk analytics
✅ Cross-Tech Stack: Connects AI, backend APIs, and frontend in one system

🚀 Quick Start (All Components)
Step 1: Clone the Repository
git clone <your-repo-path>
cd CyberRisk

Step 2: Start the Backend
cd backend
npm install
npm start

Backend runs on localhost:8080

Step 3: Run the AI Model
cd ai-model
python ai_model.py

AI model runs on localhost:5000

Step 4: Launch the Frontend
cd frontend
python3 -m http.server 3000

Frontend runs on localhost:3000

🌐 Access Points

Frontend: localhost:3000
Backend API: localhost:8080/api
AI Service: localhost:5000/predict
Database: H2 in-memory database (auto starts with backend)

🔐 Demo Credentials

Admin User
Username: admin
Password: admin123

Regular User
Username: user
Password: user123

🎮 How to Use

Open the frontend in your browser.

Log in using the demo credentials.

Navigate to the dashboard to view real-time analytics.

Start a new scan to analyze a domain or organization.

Review results, risk score, and recommended actions.

🏗️ Project Structure
CyberRisk/
├── frontend/ # UI built with HTML, CSS, JS
│ ├── index.html
│ ├── dashboard.html
│ ├── styles.css
│ └── script.js
├── backend/ # Node.js backend
│ ├── server.js
│ ├── routes/
│ └── models/
├── ai-model/ # Python AI model for risk prediction
│ ├── ai_model.py
│ ├── model.pkl
│ └── requirements.txt
└── README-DEMO-SIMPLE.md

🎨 Features Included
Frontend

Responsive dashboard design

Real-time threat visualization

Threat history and details page

Clean Bootstrap-based layout

Backend

RESTful APIs for scans and users

JWT authentication system

H2 in-memory database for data storage

Connection to Python AI service

AI Layer

Machine learning model for threat prediction

Risk scoring algorithm (0–100)

JSON-based data exchange with backend

🎯 Demo Workflow

Start the backend server.

Run the Python AI model.

Launch the frontend.

Log in using credentials.

Run a new scan and view results.

🔍 Troubleshooting

Backend not starting – Check Node.js version and ensure port 8080 is free.
AI model error – Install dependencies using pip install -r requirements.txt.
H2 database issues – The database starts automatically with the backend.
Port conflicts – Change ports in the scripts if already in use.

📊 What You’ll See
Landing Page

Project overview, intro, and start button

Dashboard

Risk trends, total scans, and severity analytics

Results Page

Risk scores (0–100)

Vulnerability classification

Recommendations for mitigation

🎓 Perfect For

College and hackathon demos

AI + Full Stack portfolio showcase

Resume and GitHub portfolio projects

Cybersecurity and data analytics learning

🚀 Ready to Demo

CyberRisk is fully functional and ready for:

Live presentations

College project evaluations

Technical demos

Cybersecurity learning sessions

---

Built with ❤️ for easy demonstration and learning

"Safer Tomorrow. Smarter Defense. Fewer Hacks."
