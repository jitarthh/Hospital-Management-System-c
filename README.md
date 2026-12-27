# Hospital Management System (C)

A console-based hospital management system written in C.

## Features
- Register patients and search them by ID
- View all registered patients
- View the list of doctors and their specializations
- Book appointments between patients and doctors
- View all appointments
- Data is saved to binary files (`PATIENT.DAT`, `APPOINT.DAT`)

## Requirements
- A C compiler with `conio.h` support (Turbo C, Borland C, or an older MSVC/MinGW setup)

## How to Run
1. Compile `hospital_management.c` with your compiler.
2. Run the generated executable.
3. Follow the menu to use the program.

## Notes
- Uses `conio.h` functions (`clrscr`, `getch`), so it will not compile as-is on most modern Linux/macOS compilers.

## License
MIT (or whichever license you chose)
