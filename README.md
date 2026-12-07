# 📋 Task Manager — Flutter To-Do List App

> A full-stack mobile task management application built with **Flutter**, **PHP**, and **MySQL**, developed as a project for the *Mobile Programming (Flutter)* course at Palestine Technical University.

---

## 📖 Overview

**Task Manager** is a cross-platform mobile application that enables users to efficiently create, manage, and track their daily tasks. It provides a clean, intuitive interface with full **CRUD** (Create, Read, Update, Delete) functionality, backed by a secure authentication system so that each user manages their own private task list. All data is persisted in a MySQL database through a PHP REST-like API, so users can access their tasks across sessions and devices.

The app was built to demonstrate core mobile development concepts: stateful UI management, form handling, multi-screen navigation, user authentication, and real-time database integration — all wrapped in a clean, modular Flutter architecture using **Provider** for state management.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **User Authentication** | Secure Login and Sign Up using username, email, and password. |
| ✅ **Task Management** | Add, view, edit, and delete tasks with a simple, responsive UI. |
| 🔄 **Completion Toggle** | Mark a task as done or pending with a single tap. |
| 👤 **Profile Screen** | Displays the signed-in user's info along with a quick summary of completed vs. pending tasks. |
| 💾 **Persistent Storage** | All data is saved to a backend MySQL database in real time via a PHP API. |
| ♻️ **Auto Refresh** | The task list automatically updates after any operation (add, edit, delete, status change). |
| 📱 **Navigation Drawer** | Quick access to Add Task, Profile, and Logout from anywhere in the app. |

---

## 🧭 Application Screens & Workflow

### 1. Login & Sign Up
The entry point of the app. Existing users log in with their email and password, while new users register through the Sign Up screen by providing a username, email, password, and password confirmation.

### 2. Home Screen (My Tasks)
Displays every task fetched from the database using `ListView.builder`. From here the user can:
- Tap the **pencil icon** → opens **Edit Task** screen (pre-filled with the current title).
- Tap the **trash icon** → deletes the task from both the UI and the database.
- Tap the **circular checkbox** → toggles the task's completion status.
- Tap the **floating "+" button** → opens the **Add Task** screen.

All actions above automatically refresh the task list.

### 3. Add / Edit Task
Simple forms that let the user create a new task or update an existing task's title, then submit the change to the database through the API.

### 4. Navigation Drawer
Slides open from the Home screen's app bar. Shows the signed-in user's name at the top and provides quick access to:
- **Add Task**
- **Profile**
- **Logout** (ends the session and returns to the Login screen)

### 5. Profile Screen
Shows the signed-in user's name and email, along with a summary card of **Done** vs. **Pending** tasks. Includes a Logout button and a bottom navigation bar to switch back to Home.

---

## 🏗️ Architecture

The project follows a clean separation between **Frontend (Flutter)**, **Backend (PHP)**, and **Database (MySQL)**:

```
Flutter (UI + Provider)  <--HTTP-->  PHP API (one file per operation)  <--SQL-->  MySQL Database
```

- **Frontend (Flutter/Dart):** Handles UI rendering, user input, and local state.
- **State Management (Provider):** `TaskProvider` holds the in-memory task list and notifies listeners (`notifyListeners()`) whenever tasks change, triggering a UI rebuild.
- **Backend (PHP):** A lightweight API, with a dedicated PHP file per operation (login, signup, get tasks, add task, update title, update status, delete task). Each endpoint communicates with MySQL and returns data as JSON.
- **Database (MySQL):** Stores users and tasks in two relational tables.

---

## 📂 Project Structure

```
flutter_project/
├── lib/
│   ├── main.dart                 # App entry point, MaterialApp & Provider setup
│   ├── Models/                   # Data models (e.g., Task, User)
│   ├── Controllers/
│   │   └── Taskprovider.dart     # ChangeNotifier — holds tasks list & notifyListeners()
│   └── UIData/
│       ├── Login.dart
│       ├── SignUp.dart
│       ├── HomePage.dart
│       ├── AddTaskPage.dart
│       └── EditTaskPage.dart
│
└── htdocs/ToDoListProject/       # Backend (PHP)
    ├── config.php                # Database connection settings
    ├── login.php
    ├── signup.php
    ├── getTasks.php
    ├── addTask.php
    ├── updateTitle.php
    ├── updateStatus.php
    └── deleteTask.php
```

---

## 🗄️ Database Structure

The backend database (`ToDoListProject`) contains two tables:

**Users**

| Column | Type | Notes |
|---|---|---|
| `id` | INT (PK) | Primary key |
| `username` | VARCHAR | Duplicate usernames allowed |
| `password` | VARCHAR | |
| `email` | VARCHAR | |

**Tasks**

| Column | Type | Notes |
|---|---|---|
| `id` | INT (PK) | Primary key |
| `title` | VARCHAR | Task title |
| `isDone` | BOOLEAN | Completion status |

---

## 🛠️ Tech Stack

- **Frontend:** Flutter, Dart
- **State Management:** Provider (`ChangeNotifier`, `notifyListeners()`)
- **Backend:** PHP (one script per API operation)
- **Database:** MySQL
- **Local Dev Environment:** XAMPP (Apache + MySQL), phpMyAdmin

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://flutter.dev) installed and configured
- [XAMPP](https://www.apachefriends.org) (or any Apache + MySQL stack)
- A code editor (VS Code / Android Studio)

### 1. Backend Setup
1. Copy the `htdocs/ToDoListProject` folder into your XAMPP `htdocs` directory.
2. Start **Apache** and **MySQL** from the XAMPP control panel.
3. Open **phpMyAdmin**, create a database named `ToDoListProject`, and create the `users` and `tasks` tables as described above.
4. Review `config.php` and make sure the database connection settings match your local setup.

### 2. Frontend Setup
1. Clone this repository and open the `flutter_project` folder.
2. Install dependencies:
   ```bash
   flutter pub get
   ```
3. In the files making HTTP requests, replace the base URL/IP with **your machine's local IP address** (found via `ipconfig` on Windows) — **do not use `localhost`**, since on a physical device or emulator `localhost` refers to the device itself, not your computer.
4. Run the app:
   ```bash
   flutter run
   ```

---

## ⚠️ Notes & Limitations

- This project was built as an educational exercise for a university course and uses simplified patterns from the course curriculum (e.g., `Provider.of<T>(context)` instead of `Consumer`).
- Passwords are **not hashed** in this version — this is a known limitation suitable for a learning project, not production use.
- Never commit real database credentials or your local IP configuration to a public repository. Consider using a `config.example.php` placeholder instead of the real `config.php` when publishing.

---

## 📌 Conclusion

The Flutter Task Manager application demonstrates core mobile development concepts including stateful UI management, form handling, multi-screen navigation, user authentication, and database integration through an API. The interface supports a full task lifecycle — **display, add, edit, delete, and status update** — with the task list refreshing automatically after every operation.

---



**Zaid Alatrash**
Palestine Technical University — Mobile Programming (Flutter)
Instructor: Dr. Mohammad Safarini
