🛡️ CyberRisk - Simplified Version (No MongoDB / React Required!)

A complete full-stack cybersecurity risk assessment platform that runs entirely with just Java — no MongoDB, Node.js, or React needed!

🎯 What's Different in This Version

✅ Backend: Spring Boot with H2 in-memory database (no MongoDB needed)
✅ Frontend: Pure HTML / CSS / JavaScript (no React or Node.js)
✅ Database: H2 in-memory database (auto starts with the app)
✅ Dependencies: Only Java 17+ and Maven required

🚀 Quick Start (Super Easy!)
Step 1: Check Java Installation
java -version

You should see Java 17 or higher installed.

Step 2: Run the Application

# Make the startup script executable

chmod +x start-simple.sh

# Start everything in one go

./start-simple.sh

That’s it! The application will automatically:

✅ Start the Spring Boot backend

✅ Initialize the H2 database in memory

✅ Start a simple frontend web server

✅ Open the app in your browser

🌐 Access Points

Main Application: localhost:3000

Backend API: localhost:8080/api

H2 Database Console: localhost:8080/api/h2-console

JDBC URL: jdbc:h2:mem:cyberrisk

Username: sa

Password: password

🔐 Demo Credentials

Admin User:

Username: admin

Password: admin123

Regular User:

Username: user

Password: user123

🎮 How to Use

1. Landing Page

Visit localhost:3000

Click “Get Started” to log in

Use the demo credentials

2. Dashboard

View your current risk score

Check scan history and stats

Click “New Security Scan” to run a new analysis

3. Perform a Scan

Enter organization name (e.g., TechCorp)

Enter target domain (e.g., techcorp.com)

Click Start Scan

Wait 2–3 seconds for simulation

View results and AI-generated recommendations

4. View Results

Risk score (0–100)

Risk level (Low / Medium / High / Critical)

Detailed vulnerabilities

Priority-based recommendations

Estimated cost and mitigation timeline

🏗️ Project Structure
CyberRisk/
├── frontend/ # HTML / CSS / JS Frontend
│ ├── index.html # Main UI page
│ ├── styles.css # App styling
│ └── script.js # Core functionality
├── cyberrisk-backend/ # Spring Boot Backend
│ ├── src/main/java/ # Java source code
│ ├── pom.xml # Maven dependencies
│ └── target/ # Compiled JAR files
├── start-simple.sh # Easy startup script
└── README-SIMPLE.md # This file

🔧 Manual Setup (If Script Doesn’t Work)
Backend (Terminal 1)
cd cyberrisk-backend

# Run directly with Maven

mvn spring-boot:run

# OR build and run the JAR

mvn clean package
java -jar target/cyberrisk-backend-1.0.0.jar

Frontend (Terminal 2)
cd frontend

# Option 1: Python simple server

python3 -m http.server 3000

# Option 2: PHP server

php -S localhost:3000

# Option 3: Open directly in browser

start index.html # Windows
open index.html # macOS

🎨 Features Included
Frontend Features

✅ Clean, responsive design

✅ Animated risk score visualization

✅ Interactive “Company A” demo scenario

✅ Login / Register forms

✅ Dashboard with scan history

✅ Real-time scanning simulation

✅ Cybersecurity-themed UI

Backend Features

✅ JWT authentication system

✅ User management

✅ Vulnerability scanning simulation

✅ Risk scoring algorithm (0–100)

✅ AI-like recommendation generation

✅ Scan history tracking

✅ Admin dashboard

✅ H2 database console

🎯 Demo Workflow

Start the app: ./start-simple.sh

Open your browser: localhost:3000

Log in: admin/admin123 or user/user123

Perform a scan: Enter organization and domain

View results: Risk score and recommendations

Explore dashboard: Review scan history and analytics

🔍 Troubleshooting
Backend Won’t Start

Check Java version: java -version

Ensure port 8080 is not already in use

Review console output for specific errors

Frontend Won’t Load

Try opening frontend/index.html manually

Ensure port 3000 is free

Change port if needed: python3 -m http.server 3001

Database Issues

H2 database starts automatically

Access at: localhost:8080/api/h2-console

Note: The database resets each time the app restarts

📊 What You’ll See
Landing Page

Hero section with animated background

“Why It Matters” section with statistics

“How It Works” 3-step explanation

Interactive demo area

Dashboard

Real-time risk score visualization

Scan history and system statistics

Quick action buttons and smooth navigation

Scan Results

Risk score (0–100) with color-coded meter

Risk classification (Low, Medium, High, Critical)

List of detected vulnerabilities

Prioritized recommendations

Estimated cost and fix timeline

🎓 Perfect for College Projects

This simplified version is ideal for:

✅ Easy demonstration (runs with just Java)

✅ No complex database or dependencies

✅ Fully functional, professional-grade project

✅ Great UI for viva and presentation

✅ Portable and runs on any system

✅ Easy to explain architecture and workflow

🚀 Ready to Demo!

The application is 100% functional and ready for:

✅ College presentations

✅ Technical demos

✅ Viva voce explanations

✅ Architecture walkthroughs

✅ Portfolio showcases

## Just run ./start-simple.sh — and you’re ready to go!

**Built with ❤️ for easy deployment and demonstration**

_"Safer Tomorrow. Smarter Defense. Fewer Hacks."_
