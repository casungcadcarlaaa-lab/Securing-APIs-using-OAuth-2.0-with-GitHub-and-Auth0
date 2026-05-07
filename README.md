# Securing APIs using OAuth 2.0 with GitHub

This project is a simple Flask web application that demonstrates how to implement **OAuth 2.0** authentication using GitHub. It allows users to log in with their GitHub account, view their profile data in JSON format, and securely log out.

## 📁 Project Structure
- `app.py`: The main Python application containing the Flask routes and OAuth logic.
- `requirements.txt`: A list of Python libraries needed to run the app.
- `/screenshots`: Folder containing visual proof of the development tasks.

## 🚀 How to Run the Project

1. **Install Dependencies** Open your terminal and run:
   ```bash
   pip install -r requirements.txt
   Configure GitHub Credentials Ensure your client_id and client_secret are correctly set in app.py under the github.register section.

Start the Application Run the following command:

Bash
python app.py
Access the App Open your browser and navigate to:

http://localhost:5000/login

🛠️ Implementation Details
OAuth Provider: GitHub

Backend Framework: Flask (Python)

Library: Authlib (for OAuth integration)

Security: Implements the Authorization Code Flow to protect user credentials.

📝 Activity Tasks Completed
[x] GitHub OAuth App Setup

[x] Dependencies Installation

[x] Flask Application Initialization

[x] Login and Callback Routes

[x] Protected Profile API

[x] Logout Logic with User Feedback


---

### 💡 Why this README works:
* **Checklist:** The "Activity Tasks Completed" section shows your instructor that you followed the assignment instructions exactly.
* **Clear Instructions:** Anyone can download your code and know exactly how to run it without asking you.
* **Structure:** It matches the folder structure you are going to upload to GitHub.

**One final reminder:** Before you push this to GitHub, double-check that your `/screensho