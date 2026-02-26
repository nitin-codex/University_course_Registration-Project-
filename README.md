🎓 University Course Management System

📊 Entity-Relationship (ER) Diagram Project

📌 Project Overview

The University Course Management System is designed to manage and organize academic activities within a university.

This ER model represents the logical database structure including Students, Faculty, Courses, and Enrollment records.

The system helps in:

Managing student information

Assigning faculty to courses

Handling course enrollment

Recording semester-wise grades

The ER diagram visually demonstrates entities, attributes, relationships, and cardinalities used to design a structured relational database system.

🎯 Objectives

Manage student academic records

Maintain course information and credits

Assign faculty members to courses

Track student enrollments per semester

Store and manage grades

Represent real-world university operations using ER modeling

🏗 System Entities & Attributes
1️⃣ Student

Primary Key: student_id

Attributes:

name

department

year

2️⃣ Faculty

Primary Key: faculty_id

Attributes:

faculty_name

department

3️⃣ Course

Primary Key: course_id

Attributes:

course_name

credits

department

🔹 Relationship:
One Faculty teaches many Courses (1:N)

4️⃣ Enrollment (Associative Entity)

Primary Key: enrollment_id
(or composite key: student_id + course_id)

Attributes:

semester

grade

🔹 Purpose:
Resolves the Many-to-Many (M:N) relationship between Student and Course.

🔗 Relationships & Cardinality
Relationship	Type
Student — Enrolls — Course	M : N (resolved via Enrollment)
Student — Has — Enrollment	1 : N
Course — Has — Enrollment	1 : N
Faculty — Teaches — Course	1 : N
🗄 Database Design Highlights

Clearly defined Primary Keys for each entity

Proper Foreign Key implementation

M:N relationship resolved using associative entity (Enrollment)

Supports normalization (up to 3NF)

Eliminates data redundancy

Scalable and structured relational database design

🧱 Relational Schema
STUDENT (student_id PK, name, department, year)

FACULTY (faculty_id PK, faculty_name, department)

COURSE (course_id PK, course_name, credits, department, faculty_id FK)

ENROLLMENT (enrollment_id PK, student_id FK, course_id FK, semester, grade)
🛠 Tools Used

draw.io (diagrams.net) – ER Diagram Design

MySQL / PostgreSQL – Relational Implementation

GitHub – Version Control

📚 Learning Outcomes

Understanding of ER modeling concepts

Identification of entities and attributes

Implementation of cardinality constraints

Resolving M:N relationships

Conversion of ER model to relational schema

Real-world university database system design

👨‍🎓 Submitted By

Nitin Kumar - (2410030118),
Anuj Yadav - (2410030070),
Piyush Kumar - (2410030105),
Sumit Raushan - (2410030115)


🏫 Course Information

Subject: Database Management System (DBMS)
Project Type: ER Diagram Modeling
Academic Year: 2025–2026

✅ Conclusion

This ER diagram successfully represents a complete University Course Management System.

The model ensures:

✔ Efficient student record management
✔ Proper faculty-course assignment
✔ Structured enrollment handling
✔ Semester-wise grade tracking
✔ Scalable and normalized database structure

This system provides a strong foundation for implementation in relational databases such as MySQL, PostgreSQL, or Oracle.
