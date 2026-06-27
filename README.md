# To-Do List App

A complete, simple, and beginner-friendly To-Do List CRUD web application built with Python Flask. Features a sleek, modern, glassmorphism-inspired dark UI.

## Features (CRUD)
- **Create**: Add a new task with title, description, and status.
- **Read**: View all tasks on the dashboard, ordered by creation date.
- **Update**: Edit existing task details or toggle its status between Pending and Completed.
- **Delete**: Remove a task from the list completely.

## Technologies Used
- **Backend**: Python, Flask, Flask-SQLAlchemy, SQLite (local) / PostgreSQL (production)
- **Frontend**: HTML5, CSS3, Bootstrap 5, Jinja2 Templates
- **Deployment**: Gunicorn (WSGI server), ready for Render

## Project Structure
```text
todo-crud-app/
│
├── app.py                 # Main Flask application and routes
├── requirements.txt       # Python dependencies
├── .gitignore             # Git ignore file
├── README.md              # Project documentation
├── templates/             # HTML templates (Jinja2)
│   ├── base.html          # Base layout
│   ├── index.html         # Homepage / Task list
│   ├── add_task.html      # Add task form
│   └── edit_task.html     # Edit task form
└── static/
    └── style.css          # Custom styling (Glassmorphism & Dark mode)
```

## Local Installation Steps

1. **Clone the repository or download the source code.**
2. **Navigate to the project directory**:
   ```bash
   cd todo-crud-app
   ```
3. **Create a virtual environment**:
   ```bash
   python -m venv venv
   ```
4. **Activate the virtual environment**:
   - Windows: `venv\Scripts\activate`
   - Mac/Linux: `source venv/bin/activate`
5. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## How to Run the Application (Locally)

1. **Start the Flask server**:
   ```bash
   python app.py
   ```
2. **Open your browser** and visit:
   [http://127.0.0.1:5000](http://127.0.0.1:5000)

## GitHub Upload Steps

1. Initialize git in the project directory: `git init`
2. Add all files: `git add .`
3. Commit changes: `git commit -m "Initial commit"`
4. Create a new repository on GitHub.
5. Link remote repository: `git remote add origin <your-github-repo-url>`
6. Push to GitHub: `git push -u origin main`

## Render Deployment Steps

1. Create an account on [Render](https://render.com).
2. Click **New +** and select **Web Service**.
3. Connect your GitHub account and select your repository.
4. Use the following settings:
   - **Name**: `todo-crud-app` (or any preferred name)
   - **Language**: `Python`
   - **Branch**: `main`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
5. (Optional but recommended) Add an Environment Variable:
   - Key: `DATABASE_URL` (You can provision a free PostgreSQL DB on Render and paste the Internal/External URL here).
6. Click **Create Web Service**.

## Live URL
[Your Render Live URL Here]

## GitHub Repository
[Your GitHub Repository URL Here]
