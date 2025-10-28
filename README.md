🛡️ CyberRisk – The Credit Score for Cybersecurity

A comprehensive full-stack cybersecurity assessment platform that generates risk scores for organizations — like a credit score, but for security.
Built with a React frontend and a Spring Boot backend (H2 database), CyberRisk helps organizations assess, score, and strengthen their cybersecurity posture.

🎯 Project Overview

CyberRisk is a modern SaaS-style application that helps organizations:

Assess their cybersecurity readiness via automated scanning simulations

Score their security posture (0–100) using a weighted algorithm

Recommend practical fixes to reduce risk

Track improvement trends through interactive dashboards

🏗️ Architecture
CyberRisk/
├── cyberrisk-frontend/ # React + TailwindCSS Frontend
│ ├── src/
│ │ ├── components/ # Reusable UI components
│ │ ├── services/ # API integration and data handling
│ │ └── App.jsx # Main React entry point
│ └── package.json
├── cyberrisk-backend/ # Spring Boot Backend (H2 Database)
│ ├── src/main/java/
│ │ ├── controller/ # REST API endpoints
│ │ ├── service/ # Core business logic
│ │ ├── repository/ # Data layer using JPA
│ │ ├── model/ # Entity classes
│ │ ├── security/ # JWT authentication
│ │ └── dto/ # Data transfer objects
│ └── pom.xml
└── README.md

🚀 Quick Start
Prerequisites

Java 17+

Node.js 16+

Maven

1. Clone the Repository
   git clone <repository-url>
   cd CyberRisk

2. Backend Setup
   cd cyberrisk-backend
   mvn clean install
   mvn spring-boot:run

Backend runs on localhost:8080/api

3. Frontend Setup
   cd cyberrisk-frontend
   npm install
   echo "REACT_APP_BACKEND_URL=http://localhost:8080/api" > .env
   npm start

Frontend runs on localhost:3000

🌐 Access Points

Main Application: localhost:3000
Backend API: localhost:8080/api
H2 Database Console: localhost:8080/api/h2-console

JDBC URL: jdbc:h2:mem:cyberrisk

Username: sa

Password: password

🔐 Authentication

Admin User:

Username: admin

Password: admin123

Regular User:

Username: user

Password: user123

Users can register through the frontend with validations for:

Unique username and email

Password strength

Role-based access (USER / ADMIN)

💡 Core Features
🔍 Vulnerability Scanning

Simulated scanning logic for demo

Instant results generation

Visualized progress

📊 Risk Analysis

Weighted scoring algorithm (0–100)

Categorized risk levels (Low / Medium / High / Critical)

Trend visualization

🧠 Recommendations

Auto-generated prioritized actions

Estimated effort and cost

Security impact rating

📈 Reporting & Analytics

Risk history tracking

Scan comparison charts

Admin-level system insights

🧰 Admin Dashboard

User management

Scan monitoring

Analytics overview

🔧 API Endpoints
Authentication

POST /api/auth/login

POST /api/auth/register

GET /api/auth/health

Scanning

POST /api/scan/perform

GET /api/scan/history

GET /api/scan/{id}

Reporting

GET /api/report/my-reports

GET /api/report/comprehensive

Admin

GET /api/admin/stats

GET /api/admin/users

🗄️ Database Schema (H2 In-Memory)
Users Table
Column Type Description
id Long Primary Key
username String Unique username
email String Unique email
password String Encrypted (BCrypt)
role Enum USER / ADMIN
created_at Timestamp User registration time
Scan Results Table
Column Type Description
id Long Primary Key
user_id Long Linked user
organization String Organization name
domain String Target domain
risk_score Integer 0–100 score
risk_level String Low/Medium/High/Critical
recommendations Text List of improvement actions
🔒 Security Features

JWT Authentication

Password hashing (BCrypt)

Role-based access control

Input validation

Spring Security filters

CORS configuration for React

🧪 Testing

Start backend → mvn spring-boot:run

Start frontend → npm start

Log in using demo credentials

Run a new scan and view results

Check risk dashboard and scan history

🚀 Deployment
Backend (Spring Boot)
mvn clean package
java -jar target/cyberrisk-backend-1.0.0.jar

Frontend (React)
npm run build

Serve the /build directory with any static hosting tool.

🧰 Tech Stack

Frontend: React, TailwindCSS, Axios
Backend: Spring Boot 3.2, Java 17
Database: H2 In-Memory
Authentication: Spring Security + JWT
Build Tools: Maven, npm
Version Control: Git & GitHub

🔮 Future Enhancements

Real vulnerability scanning module

Machine learning-based risk prediction

Multi-user organization setup

Automated PDF report generation

Cloud deployment (AWS / Azure)

👩‍💻 Developer

Name: Samidha Lade
Role: Full Stack Developer
Institution: SRM Institute of Science and Technology, Kattankulathur

Responsibilities:

Designed and developed full-stack architecture (React + Spring Boot)

Built REST APIs, JWT authentication, and H2 schema

Developed responsive React UI with TailwindCSS

Implemented backend services, scoring logic, and analytics dashboard

Managed integration, testing, and documentation

📄 License

Licensed under the MIT License.

🤝 Contributing

Fork the repository

Create a feature branch

Commit and push changes

Submit a Pull Request

📞 Support

For any issues or improvements:

Open an issue in the repository

Contact the developer team
email: samidhalade@gmail.com
LinkedIn: https://www.linkedin.com/in/samidhalade/

---

**Built with ❤️ for cybersecurity professionals**

_"Safer Tomorrow. Smarter Defense. Fewer Hacks."_
