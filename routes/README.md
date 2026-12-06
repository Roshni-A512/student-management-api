Student Management REST API

A REST API developed using Node.js, Express.js, and MySQL to manage student records.

Technologies Used

- Node.js
- Express.js
- MySQL
- MySQL2
- Postman

Features

- Add new students
- Retrieve all students
- Update student information
- Delete student records
- MySQL database connectivity

API Endpoints

Method| Endpoint| Description
POST| /api/students| Add student
GET| /api/students| Get all students
PUT| /api/students/:id| Update student
DELETE| /api/students/:id| Delete student

Setup Instructions

1. Clone the repository.
2. Run "npm install".
3. Create the "student_management" database in MySQL.
4. Configure your ".env" file using ".env.example".
5. Run "node server.js".

Server

http://localhost:5000

Developed as part of Week 3 internship project.