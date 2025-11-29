# Library Database Management & Query System

# Project Overview
A structured SQL-based system designed to model a real-world library System.
This project focuses on database creation, table design, and essential SQL queries for managing books, members, and loans.

# Project Goal
Design and query a structured Library Database using SQL.
The system tracks:

1. Books: details of all books in the library

2. Members: registered library users

3. Loans: all borrow/return activities

# Project Structure (Learning Phases)

# Phase 1: Database Setup

**Objective:**

Create the main database and prepare it for schema design.

**Tasks:**

1. Create a new database:
CREATE DATABASE library_db;

2. Confirm the database is active:
USE library_db;


# Phase 2: Database Tables & Schema Design

**Objective:**

Define the structure and relationships of the library system.

**Tasks:**

**1. Books Table:**
Stores details about books.

CREATE TABLE books (
  book_id INT PRIMARY KEY,
  title VARCHAR(255),
  author VARCHAR(255),
  genre VARCHAR(100),
  published_year INT,
  available_copies INT
);

**2. Members Table:**
Stores information about all library users.

CREATE TABLE members (
  member_id INT PRIMARY KEY,
  name VARCHAR(255),
  join_date DATE,
  email VARCHAR(255)
);

**3. Loans Table:**
Tracks which member borrowed which book.

CREATE TABLE loans (
  loan_id INT PRIMARY KEY,
  member_id INT,
  book_id INT,
  loan_date DATE,
  return_date DATE,
  FOREIGN KEY (member_id) REFERENCES members(member_id),
  FOREIGN KEY (book_id) REFERENCES books(book_id)
);

**4. Check structures**:
DESCRIBE books;
DESCRIBE members;
DESCRIBE loans;


# Phase 3: Basic SQL Queries

**Objective:**

Extract and filter data using simple SQL queries.

**Tasks:**

1. View all books
SELECT * FROM books;

2. Show all registered members:
SELECT * FROM members;

3. Find all loans made on a specific date:
SELECT * FROM loans WHERE loan_date='2025-01-10';

4. Display books with more than 3 available copies:
SELECT * FROM books WHERE available_copies > 3;


# Phase 4: Comparison & Logical Operators

**Objective:**

Use operators to form deeper analytical queries and get analytical insights

**Tasks:**

1. Books published after 2015:
SELECT * FROM books WHERE published_year > 2015;

2. Members who joined before 2022:
SELECT * FROM members WHERE join_date < '2022-01-01';

3. Books that are either Fiction or Mystery:
SELECT * FROM books WHERE genre IN ('Fiction','Mystery');

4. Loans not yet returned:
SELECT * FROM loans WHERE return_date IS NULL;


# Phase 5: Sorting, Filtering & Limiting

**Objective:**

Organize and paginate data for better readability

**Tasks:**

1. Sort books alphabetically:
SELECT * FROM books ORDER BY title;

2. List unique book genres:
SELECT DISTINCT genre FROM books;

3. Display top 5 most recent members:
SELECT * FROM members ORDER BY join_date DESC LIMIT 5;

4. Skip first 5 books, show next 5:
SELECT * FROM books LIMIT 5 OFFSET 5;

# Learning Outcome

1. Understand real-world SQL database design

2. Build clean schemas and relationships

3. Write practical, analytical SQL queries

4. Strengthen your overall SQL fluency
