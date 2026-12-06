Student Management REST API

A Student Management REST API built using Node.js, Express.js, and MySQL. This application allows users to manage student records through CRUD (Create, Read, Update, Delete) operations.

Technologies Used

- Node.js
- Express.js
- MySQL
- MySQL2
- JavaScript
- Postman

Features

- Add new student records
- Retrieve all student records
- Update existing student details
- Delete student records
- MySQL database integration
- REST API testing using Postman
- Organized API structure

Database Structure

Database Name: "student_management"

Table Name: "students"

Column| Description
id| Student ID (Primary Key)
name| Student Name
email| Student Email
phone| Student Phone
course| Student Course
year| Year of Study

API Endpoints

Method| Endpoint| Description
POST| "/api/students"| Add a student
GET| "/api/students"| Retrieve all students
PUT| "/api/students/:id"| Update student details
DELETE| "/api/students/:id"| Delete a student

Installation and Setup

Follow these steps to run the project locally.

Step 1: Clone the Repository

git clone https://github.com/Roshni-A512/student-management-api.git

Step 2: Open the Project

Open the project folder in Visual Studio Code.

Step 3: Install Dependencies

npm install

Step 4: Create MySQL Database

Create a database named:

CREATE DATABASE student_management;

Create the "students" table according to the database structure above.

Step 5: Configure Environment Variables

Create a ".env" file using ".env.example" as a template.

Add your local MySQL credentials to the ".env" file.

Step 6: Run the Application

node server.js

Server URL

http://localhost:5000

API Testing

All four CRUD operations were tested using Postman.

The API supports:

- POST – Create student records
- GET – Read student records
- PUT – Update student records
- DELETE – Remove student records

Developer

Roshni A

Developed as part of the Week 3 Internship Project.

GitHub Repository

"Student Management REST API" (https://github.com/Roshni-A512/student-management-api)

---

⭐ Thank you for visiting my project!
