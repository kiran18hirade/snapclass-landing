# SnapClass – AI-Powered Attendance System Landing Page

A modern, responsive landing page for **SnapClass**, an AI-powered student attendance management system. The website introduces the platform, highlights its key features, explains teacher and student workflows, and provides a link to launch the main attendance application.

## 🌐 Live Application

[Launch SnapClass](https://snapclass-presenty.streamlit.app/)

## 📌 About the Project

SnapClass aims to simplify classroom attendance using AI-based face and voice recognition.

This repository contains the **landing page** for the SnapClass platform. It provides visitors with an overview of the application, its features, workflows, and technology stack.

The landing page is built using Flask, HTML, CSS, and JavaScript.

## ✨ Features

- **Modern Landing Page:** A visually appealing homepage introducing SnapClass.
- **AI Face Analysis:** Highlights the face-recognition attendance workflow.
- **Voice-Based Attendance:** Introduces sequential voice identification.
- **QR-Based Enrollment:** Explains how students can join subjects using QR codes or enrollment links.
- **Teacher Workflow:** Demonstrates login, dashboard, subject creation, attendance, and record management.
- **Student Workflow:** Demonstrates enrollment, biometric registration, and the student dashboard.
- **Technology Overview:** Displays the technologies used by the SnapClass platform.
- **Interactive UI:** Includes scroll-based reveal animations and navigation links.
- **Application Integration:** Provides direct links to the main SnapClass application.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework and page rendering |
| HTML5 | Website structure |
| CSS3 | Styling, layout, and responsiveness |
| JavaScript | Interactive elements and scroll animations |
| Jinja2 | Dynamic template rendering |
| Gunicorn | Python WSGI server |
| Vercel | Deployment configuration |

## 📂 Project Structure

```text
ai-attendance-project-landing/
│
├── app.py
├── requirements.txt
├── vercel.json
├── README.md
│
├── templates/
│   └── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    ├── js/
    │   └── script.js
    │
    ├── fonts/
    │   └── chison.ttf
    │
    └── img/
        ├── app_logo.png
        ├── logo.png
        ├── demo/
        │   ├── snap-landing.png
        │   ├── snap-student.png
        │   ├── snap-teacher.png
        │   └── workflow screenshots
        │
        └── other image assets
```

## ⚙️ Installation and Setup

Follow these steps to run the landing page locally.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd ai-attendance-project-landing
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

The landing page will be available at:

```text
http://127.0.0.1:5002/
```

## 🖥️ Website Sections

### 1. Home Section
Introduces SnapClass with a prominent heading and links to the main attendance application.

### 2. Innovative Features
Highlights the main platform capabilities:
- AI Face Analysis
- Sequential Voice ID
- QR-Driven Enrollment

### 3. Teacher's Journey
Explains the teacher workflow, including:
- Secure Login
- Interactive Dashboard
- Course Management
- Face Recognition Attendance
- Voice Recognition Attendance
- Attendance Records

### 4. Technology Stack
Introduces the technologies behind the SnapClass platform, including Flask, Streamlit, Dlib, Resemblyzer, Librosa, and Supabase.

### 5. Student's Journey
Explains student enrollment, biometric registration, and attendance tracking through the student dashboard.

## 🚀 Deployment

The repository includes a `vercel.json` configuration for deploying the Flask application on Vercel using its Python runtime.

To deploy:

1. Push the project to a GitHub repository.
2. Import the repository into Vercel.
3. Configure the project for deployment.
4. Deploy the application.

The main SnapClass attendance application is linked separately through the landing page.

## 🔗 Main Application

[SnapClass – AI Attendance Application](https://snapclass-presenty.streamlit.app/)

## 👩‍💻 Project

**SnapClass – Making Attendance Faster Using AI**

A project focused on simplifying classroom attendance through face recognition, voice recognition, and digital enrollment workflows.

---
