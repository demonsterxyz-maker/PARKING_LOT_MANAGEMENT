Parking Lot Management System

Project Title: Parking Lot Management System using Structures and Enumerated Types in C

Project Description

A menu-driven Parking Lot Management System developed using C. It manages vehicle parking records, automatically allocates parking slots, records entry and exit times, calculates parking fees, and maintains parking history and revenue.

The system uses structures, enumerated types, unions, functions, arrays and file handling.

Features

- Automatic parking slot allocation (30 slots).
- Supports bikes, cars and trucks.
- Vehicle entry and exit management.
- Automatic parking fee calculation.
- Vehicle search and parking history.
- Parking slot availability display.
- Revenue and occupancy summary.
- Permanent record storage using text files.
- Input validation and error handling.

Technologies and Concepts

- C Programming (C11)
- Structures and typedef
- Enumerated types (enum)
- Union
- Arrays and strings
- Functions and pointers
- File handling
- Conditional statements and loops

System Requirements

- GCC C11 compiler
- Linux, Windows (MinGW-w64) or macOS
- VS Code, Code::Blocks or any C editor

Compilation

gcc -std=c11 -Wall -Wextra -Wpedantic parking_lot.c -o parking_lot

Execution

Linux/macOS:

./parking_lot

Windows:

parking_lot.exe

The application automatically creates and maintains "parking_data.txt" in its working directory.

Screenshots

See the "screenshots" folder for program output captures.

Testing

The project report records 42/42 automated test groups passed using Linux and GCC. Refer to the testing files included in this repository, if available.
