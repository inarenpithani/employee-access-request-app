# Employee Access Request Management System

## Project Overview
The Employee Access Request Management System is a Flask-based web application that allows employees to request access to company systems. Managers can review requests and approve or reject them through a dashboard.

## Features
- Employee access request submission
- SQLite database integration
- Manager dashboard
- Total, Pending, Approved, and Rejected request counts
- Approve and Reject functionality
- Request status tracking
- Request creation and review timestamps
- Manager name tracking
- Automated tests using pytest

## Technologies Used
- Python
- Flask
- SQLite
- HTML
- CSS
- Pytest
- Git and GitHub

## Project Structure

```text
access-request-app/
│
├── app.py
├── access_requests.db
├── README.md
├── templates/
│   ├── index.html
│   └── requests.html
│
├── static/
│   └── style.css
│
└── tests/
    └── test_app.py
```

## Installation and Setup

1. Clone the repository:

```bash
git clone <your-github-repository-url>
```

2. Navigate to the project folder:

```bash
cd access-request-app
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the virtual environment (Git Bash):

```bash
source venv/Scripts/activate
```

5. Install dependencies:

```bash
pip install Flask pytest
```

## Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000/
```

## Run Automated Tests

```bash
pytest -v
```

The project currently has three automated tests, and all three are passing.

## AI Usage

AI tools were used as development assistance during this project.

- Understanding Flask application structure and concepts.
- Getting guidance on SQLite database integration.
- Debugging Python and pytest errors.
- Improving HTML and CSS styling.
- Understanding application testing and documentation.

The application was implemented, tested, and verified by the developer.

## Author
Employee Access Request Management System
