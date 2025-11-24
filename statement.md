Problem Statement & Project Scope

1. Problem Statement

In the modern academic environment, students are overwhelmed by the sheer volume of assignments, exams, and project deadlines. Relying on memory or disjointed methods like physical sticky notes and scattered mobile apps often leads to the "deadline crunch"—a state of high stress caused by poor time management and lack of visibility into upcoming tasks.

The Core Problem: Students lack a unified, offline-capable tool that not only tracks what needs to be done but also provides insight into their study habits and completion efficiency without the distraction of complex, internet-dependent software.

2. Scope of the Project

The Student Task & Deadline Analytics System is a desktop-based Command Line Interface (CLI) application designed to bridge the gap between simple to-do lists and complex project management software.

The scope includes:

Task Lifecycle Management: enabling users to create, update, and delete academic tasks.

Data Persistence: ensuring all data is saved locally to a JSON file, allowing for offline access and data recovery across sessions.

Analytics Engine: processing user data to generate basic productivity metrics (completion rates and categorical breakdowns) to encourage better study habits.

System Auditing: maintaining a background log of all activities for troubleshooting and usage tracking.

3. Target Users

This system is specifically designed for:

University & High School Students: who need to manage multiple subjects and deadlines simultaneously.

Self-Learners: who are managing their own curriculum and need a way to track progress across different learning modules.

Educators/TAs: who may wish to track their grading workload or administrative tasks in a simple, text-based format.

4. High-Level Features

CRUD Task Operations: Complete management (Create, Read, Update, Delete) of task entries.

Deadline Tracking: Input fields for due dates to help prioritize work.

Category Tagging: Ability to classify tasks by subject (e.g., "Math", "Physics") or type (e.g., "Assignment", "Exam").

Productivity Analytics: A reporting module that calculates the percentage of completed tasks and visualizes workload distribution by category.

Automatic Data Preservation: Real-time saving of data to disk to prevent loss during power outages or accidental closures.

Error-Resilient Interface: A robust menu system that handles invalid inputs gracefully without crashing.