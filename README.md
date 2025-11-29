📚 BookRec-Summarizer: AI-Powered Book Recommendation & Summarization System

A complete intelligent system that helps users discover books they’ll love and instantly understand what a book is about—powered by machine learning, natural language processing, and a clean user interface.

This project is designed to assist readers, students, and book enthusiasts by offering personalized recommendations, quick summaries, and an interactive platform for exploring books.

✨ Key Features
🔍 Personalized Book Recommendations

Uses similarity-based machine learning models (Scikit-learn) to recommend books based on:

User input book title

Content similarity

Rating patterns

Collaborative filtering logic

📄 Instant AI Summaries

Automatically generates:

Short, meaningful summaries

Quick insights for decision making

Helps users understand a book before reading

🧠 Hybrid Backend Architecture

This system uses a powerful combination of:

Flask (Python) → ML models & summarization engine

Node.js → Main backend, API routing, user request handling

This architecture enables clean separation of logic and makes the system scalable.

🎨 Modern & Clean Frontend

Built using:

HTML5, CSS3, and Vanilla JavaScript

Clean UI

Fast & responsive design

Easy search and recommendation interface

⚙️ How the System Works

A microservice architecture is used to keep ML isolated and scalable.

[ User ]
   ↓
[ Frontend UI – HTML/CSS/JS ]
   ↓
[ Node.js Server – API Gateway ]
   ↓ (REST API calls)
[ Flask ML Service – Python ]
   ↓
[ Recommendation + Summary Response ]

🧩 Responsibilities:
✔ Frontend

Displays books, takes user input, and shows results.

✔ Node.js Backend

Handles routes

Receives user requests

Sends requests to Flask ML microservice

Returns output to frontend

✔ Flask ML Service

Runs machine learning models

Calculates similarity scores

Generates summaries

Returns JSON results

🛠️ Tech Stack Used
Frontend

HTML

CSS

JavaScript

Backend

Node.js

Express.js

Flask

Machine Learning

Scikit-learn

Pandas

NumPy

Cosine Similarity

TF-IDF

Database

You may specify your storage:
✔ CSV files
✔ MongoDB / PostgreSQL (optional enhancement)

🚀 Getting Started
🔧 Prerequisites

Make sure the following are installed:

Tool	Version
Node.js	v18+
Python	v3.9+
pip	Latest
Git	Latest
🖥️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/mdevansh393/book_recommendation.git
cd book_recommendation

2️⃣ Setup Flask ML Service (Python)
cd flask-backend

# Create virtual environment
python -m venv venv

# Activate
# Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start Flask
flask run


Flask usually runs at: http://127.0.0.1:5000

3️⃣ Setup Node Backend (JavaScript)

Open a new terminal:

cd node-backend

npm install
npm start


Node server usually runs at: http://localhost:3000

4️⃣ Open the Application

Go to:
👉 http://localhost:3000

Your book recommender + summarizer will now be live!

📁 Project Structure
BookRec-Summarizer
│
├── flask-backend/
│   ├── app.py
│   ├── models/
│   ├── data/
│   ├── requirements.txt
│
├── node-backend/
│   ├── server.js
│   ├── routes/
│   ├── package.json
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── README.md

🧪 Future Enhancements (Recommended)

✔ Add user login system
✔ Store favorites and reading history
✔ Use a real database instead of CSV files
✔ Add genre-wise filtering
✔ Add book cover recognition from camera
✔ Add a chatbot for book discussions
✔ Deploy on Vercel, Render, or AWS

🤝 Contributing

Contributions are welcome! Follow these steps:

Fork the repository

Create a feature branch

git checkout -b feature/NewFeature


Commit changes

git commit -m "Added new feature"


Push to GitHub

git push origin feature/NewFeature


Open a Pull Request

📧 Contact

Devansh Mishra
📍 India
📩 Email: mdevansh393@gmail.com

🔗 GitHub: https://github.com/mdevansh393

🔗 LinkedIn: (share your profile, I can add it here)

🌐 Project Link

👉 https://github.com/mdevansh393/book_recommendation
