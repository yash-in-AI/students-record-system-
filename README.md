# Student Record Management System

A simple C++ console application for managing student records using a linked list data structure.

## Overview

This project provides a text-based student record management system. It supports inserting, deleting, updating, searching, displaying, and exporting student records to a CSV file.

## Features

- Add a new student record
- Delete a student record by roll number
- Update student details by roll number
- Search for a student record by roll number
- Display all student records
- Export all records to `students_record.csv`

## File

- `main.cpp` — main source file containing the program implementation

## Requirements

- C++ compiler (e.g. `g++`, `clang++`, or Visual C++)
- Standard C++ library

## Build

From the project directory, compile the source file with a C++ compiler:

```bash
# Using g++
g++ -std=c++17 "main.cpp" -o student_record_system
```

## Run

Run the compiled program from a terminal or command prompt:

```bash
./student_record_system
```

On Windows, use:

```powershell
.
student_record_system.exe
```

## Usage

The program presents a menu with the following options:

1. Insert Student Record
2. Delete Student Record By Rollno
3. Update Student Record By Rollno
4. Search Student Record By Rollno
5. Display Records
6. Save Records to Excel File
0. Exit

Follow the on-screen prompts to manage student records.

## Notes

- The CSV export file is named `students_record.csv` and is saved in the current working directory.
- Roll numbers must be unique.

## License

This repository does not include a specific license. Add a license file if you want to publish this project publicly.
