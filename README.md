# 🏢 FlexiLeave — Online Leave Management System

FlexiLeave is a web-based **Leave Management System** developed to simplify the process of applying, managing, approving, and tracking employee leave requests.

The system provides separate **User and Admin roles**, allowing employees to submit leave requests while administrators can manage leave applications, departments, tasks, and users from an admin dashboard.

---

## 🚀 Features

### 👤 User Features

* User registration and login
* Secure session-based authentication
* Apply for leave
* View submitted leave requests
* Track leave request status
* View assigned tasks
* Responsive user interface

### 👨‍💼 Admin Features

* Admin login
* Admin dashboard
* View and manage users
* Approve or reject leave requests
* Manage departments
* Assign tasks
* Manage leave-related information
* Monitor application activities

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* PHP

### Database

* MySQL

### Tools

* Git
* GitHub
* VS Code
* XAMPP

---

## 🔐 Role-Based Access Control

FlexiLeave implements role-based access control to provide different functionality to users and administrators.

```text
                    ┌─────────────────┐
                    │      Login      │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Check User Role │
                    └───────┬─┬───────┘
                            │ │
               ┌────────────┘ └────────────┐
               ▼                           ▼
       ┌─────────────────┐         ┌─────────────────┐
       │      USER       │         │      ADMIN      │
       └────────┬────────┘         └────────┬────────┘
                │                           │
                ▼                           ▼
       ┌─────────────────┐         ┌─────────────────┐
       │ Apply for Leave │         │ Manage Leaves   │
       │ View Status     │         │ Approve/Reject  │
       │ View Tasks      │         │ Manage Users    │
       └─────────────────┘         │ Departments     │
                                   │ Assign Tasks    │
                                   └─────────────────┘
```

---

## 🔄 How the System Works

### 1. User Login

Users log in to the system using their credentials.

### 2. Leave Application

After login, a user can submit a leave request through the leave application interface.

### 3. Admin Review

The submitted leave request becomes available in the Admin Dashboard.

### 4. Approval / Rejection

The administrator reviews the request and can either:

* Approve the leave
* Reject the leave

### 5. Status Tracking

The user can view the updated status of their leave request.

### 6. Task Management

Administrators can assign tasks to users and manage task-related information.

### 7. Department Management

Administrators can dynamically manage department information.

---

## 🏗️ Application Architecture

```text
┌──────────────────────────┐
│       User Browser       │
│                          │
│ HTML / CSS / JavaScript  │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│        PHP Backend       │
│                          │
│ Authentication           │
│ Leave Management         │
│ User Management          │
│ Task Management          │
│ Department Management    │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│        MySQL Database    │
│                          │
│ Users                    │
│ Leave Requests           │
│ Departments              │
│ Tasks                    │
└──────────────────────────┘
```

---

## 📂 Project Structure

> Update the folder/file names below according to your actual GitHub repository.

```text
FlexiLeave/
│
├── admin/
│   ├── dashboard.php
│   ├── users.php
│   ├── leaves.php
│   ├── departments.php
│   └── tasks.php
│
├── user/
│   ├── dashboard.php
│   ├── apply-leave.php
│   ├── leave-status.php
│   └── tasks.php
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── config/
│   └── database.php
│
├── index.php
├── login.php
├── register.php
├── logout.php
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_FLEXILEAVE_GITHUB_URL
```

### 2. Move the Project to XAMPP

Copy the project folder into:

```text
C:\xampp\htdocs\
```

Example:

```text
C:\xampp\htdocs\FlexiLeave
```

### 3. Start XAMPP

Open XAMPP Control Panel and start:

```text
Apache
MySQL
```

### 4. Create Database

Open:

```text
http://localhost/phpmyadmin
```

Create a new MySQL database.

Example:

```text
flexileave
```

### 5. Import Database

Import the project's SQL file through phpMyAdmin.

```text
phpMyAdmin
   ↓
flexileave database
   ↓
Import
   ↓
database.sql
```

### 6. Configure Database Connection

Update your PHP database configuration with your local MySQL credentials.

Example:

```php
$host = "localhost";
$username = "root";
$password = "";
$database = "flexileave";
```

> Use the actual database configuration used by your project.

### 7. Run the Application

Open:

```text
http://localhost/FlexiLeave/
```

---

## 🗄️ Database

The application uses **MySQL** for storing and managing application data.

The database handles information related to:

* Users
* Leave requests
* Departments
* Tasks
* User roles
* Other application-specific records

---

## 🔑 Authentication & Authorization

The application uses login/session-based authentication and role-based access control.

```text
User
 │
 ├── Login
 ├── Apply Leave
 ├── View Leave Status
 └── View Tasks


Admin
 │
 ├── Login
 ├── Manage Users
 ├── Manage Leave Requests
 ├── Approve / Reject Leave
 ├── Manage Departments
 └── Assign Tasks
```

---

## 📸 Screenshots

Add screenshots of your application below.

### Login Page

```text
[ Add Login Screenshot Here ]
```

### User Dashboard

```text
[ Add User Dashboard Screenshot Here ]
```

### Apply Leave

```text
[ Add Leave Application Screenshot Here ]
```

### Admin Dashboard

```text
[ Add Admin Dashboard Screenshot Here ]
```

### Leave Management

```text
[ Add Leave Management Screenshot Here ]
```

---

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:

* PHP backend development
* MySQL database integration
* CRUD operations
* User authentication
* Session management
* Role-based access control
* Admin dashboard development
* Database-driven application development
* Responsive web development
* Git and GitHub

---

## 🔮 Future Improvements

* Email notifications for leave status updates
* Leave balance management
* Attendance integration
* Advanced reporting and analytics
* PDF leave reports
* Improved admin analytics dashboard
* REST API integration
* Mobile-friendly enhancements

---

## 👨‍💻 Developer

### Anish Kumar Ojha

**Junior Software Developer | Full Stack Developer**

* GitHub:https://github.com/anish3298
* LinkedIn:https://www.linkedin.com/in/anish-kumar-ojha-6246a6269/

---

## 📄 License

This project was developed for learning and portfolio purposes.

