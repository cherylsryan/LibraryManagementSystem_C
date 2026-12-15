
# 📚 Library Management System (C++)

A console-based Library Management System developed using C++. The system provides two user roles, Administrator and Member, to manage library operations, including books, members, borrowing, returning, and overdue fines.

# ✨ Features
# 1. User Login & Authentication
- Separate login access for administrators and members.
- Password input is hidden during login.
- Role-based menu access.

# 2. Admin Features

# Member Management
- Add new members.
- Display all registered members.
- Search for members.
- Update member information.
- Delete member records.

# Book Management
- Add new books.
- Display all books.
- Search for books.
- Update book information.
- Delete book records.
- Check book availability.

# Borrowing & Returning Management
- Borrow books on behalf of members.
- Process book returns.
- Renew borrowed books.
- View all borrowing records.
- View overdue books.
- Track book availability.

# Reporting & Fine Management
- Calculate overdue fines.
- Process fine payments.
- Generate borrowing reports.
- Display popular books reports.
- View library statistics.

# 3. Member Features

# My Profile
- View personal profile information.
- Edit profile details.

# Borrowing & Returning Management
- Borrow available books.
- Return borrowed books.
- Renew borrowed books.
- View personal borrowing history.
- View currently borrowed books.

# Reporting & Fine Management
- Pay outstanding fines.
- View popular books reports.

# 🛠️ Technologies Used
# Programming Language: C++
# Data Storage: Text files (.txt)
# Libraries: iostream, vector, fstream, string, iomanip, algorithm, sstream, ctime, conio.h and other standard C++ libraries.

# 📂 Project Structure
text
LibraryManagementSystem_C/
│
├── LIbraryManagementSystem.cpp
│
├── books.txt
├── members.txt
├── borrow.txt
├── users.txt
│
└── README.md

# Data Files
- books.txt	Stores book information and availability.
- members.txt	Stores registered member information.
- borrow.txt	Stores borrowing, returning and renewal records.
- users.txt	Stores user login information and roles.

# ⚙️ System Rules
- The standard borrowing period is 14 days.
- Each book can be renewed up to 2 times.
- Overdue fines are charged at RM1.00 per day.
- Members with overdue books cannot borrow additional books.
- Only active members are allowed to borrow books.
- Book availability is updated automatically when books are borrowed or returned.

# 🚀 How to Run the Project
# Requirements
- Windows operating system.
- A C++ compiler that supports conio.h, such as MinGW or Microsoft Visual C++.
- An IDE such as Visual Studio or Code::Blocks (optional).

# Compilation
If using a compatible MinGW compiler, open the terminal in the project directory and run:
g++ LIbraryManagementSystem.cpp -o LibraryManagementSystem

# Execution
LibraryManagementSystem.exe

Alternatively, open the .cpp file using your preferred C++ IDE, compile the program, and run it.

# Note: Keep all .txt data files in the same working directory as the executable so the system can access its stored information.

# 💾 Data Storage

This project uses text files to store and retrieve information. Data is loaded from the files when needed and saved when records are added, updated, or deleted.

# 🎯 Project Objective
The objective of this project is to develop a simple library management system using C++ that demonstrates programming concepts such as:
- Functions and modular programming.
- Structures and vectors.
- File handling.
- Input validation.
- Searching and sorting.
- User authentication.
- Conditional statements and loops.

# 👩‍💻 Author
GitHub: @cherylsryan
