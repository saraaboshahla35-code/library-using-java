# Library Management System

## Project Overview
The Library Management System is a Java-based console application designed to manage books and students in a library. It provides basic operations for organizing library records, managing book information, and generating reports.

The project demonstrates Object-Oriented Programming (OOP) concepts, inheritance, encapsulation, serialization, and file handling in Java.

## Project Structure

The project consists of six Java classes:

### 1. Person.java
An abstract superclass that represents a person in the system.

**Attributes:**
- Person ID
- Person Name
- Gender
- Phone Number
- Address

**Main Features:**
- Default and parameterized constructors.
- Getter and setter methods.
- `toString()` method for displaying person information.
- Implements Serializable.

### 2. Student.java
Represents a student registered in the library.

**Inheritance:** Extends the Person class.

**Additional Attributes:**
- Student ID
- Specialization
- Enrollment Date
- Budget

**Main Features:**
- Constructors for initializing student information.
- Getter and setter methods.
- Overrides the `toString()` method.
- Implements Serializable.

### 3. Author.java
Represents a book author.

**Inheritance:** Extends the Person class.

**Additional Attributes:**
- Number of Books Written
- Email
- Workplace

**Main Features:**
- Constructors for initializing author information.
- Getter and setter methods.
- Overrides the `toString()` method.
- Implements Serializable.

### 4. Book.java
Represents a book stored in the library.

**Attributes:**
- Book ID
- Book Name
- Book Category
- Book Author
- Book Publisher
- Book Edition Year
- Book Price
- Book Quantity

**Main Features:**
- Default and parameterized constructors.
- Getter and setter methods.
- Stores an Author object as part of the book information.
- Overrides the `toString()` method.
- Implements Serializable.

### 5. Process.java
The main management class responsible for handling library operations.

It uses `ArrayList` collections to store books and students.

**Main Features:**
- `ShowBooks()` – Displays all available books.
- `AddBook()` – Adds a new book with its author information.
- `DeleteBook()` – Deletes a book using its ID.
- `SearchForA_Book()` – Searches for a book by its ID.
- `BuyBook()` – Processes a book purchase.
- `ShowStudent()` – Displays registered students.
- `AddStudent()` – Registers a new student.
- `FullReport()` – Displays a complete report of books and students and exports it to a text file.
- `saveData()` – Saves books and students using object serialization.
- `loadData()` – Loads previously stored data from binary files.
- `StartSystem()` – Displays the main menu and handles user choices.

### 6. Library.java
The main entry point of the application.

It creates an instance of the Process class and calls `StartSystem()` to launch the library management system.

## Technologies Used
- Java
- Object-Oriented Programming (OOP)
- ArrayList
- Java Serialization
- File Handling
- Scanner for User Input

## Data Storage

The project uses Java serialization to store objects in binary files:

- `books.dat` – Stores book records.
- `students.dat` – Stores student records.

The system also exports the full library report to:

- `output.txt`

## How to Run

1. Clone or download the repository.
2. Open the project in a Java IDE such as IntelliJ IDEA, Eclipse, or NetBeans.
3. Make sure all Java files belong to the `final_project` package.
4. Run `Library.java`.
5. Follow the instructions displayed in the console menu.

## Main Menu

The application provides the following options:

1. Show Books
2. Add a Book
3. Delete a Book
4. Search for a Book
5. Buy a Book
6. Show Students
7. Add a Student
8. Generate Full Report
9. Exit

## Learning Objectives

This project demonstrates practical applications of:

- Encapsulation through private attributes and getter/setter methods.
- Inheritance through the Person, Student, and Author classes.
- Abstraction through the abstract Person class.
- Polymorphism through method overriding.
- Object relationships through the association between Book and Author.
- Serialization and file handling for data storage.

---

**Project Type:** Java Console Application  
**Package Name:** `final_project`
:::
