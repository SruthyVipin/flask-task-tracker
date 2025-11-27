# Daily Task Tracker – Flask Web App

This is a simple Daily Task Tracker application created using Python Flask.  
The app allows users to:

- Add tasks
- Complete tasks
- Delete tasks
- View tasks

I made this project as part of a learning assignment for Flask and deployment.

---

## Features

- Add new tasks
- Mark tasks as completed
- Delete tasks
- Uses SQLite database
- Simple and clean user interface

---

## Project Structure

templates/
└── index.html
app.py
Procfile
README.md
requirements.txt


---

## How to Run Locally

### 1. Install dependencies

pip install -r requirements.txt

### 2. Run the Flask app

python app.py

Then open in browser:
http://127.0.0.1:5000


---

## Deployment (Render)

Steps to deploy:

1. Push project to GitHub
2. Go to Render.com
3. Create new Web Service
4. Connect GitHub repo
5. Build command:
   pip install -r requirements.txt

6. Start command:

   gunicorn app:app

7. Deploy the app

## What I Learned

- How to build a Flask web app
- How to use templates (HTML + Jinja2)
- How to store data using SQLite
- How to deploy on Render
- How to use PyCharm terminal

---

## Developer

Sruthy K S

