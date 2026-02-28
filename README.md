# LIBRARY-MANAGEMENT-SYSTEM-MINI-PROJECT
# AIM: 
To design and implement a Library Management System using SQL with multiple related 
tables, and perform complex queries using JOIN, GROUP BY, and aggregate functions. 
# REQUIREMENTS: 
• Software: MySQL / PostgreSQL 

• Tools: MySQL Workbench / pgAdmin / CLI 

• Concepts Used: Table creation, primary/foreign keys, joins, aggregate functions, normalization 
# PROCEDURE: 
1. Create a new database: LibraryDB. 

2. Create the following tables: 

o Books 

o Members 

o IssueRecords 

3. Insert sample data into all three tables. 

4. Perform relational queries using JOIN, GROUP BY, and aggregation. 
# USECASE DIAGRAM
<img width="409" height="318" alt="image" src="https://github.com/user-attachments/assets/d43d9e52-06b2-426b-9cdf-c14f1536d15c" />

# PROGRAM: 
## Step 1: Create Database 
```sql
CREATE DATABASE LibraryDB; 
 ```

## Step 2: Use the Database (for MySQL) 
```sql
USE LibraryDB; 
 ```
## Step 3: Create 
```sql
Tables Table for 
Books CREATE 
TABLE Books ( 
BookID INT 
PRIMARY KEY, Title 
VARCHAR(100), 
Author 
VARCHAR(50), 
Genre 
VARCHAR(30), 
AvailableCopies INT 
);


Table for Members 
CREATE TABLE 
Members ( 
MemberID INT 
PRIMARY KEY, Name 
VARCHAR(50), 
Email VARCHAR(50), 
JoinDate DATE 
); 



Table for Issue Records (Many-to-One Relationship) 
CREATE TABLE IssueRecords ( 
IssueID INT 
PRIMARY KEY,  
BookID INT, 
MemberID INT, 
IssueDate DATE, 
ReturnDate DATE, 
FOREIGN KEY (BookID) REFERENCES Books(BookID), 
FOREIGN KEY (MemberID) REFERENCES Members(MemberID) 
);
```
## Step 4: Insert Sample Data 
```sql
INSERT INTO Books VALUES 
(1, '1984', 'George Orwell', 'Dystopian', 5), 
(2, 'The Alchemist', 'Paulo Coelho', 'Fiction', 3), 
(3, 'Clean Code', 'Robert C. Martin', 'Programming', 4); 
INSERT INTO Members VALUES 
(101, 'Alice', 'alice@mail.com', '2024-01-15'), 
(102, 'Bob', 'bob@mail.com', '2024-03-22'); 
INSERT INTO IssueRecords VALUES 
(1, 1, 101, '2024-06-01', '2024-06-10'), 
(2, 2, 102, '2024-06-05', NULL), 
(3, 1, 102, '2024-06-08', NULL);
```

 
## Step 5: Perform Queries 
### a) List all books with their current availability 
```sql
SELECT * FROM Books; 
 ```
### b) List all issued books with member details 
```sql
SELECT IR.IssueID, B.Title, M.Name, IR.IssueDate, 
IR.ReturnDate FROM IssueRecords IR 
JOIN Books B ON IR.BookID = B.BookID 
JOIN Members M ON IR.MemberID = M.MemberID; 
``` 
### c) Count number of books issued per member  
```sql
SELECT M.Name, COUNT(IR.IssueID) AS 
BooksIssued FROM Members M 
LEFT JOIN IssueRecords IR ON M.MemberID = 
IR.MemberID GROUP BY M.Name;
```
 
### d) Find members who have not returned books 
```sql
SELECT M.Name, B.Title, IR.IssueDate 
FROM IssueRecords IR 
JOIN Members M ON IR.MemberID = 
M.MemberID JOIN Books B ON IR.BookID 
= B.BookID 
WHERE IR.ReturnDate IS NULL;
```
## RESULT  
### 1. View All Books 
```sql
SELECT * FROM Books;
```

<img width="479" height="148" alt="image" src="https://github.com/user-attachments/assets/12d30898-8aea-461b-91a5-16afeae29364" />

### 2. List All Issued Books with Member Details 
``` sql
SELECT IR.IssueID, B.Title, M.Name, IR.IssueDate, 
IR.ReturnDate FROM IssueRecords IR 
JOIN Books B ON IR.BookID = B.BookID 
JOIN Members M ON IR.MemberID = M.MemberID;
```


<img width="339" height="147" alt="image" src="https://github.com/user-attachments/assets/e77507dd-c942-4f48-abf2-394c5b0d0748" />

### 3. Count Number of Books Issued Per Member 

 ```sql
SELECT M.Name, COUNT(IR.IssueID) AS 
BooksIssued FROM Members M 
LEFT JOIN IssueRecords IR ON M.MemberID = 
IR.MemberID GROUP BY M.Name;
```

<img width="177" height="115" alt="image" src="https://github.com/user-attachments/assets/323c0e05-9e93-436a-a021-375c1f0666a5" />

4. Members Who Have Not Returned Books 
```sql
SELECT M.Name, 
B.Title, IR.IssueDate 
FROM IssueRecords 
IR 
JOIN Members M ON IR. 
MemberID = M. MemberID 
JOIN Books B ON IR. BookID 
= B. BookID 
WHERE 
IR.ReturnDate 
IS NULL; 
```

<img width="286" height="108" alt="image" src="https://github.com/user-attachments/assets/0671b5b5-d908-4a5c-9ab9-f83e94a78098" />

# RESULT: 
Thus, the design and implement a Library Management System using SQL with multiple 
related tables has completed successfully.
