Community Health Clinic Management System
Project Overview
The Community Health Clinic Management System is a Python application developed for the OOP 1 and database project. It helps a community clinic organise patient information and routine administrative activities through a graphical user interface connected to a PostgreSQL database.

The application demonstrates how object-oriented programming can be used together with a relational database to build a practical information system.
Main Features
- Register and manage patient information
- Store doctor details and specialisations
- Schedule and manage appointments
- Maintain medical records, including symptoms, diagnoses and treatment
- Manage prescriptions linked to medical records
- Store user accounts and account roles
- View combined patient, appointment and medical-history information
- Prevent a doctor from being assigned to two active appointments at the same date and time
Database note: The supplied database backup contains the six tables listed below. If the application has a Payments screen, ensure a matching payments table and database operations are implemented before using that feature.

Database
The PostgreSQL database is named patient_record_system.
Table	Purpose
patients	Patient registration and contact information
doctors	Doctor details, department and specialisation
appointments	Appointment date, time, reason and status; references patients and doctors
medical_records	Patient symptoms, diagnosis, treatment and clinical notes
prescriptions	Medication details linked to a medical record
users	Usernames, password hashes, roles and account creation dates


Relationships
- One patient can have many appointments.
- One doctor can have many appointments.
- One patient can have many medical records.
- One doctor can create many medical records.
- One medical record can have many prescriptions.
Primary keys identify records and foreign keys connect related records. Database views provide combined information for patient details, appointment details and medical history. A trigger checks for conflicting active appointments for a doctor.
Technologies Used
- Python
- Object-Oriented Programming (OOP)
- Tkinter / ttk graphical user interface
- PostgreSQL
- psycopg2 PostgreSQL adapter
The current application interface is implemented using Tkinter. If your course specification requires PyQt6, confirm the GUI framework with your lecturer or update the interface accordingly.
Project Structure
A typical project structure is:
community_health_clinic_system/
├── main.py
├── config.py
├── requirements.txt
├── README.md
└── database/
    └── patient_record_system.backup
Your actual folder and backup filenames may differ. Keep the database backup in a safe location and do not commit passwords or other confidential configuration.
Setup Instructions
1. Install the required software
Install:
- Python 3.10 or a compatible version
- PostgreSQL
- pgAdmin (recommended for managing the database)
2. Open the project folder
Open the project directory in Visual Studio Code or PowerShell.
3. Create and activate a virtual environment
On Windows PowerShell:
python -m venv .venv
.\.venv\Scripts\Activate.ps1
If PowerShell blocks activation because of its execution policy, you can use Command Prompt instead:
.venv\Scripts\activate.bat
4. Install Python dependencies
Install the PostgreSQL adapter:
python -m pip install psycopg2-binary
If the project has a requirements.txt file, install all listed dependencies:
python -m pip install -r requirements.txt
5. Create or restore the database
Create a PostgreSQL database named:
patient_record_system
Restore the supplied database backup using pgAdmin's Restore option or PostgreSQL's pg_restore command.

Important: If the supplied file is a PostgreSQL custom-format backup, it is not a plain .sql script. Restore it using pgAdmin or pg_restore; do not open it as SQL and run it in the query tool.

If you are creating the database from SQL scripts instead, run the table creation scripts in the correct order so referenced tables exist before dependent tables.
6. Configure the database connection
Update the database connection settings in config.py to match your local PostgreSQL installation. Typical settings include:
- Database name: patient_record_system
- Host: localhost
- Port: 5432
- PostgreSQL username
- PostgreSQL password
Do not share or publish your real database password. For a submitted project, use a local configuration file and provide a safe example configuration if required.
7. Run the application
From the project directory, with the virtual environment activated:
python main.py
The application should open its graphical interface and connect to the PostgreSQL database.
How the Project Supports the OOP 1 Application
The project applies object-oriented programming by separating application responsibilities into logical components. GUI modules can represent clinic functions such as patients, doctors, appointments, medical records and prescriptions. Each component manages the actions associated with its function, while database operations are handled through a connection or database-access layer.

The application can use classes and objects to:
- Represent clinic entities such as patients, doctors and appointments
- Group related data and methods together
- Reuse common database and interface operations
- Separate the user interface from database processing
- Make the code easier to maintain, test and extend
The PostgreSQL database complements the OOP application by permanently storing information that Python objects work with while the program is running. The GUI collects user input, Python validates and processes it, and SQL statements retrieve or modify the corresponding database records.

Together, the Python application and PostgreSQL database demonstrate the integration of OOP concepts with database design in a real-world clinic management scenario.
Troubleshooting
ModuleNotFoundError: No module named 'psycopg2'
Activate the project virtual environment and install the adapter:
python -m pip install psycopg2-binary
Database connection failed
Check that PostgreSQL is running and that the database name, host, port, username and password in config.py are correct.
Relation or table does not exist
Confirm that the database backup was restored successfully and that the application is connecting to the correct database.
Appointment conflict error
The database trigger prevents a doctor from having overlapping active appointments at the same date and time. Select another available time or cancel the conflicting appointment.
Security and Data Handling
- Store password hashes, not plain-text passwords.
- Restrict access to patient and medical information.
- Do not upload real patient information to public repositories.
- Keep database credentials out of source control.
- Use test or sample records for demonstrations and coursework.
Project Purpose
This project provides practical experience in Python OOP, GUI development, relational database design, SQL, database connectivity and healthcare information management. It is an educational prototype and should not be used to manage real clinical care without appropriate security, privacy, validation and operational review.
