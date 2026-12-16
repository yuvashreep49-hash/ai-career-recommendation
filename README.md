AI-Based Career Recommendation System

Project Overview

The AI-Based Career Recommendation System is a web application developed to help students identify suitable career paths based on their academic background, technical skills, soft skills, interests, certifications, and project experience. The system analyses the information provided by students and recommends the top three matching career options. It also identifies missing skills, helping students understand what they need to improve for their preferred career paths.

Key Features :

Student Profile: Collects academic details, skills, interests, certifications, and experience.
Career Recommendations: Suggests the top three career options based on the student's profile.
Match Score: Displays an overall matching percentage for each recommended career.
Skill Gap Analysis: Identifies missing technical and soft skills.
Student History: Stores previously submitted student profiles.
Recommendation History: Allows users to view recommendations generated for previous student profiles.

How It Works :

Students enter their academic and personal skill details through the frontend.
The profile information is sent to the backend using a REST API.
The backend compares the student's profile with predefined career requirements.
A weighted matching algorithm calculates scores for different career options.
The top three recommendations and missing skills are displayed.
Student profiles and recommendation results are stored in PostgreSQL for future access.

Technologies Used : 

Frontend: React, TypeScript, HTML, CSS
Backend: Python, FastAPI
Database: PostgreSQL
Database Integration: SQLAlchemy
Data Processing: Pandas, NumPy
Machine Learning: Scikit-learn (model experimentation)

Work Done Behind the Project : 

Explored and analysed a career-related dataset.
Performed data cleaning and preprocessing.
Examined dataset features and their relationships.
Created career requirement mappings for different job roles.
Developed a weighted recommendation algorithm.
Implemented skill matching and missing-skill identification.
Developed REST API endpoints using FastAPI.
Integrated PostgreSQL to store student profiles and recommendations.
Built a React and TypeScript frontend with profile submission, recommendation display, and student history navigation.
Connected the frontend and backend to create a working full-stack application.

Project Structure : 

career_recommendation/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── recommendation.py
│   ├── career_skills.py
│   └── requirements.txt
│
├── dataset/
│   ├── Career_Path_Dataset_with_Career.csv
│   └── cleaned_career_dataset.csv
│
├── saved_model/
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   └── main.tsx
│   └── package.json
│
└── README.md

Project Outcome

The project provides a working full-stack application that connects student profile collection, career matching, skill gap identification, and database-based history management in one system. It also provided practical experience in Python programming, API development, database integration, frontend development, data preprocessing, and recommendation system implementation.
