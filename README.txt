========================================================================
STUDENT TASK & DEADLINE ANALYTICS SYSTEM
README

PROJECT TITLE

Student Task & Deadline Analytics System

OVERVIEW

The Student Task & Deadline Analytics System is a CLI-based Python
application designed to help students efficiently manage their academic
responsibilities. It provides a robust platform for tracking assignments,
marking deadlines, and—uniquely—analyzing productivity through
automated completion rate reports.

This project was built to solve the common problem of "deadline chaos"
by offering a simple, distraction-free interface that functions offline
and persists data automatically.

FEATURES

Task Management (CRUD): Add, View, Complete, and Delete tasks easily.

Smart Categorization: Tag tasks by subject (e.g., Math, Science) or
type (e.g., Exam, Project) for better organization.

Productivity Analytics: Built-in engine that calculates completion
percentages and breaks down workload by category.

Auto-Save Persistence: Automatically saves all data to a local JSON
file, ensuring no data loss even if the program closes unexpectedly.

Activity Logging: Maintains a hidden app_log.txt file that records
all user actions and system errors for debugging purposes.

Error Tolerance: Robust input handling prevents the app from
crashing on invalid user inputs.

TECHNOLOGIES & TOOLS USED

Programming Language: Python 3.x

Standard Libraries:

json (Data storage)

os (File path management)

logging (System auditing)

datetime (Timestamping)

Architecture: Modular OOP (Object-Oriented Programming)

STEPS TO INSTALL & RUN

Prerequisites: ensure you have Python installed. You can verify this by
typing python --version in your terminal.

Step 1: Download/Clone the Project

Download the source code files to a local folder on your computer.

Step 2: Prepare the Directory

Ensure you are in the directory containing the main.py file.

No external pip install commands are required as this project uses
only standard Python libraries.

Step 3: Run the Application

Open your terminal or command prompt.

Navigate to the project folder.

Run the command:
python main.py

INSTRUCTIONS FOR TESTING

You can verify the system's functionality using these steps:

Test A: Adding a Task

Run the app.

Select Option 1 (Add Task).

Enter details (e.g., Title: "Math HW", Date: "2023-12-01", Cat: "Math").

Verify you see the "Task added successfully" message.

Test B: Data Persistence

After adding a task, choose Option 6 to Exit.

Restart the app (python main.py).

Choose Option 2 (View Tasks).

Verify the task you added previously is still there.

Test C: Analytics

Mark a task as complete using Option 3.

Choose Option 5 (View Analytics).

Verify the completion rate reflects your changes (e.g., 50% or 100%).

PROJECT STRUCTURE

.
├── main.py           # Entry point and CLI Interface
├── manager.py        # TaskManager logic (if split into modules)
├── models.py         # Task class definition (if split into modules)
├── analytics.py      # Analytics engine (if split into modules)
├── tasks_data.json   # Auto-generated data file (created after first run)
├── app_log.txt       # Auto-generated log file
├── README.txt        # This file
└── statement.md      # Problem statement definition

========================================================================