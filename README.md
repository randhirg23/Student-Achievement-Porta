# Student Achievement Portal (SAP)

A responsive, lightweight web application designed for students and faculty members to track, manage, and verify academic achievements. The project is built entirely using front-end technologies (HTML, CSS, and JavaScript) and uses local browser storage for database persistence.

---

## ✨ Features

### 🎓 For Students
* **Authentication**: Sign Up and Sign In portals.
* **Profile Management**: Customize profile picture, edit name, email, contact info, and education details.
* **Achievements Hub**: Upload certificate/achievement files, view them in a new tab, download files, or delete them.
* **Friends Connect**: Simple portal to view and connect with friends.

### 👩‍🏫 For Faculty
* **Separate Login**: A dedicated portal for faculty sign-in and registration to review student details.

### 🛠️ Developer Tools
* **Local Storage Debugger (`localstorage.html`)**: An integrated utility to view, update, or clear the raw key-value pairs stored in the browser's `localStorage` database.

---

## 📁 Directory Structure

```text
├── .vscode/                 # VS Code settings
│   └── launch.json          # Chrome debugger launch configuration (port 8080)
├── signin.html              # Main Student Login Page
├── studentsignupform.html   # Student Registration Form
├── Facuiltysignin.html      # Faculty Login Page
├── Facuiltysignupform.html  # Faculty Registration Form
├── profile.html             # Student Profile Page
├── accheviments.html        # Achievements Upload and Management Page
├── friends.html             # Friends list page
├── forgetpass.html          # Password recovery page
├── help.html                # Support and help documentation
├── localstorage.html        # Raw database viewer & editor
├── blank.png                # Default profile avatar
└── data.xlsx                # Sample achievements database
```

---

## 💾 Database Architecture

This application uses the browser's native **`localStorage` (Web Storage API)** instead of a traditional back-end database.

* **Database Type**: Key-Value Browser Storage
* **Local Storage Keys**:
  * `"users"`: Array of registered students `[{firstName, lastName, email, phone, password}]`.
  * `"facultyUsers"`: Array of registered faculty accounts.
  * `"profileName"`, `"profileEmail"`, `"profilePhone"`, `"profileEducation"`: Logged-in user's profile details.
  * `"profilePhoto"`: Base64-encoded profile picture.
  * `"achievements"`: Array of uploaded base64 file data `[{name, content}]`.

---

## 🚀 How to Run Locally

To run this application locally and prevent any cross-origin resource sharing (CORS) or storage security limitations, it is recommended to run a lightweight local HTTP server.

### Option 1: Using Node.js (npx)
If you have Node.js installed, open your terminal in the root directory and run:
```bash
npx http-server -p 8080
```
Then, open [http://localhost:8080/signin.html](http://localhost:8080/signin.html) in your browser.

### Option 2: Using Python
If you have Python installed:
```bash
python -m http.server 8080
```
Then, open [http://localhost:8080/signin.html](http://localhost:8080/signin.html) in your browser.

### Option 3: Double-clicking
You can also open `signin.html` directly in any web browser by double-clicking the file, though some browser security policies might limit file reader operations.

---

## 🛠️ Built With

* **HTML5** - Document structure and layout.
* **Vanilla CSS3** - Custom styling, gradients, and layouts.
* **Vanilla JavaScript (ES6)** - Client-side logic, routing, and form validation.
* **Web Storage API (localStorage)** - Client-side persistence.
