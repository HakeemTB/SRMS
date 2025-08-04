# Student Fingerprint Attendance System

This repository contains a complete solution for managing student records and attendance using biometric fingerprint authentication with the DigitalPersona U.are.U 4500 scanner.

## Project Structure

- **django-backend/**: Django project serving as the backend REST API for student records and attendance management.
- **fingerprint-app/**: C# desktop application that interfaces with the DigitalPersona U.are.U 4500 fingerprint scanner to capture and match fingerprints locally. Attendance records are sent to the Django backend via REST API.
- **requirements.txt**: Python dependencies for the Django backend.
- **.gitignore**: Ignores typical Python, Django, and Visual Studio files.

## System Overview

1. **Enrollment**: Students are enrolled via the C# desktop app, which stores fingerprint templates locally or securely.
2. **Attendance**: During attendance, students scan their fingerprints. The C# app matches the fingerprint and sends the attendance record (student ID, timestamp, status) to the Django REST API.
3. **Backend Management**: The Django backend manages student profiles, attendance logs, and provides endpoints for the C# app.

## Getting Started

See `django-backend/README.md` and `fingerprint-app/README.md` for setup instructions for each component.