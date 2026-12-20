# 📚 Library Management System

A web app for running a college library: books, courses, departments, book issuing and fines, with separate dashboards for students and teachers.

<!-- Add screenshots: docs/dashboard.png -->

## Features

- **Login and sign-up**, with registration requests approved by the admin
- **Admin dashboard**, including changing passwords
- **Books**: add, view, update and delete
- **Book requests**: students request books, and the admin approves or removes requests
- **Issue books** and track who has what
- **Fees and fines** accounting
- **Courses, departments and users** management
- **Student and teacher dashboards**

## Tech stack

PHP · MySQL · HTML · CSS

## Run locally

1. Install [XAMPP](https://www.apachefriends.org/) (Apache + MySQL).
2. Copy this folder into `xampp/htdocs/`.
3. In phpMyAdmin, create a database named `libraryProject`.
4. Open `http://localhost/library-management-system/loginSignup/`.

The app connects as `root` with no password, which is XAMPP's default.

## Project structure

| Folder | What's in it |
|---|---|
| `loginSignup/` | Login, sign-up and the home page |
| `dashboard/` | Admin dashboard, password change, logout |
| `books/`, `book_request/`, `issueBook/` | Books, requests, issuing |
| `course/`, `department/`, `users/`, `registerRequest/` | Admin management pages |
| `febAccounting/` | Fees and fines |
| `studDash/`, `tchrDash/` | Student and teacher dashboards |
