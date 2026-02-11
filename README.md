ATS-Checker 🚀

📌 What is ATS-Checker?

ATS-Checker is an AI-driven web application that analyzes resumes and evaluates how well they perform against Applicant Tracking Systems (ATS) used by companies during hiring.

It helps job seekers:

Understand why resumes get rejected

Improve keyword relevance, formatting, and structure

Increase their chances of getting shortlisted

This project focuses on clarity, actionable feedback, and privacy, making it ideal for students and professionals.

🎯 Why ATS-Checker?

Most resumes fail before a human sees them. ATS-Checker solves this by:

✔ Scoring resumes like real ATS systems
✔ Highlighting weak areas clearly
✔ Giving AI-generated improvement suggestions
✔ Keeping all data local & private

✨ Key Features
🔍 AI Resume Analysis

Upload resumes in PDF, DOCX, or TXT

AI evaluates:

Formatting

Keywords

Experience relevance

ATS compatibility

Generates an overall score (0–100)

📊 Detailed Scorecard

Color-coded category scores

Clear status labels:

Excellent

Needs Improvement

Critical

Easy-to-understand visual breakdown

💡 Smart AI Suggestions

Category-wise improvement tips

Clear explanation why something needs improvement

Before vs After examples

Expandable sections for focused learning

📁 Resume History Management

All data stored locally in browser

Features:

Search past resumes

Sort by date or score

Mark favorites ⭐

Export suggestions as text report

Delete individual or all entries

📈 Built-in Analytics

Average ATS score

Highest score achieved

Total resumes analyzed

🎨 Modern & Responsive UI

Fully responsive design

Smooth animations

Tab-based workflow (Upload → Analysis)

Toast notifications using Sonner

🔐 Privacy & Security

No resume data stored on servers

No cloud database

No tracking or analytics

Resume processing happens locally or in memory

🧑‍💻 Tech Stack
Frontend

React + Vite

React Router DOM

Lucide Icons

Sonner (notifications)

React Dropzone (file uploads)

PDF.js (PDF parsing)

Date-fns

Backend

Node.js

Express.js

Groq SDK (AI analysis)

CORS

dotenv

Mammoth (DOCX parsing)

📂 Project Structure
ATS-Checker/
│
├── backend/
│   ├── src/
│   │   ├── index.js        # Express server entry point
│   │   ├── services/       # AI logic & resume analysis
│   │   └── utils/          # Helper utilities
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Main application pages
│   │   ├── services/       # API calls
│   │   └── utils/          # Local storage & parsers
│   ├── package.json
│   └── vite.config.js
│
├── README.md
└── .gitignore

⚙️ Backend Setup
Prerequisites

Node.js (v16+)

npm

Installation
cd backend
npm install

Environment Variables

Create a .env file:

PORT=4000

Run Server
npm start


Server runs on:

http://localhost:4000

🔌 Backend API Endpoints
Analyze Resume

POST /api/analyze-resume

{
  "resumeText": "Resume content"
}


Response:

{
  "overallScore": 85,
  "categories": {
    "formatting": 90,
    "keywords": 80,
    "experience": 85
  }
}

Resume Suggestions

POST /api/resume-suggestions

{
  "resumeText": "Resume content"
}

File Parsing

POST /api/parse-file

Accepts DOCX / TXT files

Extracts raw resume text

🖥️ Frontend Setup
cd frontend
npm install
npm run dev


Runs on:

http://localhost:3000

🧪 Available Scripts
Backend

npm start – Run server

Frontend

npm run dev – Development

npm run build – Production build

npm run preview – Preview build

npm run lint – Code quality check

🚀 Future Improvements

Job-description based resume matching

Skill gap analysis

Resume keyword heatmap

Multi-language resume support

Export optimized resume suggestions as PDF

📄 License

This project is licensed under the ISC License.