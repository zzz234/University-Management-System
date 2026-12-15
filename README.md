
# University Student Management System

*An academic team project developed for 32555 Fundamentals of Software Development at the University of Technology Sydney (UTS).*

## Project Overview

This project is a Python-based university management application designed to support student administration and subject enrolment through a command-line interface (CLI).

The system consists of separate **Student** and **Admin** subsystems, allowing users to manage student records, subject enrolments, and academic information.

It also includes a graphical user interface (GUI) component for student login and subject enrolment.

The project focuses on applying **Python programming, object-oriented design, file handling, and modular system development** to a practical management application.

## Key Features

### Student System
- Student registration and login.
- Email and password validation.
- Subject enrolment and removal.
- Viewing enrolled subjects, marks, and grades.
- Password management.

### Admin System
- View all registered students.
- Group students by academic grade.
- Partition students into PASS and FAIL categories.
- Remove individual students using their student IDs.
- Clear student records from the database file.

### GUI Application
- Student login interface.
- Subject enrolment management.
- Display of enrolled subjects and grades.
- Input validation and exception handling.

## My Contribution

I was responsible for the **Admin System** component of this team project.

My work focused on implementing administrative functions for managing and organising student records, including:

- **Student Management:** Displaying registered student information and removing records by student ID.
- **Grade Grouping:** Organising students according to their academic grades.
- **PASS/FAIL Classification:** Categorising students based on their academic performance.
- **Data Management:** Supporting administrative operations involving locally stored student records.
- **Exception Handling:** Handling invalid inputs and relevant administrative operation errors.

This component contributed to the overall functionality of the university management application and its integration with the team's other modules.

## Technologies Used

- **Python**
- **Object-Oriented Programming (OOP)**
- **File-Based Data Storage**
- **Command-Line Interface (CLI)**
- **Graphical User Interface (GUI)**

## Project Structure

```text
SDCode1-main/
├── AdminSystem.py         # Administrative operations
├── Colors.py              # CLI colour formatting
├── Database.py            # File-based data management
├── EnrollmentSystem.py    # Subject enrolment operations
├── GUI_APP.py             # Graphical user interface
├── Main.py                # Main application entry point
├── StudentModel.py        # Student data model
├── StudentSystem.py       # Student account operations
├── SubjectModel.py        # Subject data model
└── students.data          # Locally stored student records
```

## Project Context

This repository contains the integrated implementation developed as part of a university group assessment.

My primary responsibility was the Admin System, while the complete application was developed collaboratively by the team.
