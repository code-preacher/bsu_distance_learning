# Distance Learning Courseware

Courseware for distance learning, built for Benue State University, Makurdi.

## Features

- Students validate a payment reference and view syllabuses and content
- Lecturers upload documents, audio, video and syllabuses
- Admins manage departments, lecturers, students, payment references and feedback

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/bsu_distance_learning.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `lecturer/extract_here.zip`, `student/extract_here.zip`.
4. Create a MySQL database named `bsu_dist` and import `sql/bsu_dist.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/bsu_distance_learning/`.

## Database tables

`admin`, `department`, `feedback`, `learning_content`, `lecturer`, `reference`, `session_log`, `student`, `suggestion`, `syllabus`, `user_login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `inc/` | Shared includes |
| `lecturer/` | Lecturer pages |
| `sql/` | Database file |
| `student/` | Student pages |
