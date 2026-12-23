# Hospital Management System (C++ OOP)

A multi-file Object-Oriented **Hospital Management System** developed in **C++** for **Programming Fundamentals (C-CS112)** at **Egypt University of Informatics (EUI)**. The project applies OOP principles such as inheritance and polymorphism to manage hospital users and appointments, with text-file persistence and accompanying UML documentation.

---

## Key Features

- **Role-Based Architecture:** Built around a base `User` class with specialized `Admin`, `Doctor`, and `Patient` classes.
- **Appointment Management:** Dedicated `Appointment` module for scheduling and handling appointments.
- **Centralized Controller:** `HospitalManager.cpp` coordinates workflows across users and appointments.
- **File Persistence:** Stores and loads records using `doctors.txt` and `patients.txt`.
- **Documentation Included:** Comes with a project report (`Project_Report.md`), UML class diagram (`files/uml.pdf`), walkthrough (`files/walkthrough.md`), and terminal commands guide (`Terminal_Commands.md`).

---

## Project Structure

```text
project-hospital-main/
├── SRC/
│   ├── Admin.h / Admin.cpp          # Admin role class
│   ├── Appointment.h / .cpp         # Appointment management class
│   ├── Doctor.h / Doctor.cpp        # Doctor role class
│   ├── HospitalManager.cpp          # Main system controller & entry logic
│   ├── Patient.h / Patient.cpp      # Patient role class
│   ├── User.h / User.cpp            # Base User class
│   ├── contribution.txt             # Team contribution breakdown
│   ├── doctors.txt                  # Persisted doctor records
│   ├── patients.txt                 # Persisted patient records
│   └── README.txt                   # Source directory notes
├── files/
│   ├── file_50.pdf                  # Supporting project PDF
│   ├── uml.pdf                      # UML class diagram
│   └── walkthrough.md               # Project walkthrough
├── .gitignore
├── Project_Report.md                # Full project report
├── README.txt                       # Project overview
└── Terminal_Commands.md             # Compile & run commands
