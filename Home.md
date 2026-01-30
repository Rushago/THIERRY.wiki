STUDENT COURSE REGISTRATION SYSTEM

Course: Backend System Design

Class:  L4 SOD C

Names: Rushago Ndayambaje Stacey

TASK 1: SYSTEM REQUIREMENTS ANALYSIS
Functional Requirements:
- Register students
- Add and manage courses
- Enroll students into courses
- View students, courses, and enrollments
Non-Functional Requirements:
- Security
- Performance
- Scalability
System Architecture:
Client → Server → Database

TASK 2: DATABASE DESIGN
Tables: Students, Courses, Enrollments

TASK 3: API DESIGN

Endpoint: Register Student

Method: POST

URL: /students

Request:

{ "full_name": "John Doe", "email": "john@gmail.com", "reg_number": "TVET001" }

Response:

{ "message": "Student registered successfully" }

Endpoint: List Students
Method: GET
URL: /students

Endpoint: Add Course
Method: POST
URL: /courses

Endpoint: Enroll Student
Method: POST
URL: /enrollments

TASK 4: BACKEND IMPLEMENTATION
Implemented using Node.js, Express, and MySQL. APIs tested using Postman.

TASK 5: DOCUMENTATION
The backend handles requests, stores data in the database, and returns responses.

